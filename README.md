# Hierarchical Risk Parity Portfolio Optimization

I put this project together to explore modern portfolio allocation. If you've studied finance, you know the classic Markowitz model is great in theory but can be super unstable in practice because of covariance matrix inversion. So, I decided to implement the Hierarchical Risk Parity model in Python to see how machine learning can fix this.

## Daily returns modelisation

<img width="841" height="548" alt="image" src="https://github.com/user-attachments/assets/e556d4ec-5b5f-4a0d-97e1-db5ecefb9d7a" />


## What's the idea here ?

Instead of treating all assets the same, HRP groups them based on how they behave in the market. I used hierarchical clustering which is an unsupervised learning technique to build a tree of assets. Then, I used a recursive bisection algorithm to allocate weights, less risky clusters get more capital

## What I actually coded :

I fetched 5 years of daily data using `yfinance`. To make this model effective, I chose 10 completely different assets to ensure a truly diversified universe with negative correlations. Here is a quick breakdown of what I picked and why:
  - SPY : S&P 500 index, representing standard US equities.
  - TLT : Long-term US Treasury bonds, a classic safe haven that tends to go up when stocks drop.
  - GLD : Physical gold, acting independently based on inflation and geopolitics.
  - VIXY : Volatility index, the market fear gauge that spikes when stocks crash
  - USO : Crude oil, which depends largely on supply shocks
  - VNQ : US Real Estate, reacting differently from tech or standard industries.
  - EEM : Emerging market equities, which often don't follow the US economy perfectly.
  - BTC-USD : Bitcoin, a highly volatile asset
  - UUP : US Dollar index, because currencies often move inversely to commodities
  - FXY : Japanese Yen, a safe-haven currency with decoupled economic cycles.

I calculated daily returns and the empirical correlation matrix, then converted it into a distance matrix using the formula D = sqrt(0.5 * (1 - rho)). 
I used `scipy.cluster.hierarchy` to generate the linkages and plot the dendrogram alongside a correlation heatmap.

<img width="1293" height="595" alt="image" src="https://github.com/user-attachments/assets/449aebbe-714c-4db6-baf3-f7f5808c0dc1" />


## Technologies and Libraries Used
* **Python**
* **NumPy**
* **SciPy**
* **Matplotlib**

---
*Author : Mehdi Belhamiti*
