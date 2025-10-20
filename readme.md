
# Notebook: Average Monthly Range (AMR) Analysis
## A CMMA Application for Contextual Volatility Assessment Computational Market Microstructure Analysis (CMMA) is the science of applying Information and Communication Technology (ICT) concepts—specifically data processing, statistical computation, and visualization—to quantify and analyze the internal dynamics of financial markets. It moves beyond simple price prediction to understand the behavior of the market through metrics derived from raw, high-frequency or daily market data (Open, High, Low, Close, Volume).

### 1. Scientific Abstract & Business Case
**Objective:** To compute and visualize the Average Monthly Range (AMR) for a given asset. The AMR provides traders with a historical benchmark to assess whether the current month's price movement is typical or anomalous.
**Business Case:** Helps in setting realistic profit targets, stop-loss levels, and understanding regime changes (e.g., from low to high volatility).

### 2. Import Libraries & Initialize Environment
```python
# ICT Core: Data Manipulation and Analysis
import pandas as pd
import numpy as np

# ICT Core: Visualization
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.graph_objects as go

# ICT Core: Data Acquisition
import yfinance as yf

print("CMMA Environment Initialized.")