# Fyers DOM Analyzer Examples Guide

This guide explains in simple terms how to use the core features of the Fyers DOM Analyzer for various options trading scenarios. The goal is to make the tool accessible to beginners while still providing valuable insights for intermediate users.

## Understanding the Core Feature: Order Book Imbalance

The most important feature of this tool is the **Order Book Imbalance**. Think of it as a tug-of-war between buyers and sellers. The tool measures the buying and selling pressure at different levels of the market to give you a signal of where the price might be heading.

- **DOM (Depth of Market)**: This shows you a list of buy and sell orders at different price levels. The Fyers DOM Analyzer shows you 50 levels of this data, which is a lot of information!
- **Imbalance**: The tool calculates the difference between the total quantity of buy orders and sell orders.
  - **Positive Imbalance (Green)**: More people want to buy than sell. This is a **bullish** signal, suggesting the price might go up.
  - **Negative Imbalance (Red)**: More people want to sell than buy. This is a **bearish** signal, suggesting the price might go down.

The tool provides imbalance data at three depths:
- **10-Level Imbalance**: Good for very short-term trading (scalping).
- **20-Level Imbalance**: Good for medium-term trends.
- **50-Level Imbalance**: Shows the overall market sentiment.

### Imbalance Interpretation

| Imbalance Range | Interpretation            | Trading Signal                                   |
|-----------------|---------------------------|--------------------------------------------------|
| **> +30%**      | Strong Buying Pressure    | Bullish momentum - Consider buying               |
| **+15% to +30%**| Moderate Buying Pressure  | Mild bullish bias - Wait for confirmation      |
| **-15% to -5%** | Slight Selling Pressure   | Weak bearish - Monitor for changes               |
| **< -30%**      | Strong Selling Pressure   | Bearish momentum - Consider selling/shorting     |

---

## Trading Scenarios

Here are a few examples of how you can use the Fyers DOM Analyzer in different trading scenarios.

### 1. Buying Futures (Bullish Scenario)

Let's say you are looking to buy a NIFTY future. You want to enter the market when there is a strong indication that the price is about to rise.

- **What to look for**:
  - A **strong positive imbalance** at multiple levels (e.g., > +30% on the 10-level and 20-level).
  - A large number of buy orders appearing at a specific price level, which can act as a "support" for the price.

- **Example Signal**:
  - The 10-level imbalance is +35%.
  - The 20-level imbalance is +25%.
  - You notice a large cluster of buy orders a few price ticks below the current market price.

- **Action**: This could be a good time to place a buy order. The strong buying pressure suggests that the price is likely to move upwards.

### 2. Selling a Put Option (Bullish Scenario)

Selling a put option is a strategy where you expect the price of the underlying asset to stay the same or go up. You are essentially betting that the price will not fall below a certain level (the strike price).

- **What to look for**:
  - A **balanced or positive imbalance**. You don't want to see strong selling pressure, as that would increase the risk of the price falling.
  - A stable market with no signs of panic selling.

- **Example Signal**:
  - The 50-level imbalance is hovering around +5% to -5%, indicating a balanced market.
  - The 10-level and 20-level imbalances are slightly positive.

- **Action**: This could be a good environment to sell a put option. The lack of selling pressure makes it less likely for the price to drop significantly.

### 3. Scalping for Quick Profits

Scalping is a trading strategy that involves making very small profits on many trades. You need to make quick decisions.

- **What to look for**:
  - **Sudden spikes in the 10-level imbalance**. A sudden jump to +40% could signal a quick upward move.
  - **"Flipping" of the imbalance**, where it quickly changes from negative to positive, or vice-versa.

- **Example Signal**:
  - The 10-level imbalance is at -10% and suddenly jumps to +30%.

- **Action**: A scalper might quickly buy and then sell a few seconds later to capture a very small price move. This is a high-risk, high-reward strategy that requires full attention.

### 4. Momentum Trading

Momentum trading is about identifying a trend and riding it until it loses steam.

- **What to look for**:
  - A **sustained imbalance** in one direction. For example, the 20-level imbalance stays above +20% for several minutes.
  - The total buy quantity (`tbq`) is consistently higher than the total sell quantity (`tsq`).

- **Example Signal**:
  - The 20-level imbalance has been between +20% and +40% for the last 5 minutes.
  - The `tbq` is 1,500,000 while the `tsq` is 800,000.

- **Action**: This would be a good time to enter a long position (buy) and hold it until you see the imbalance start to weaken (e.g., drop below +15%).

## Parameter Choices and Their Effects

- **`SYMBOL`**: This is the financial instrument you are analyzing (e.g., `NSE:NIFTY25JULFUT`). Your choice of symbol will determine which market data you see. Make sure to choose a symbol with enough liquidity (trading volume) for the DOM data to be meaningful.
- **`LOT_SIZE`**: The lot size is the number of shares in one contract. This is important for options and futures trading. Setting the correct lot size helps you quickly assess the size of your position.

By understanding these core concepts and scenarios, you can use the Fyers DOM Analyzer to make more informed trading decisions. Always remember that no tool can predict the future with 100% accuracy, and it's important to manage your risk.
