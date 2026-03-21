# botjoeimport asyncio
import json
import time
import pandas as pd
import numpy as np
from datetime import datetime
from deriv_api import DerivAPI

class JamesFXAI:
    def __init__(self):
        self.asset = "R_100"
        self.timeframe = 60
        self.app_id = 1089
        self.data = None
        self.running = True
        
        print("=== James FX AI Dashboard ===")
        print(f"Asset: {self.asset}")
        print(f"Timeframe: {self.timeframe} seconds")
        print("Starting...")

    async def fetch_candles(self):
        api = DerivAPI(app_id=self.app_id)
        
        while self.running:
            try:
                request = {
                    "ticks_history": self.asset,
                    "granularity": self.timeframe,
                    "count": 200,
                    "style": "candles"
                }
                
                response = await api.ticks_history(request)
                
                if response and "candles" in response:
                    candles = response["candles"]
                    df = pd.DataFrame(candles)
                    
                    if not df.empty:
                        df["time"] = pd.to_datetime(df["epoch"], unit="s")
                        df.rename(columns={
                            "open": "Open",
                            "high": "High", 
                            "low": "Low",
                            "close": "Close"
                        }, inplace=True)
                        
                        self.data = df
                        print(f"Data fetched: {len(df)} candles")
                        await self.analyze_data()
                
            except Exception as e:
                print(f"Fetch error: {e}")
            
            await asyncio.sleep(5)

    def calculate_indicators(self, df):
        df["EMA5"] = df["Close"].ewm(span=5).mean()
        df["EMA10"] = df["Close"].ewm(span=10).mean()
        df["EMA20"] = df["Close"].ewm(span=20).mean()
        df["RSI"] = self.calculate_rsi(df["Close"], 14)
        df["MACD"] = df["Close"].ewm(span=12).mean() - df["Close"].ewm(span=26).mean()
        df["SignalLine"] = df["MACD"].ewm(span=9).mean()
        return df

    def calculate_rsi(self, prices, period=14):
        delta = prices.diff()
        gain = (delta.where(delta > 0, 0)).rolling(period).mean()
        loss = (-delta.where(delta < 0, 0)).rolling(period).mean()
        rs = gain / loss
        return 100 - (100 / (1 + rs))

    def detect_pattern(self, df):
        last = df.iloc[-1]
        body_size = abs(last["Close"] - last["Open"])
        total_range = last["High"] - last["Low"]
        
        if total_range > 0:
            if last["Close"] > last["Open"] and body_size > total_range * 0.6:
                return "Bullish Engulfing"
            elif last["Close"] < last["Open"] and body_size > total_range * 0.6:
                return "Bearish Engulfing"
        
        return "Neutral"

    def generate_signal(self, df):
        last = df.iloc[-1]
        pattern = self.detect_pattern(df)
        score = 50
        trend = "Ranging"
        bias = "NEUTRAL"

        if last["EMA5"] > last["EMA10"] > last["EMA20"]:
            trend = "Bullish"
            score += 25
        elif last["EMA5"] < last["EMA10"] < last["EMA20"]:
            trend = "Bearish"
            score += 25

        if last["RSI"] < 30:
            bias = "BUY"
            score += 10
        elif last["RSI"] > 70:
            bias = "SELL"
            score += 10

        if last["MACD"] > last["SignalLine"] and bias == "BUY":
            score += 15
        elif last["MACD"] < last["SignalLine"] and bias == "SELL":
            score += 15

        if "Bullish" in pattern and bias == "BUY":
            score += 10
        elif "Bearish" in pattern and bias == "SELL":
            score += 10

        score = min(score, 100)
        
        if score < 65:
            signal = "Weak / Fake Signal"
        else:
            signal = f"{bias} ({trend}, {pattern})"
        
        return signal, round(score, 1), last["Close"]

    async def analyze_data(self):
        if self.data is None or len(self.data) < 20:
            return
        
        try:
            df = self.data.copy()
            df = self.calculate_indicators(df)
            signal, conf, price = self.generate_signal(df)
            
            print(f"\n{'='*50}")
            print(f"Time: {datetime.now().strftime('%H:%M:%S')}")
            print(f"Price: {price:.3f}")
            print(f"Signal: {signal}")
            print(f"Confidence: {conf}%")
            print(f"{'='*50}\n")
            
        except Exception as e:
            print(f"Analysis error: {e}")

    async def run(self):
        await self.fetch_candles()

def main():
    app = JamesFXAI()
    try:
        asyncio.run(app.run())
    except KeyboardInterrupt:
        print("\n\n=== James FX AI Stopped ===")
    except Exception as e:
        print(f"Fatal error: {e}")

if __name__ == "__main__":
    main()
