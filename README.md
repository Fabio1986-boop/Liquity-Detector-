

import streamlit as st
import pandas as pd
import numpy as np
import yfinance as yf
import plotly.graph_objects as go
from datetime import datetime

st.set_page_config(
    page_title="Liquidity Detector",
    page_icon="🐺",
    layout="wide"
)

st.title("🐺 LIQUIDITY DETECTOR")
st.caption("Motor de análisis de liquidez - GOLD")

st.sidebar.header("Configuración")

timeframe = st.sidebar.selectbox(
    "Temporalidad",
    ["5m", "15m", "30m", "1h", "4h", "1d"]
)

period = st.sidebar.selectbox(
    "Historial",
    ["5d", "1mo", "3mo"]
)

def load_data():
    data = yf.download(
        "GC=F",
        period=period,
        interval=timeframe,
        progress=False,
        auto_adjust=False
    )

    if isinstance(data.columns, pd.MultiIndex):
        data.columns = data.columns.get_level_values(0)

    return data.dropna()

def detect_structure(df):
    df = df.copy()

    df["Previous_High"] = df["High"].shift(1)
    df["Previous_Low"] = df["Low"].shift(1)

    df["BOS"] = ""
    df["CHOCH"] = ""

    trend = 0

    for i in range(2, len(df)):
        high = df["High"].iloc[i]
        low = df["Low"].iloc[i]
        close = df["Close"].iloc[i]

        prev_high = df["High"].iloc[i-1]
        prev_low = df["Low"].iloc[i-1]

        if close > prev_high:
            df.iloc[
                df.index.get_loc(df.index[i]),
                df.columns.get_loc("BOS")
            ] = "BULLISH BOS" if trend >= 0 else "BULLISH CHOCH"
            trend = 1

        elif close < prev_low:
            df.iloc[
                df.index.get_loc(df.index[i]),
                df.columns.get_loc("BOS")
            ] = "BEARISH BOS" if trend <= 0 else "BEARISH CHOCH"
            trend = -1

    return df

def detect_liquidity(df, window=10):
    df = df.copy()

    df["Liquidity_High"] = (
        df["High"].rolling(window).max().shift(1)
    )

    df["Liquidity_Low"] = (
        df["Low"].rolling(window).min().shift(1)
    )

    df["Sweep_High"] = (
        (df["High"] > df["Liquidity_High"]) &
        (df["Close"] < df["Liquidity_High"])
    )

    df["Sweep_Low"] = (
        (df["Low"] < df["Liquidity_Low"]) &
        (df["Close"] > df["Liquidity_Low"])
    )

    return df

try:
    data = load_data()

    if data.empty:
        st.error("No se pudieron obtener datos.")
        st.stop()

    data = detect_structure(data)
    data = detect_liquidity(data)

    last = data.iloc[-1]

    c1, c2, c3 = st.columns(3)

    c1.metric("Precio de referencia", f"{last['Close']:.2f}")
    c2.metric("Liquidez superior", f"{last['Liquidity_High']:.2f}")
    c3.metric("Liquidez inferior", f"{last['Liquidity_Low']:.2f}")

    fig = go.Figure()

    fig.add_trace(go.Candlestick(
        x=data.index,
        open=data["Open"],
        high=data["High"],
        low=data["Low"],
        close=data["Close"],
        name="GOLD referencia"
    ))

    fig.add_trace(go.Scatter(
        x=data.index,
        y=data["Liquidity_High"],
        name="Liquidez superior",
        line=dict(dash="dash")
    ))

    fig.add_trace(go.Scatter(
        x=data.index,
        y=data["Liquidity_Low"],
        name="Liquidez inferior",
        line=dict(dash="dash")
    ))

    st.plotly_chart(fig, use_container_width=True)

    st.subheader("Detecciones recientes")

    events = data[
        data["Sweep_High"] |
        data["Sweep_Low"] |
        (data["BOS"] != "")
    ]

    st.dataframe(events.tail(20), use_container_width=True)

    if last["Sweep_High"]:
        st.warning("Barrido de liquidez superior detectado")

    if last["Sweep_Low"]:
        st.success("Barrido de liquidez inferior detectado")

    if last["BOS"]:
        st.info(f"Estructura: {last['BOS']}")

    st.caption(
        "Fuente: futuros de oro GC=F. "
        "No representa la cotización exacta de XM."
    )

except Exception as e:
    st.error(f"Error de datos: {e}")
