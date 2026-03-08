Black-Scholes Option Pricing Analysis using NIFTY Option Chain

This project implements the Black–Scholes option pricing model in Python using real NIFTY option chain data. The goal is to examine how closely theoretical option pricing aligns with actual market prices and to visualize key option market dynamics.

Instead of assuming a constant volatility, the model uses strike-wise implied volatility directly from the option chain to reflect how the market prices risk across different strike levels.

Project Overview

The notebook calculates theoretical option prices using the Black–Scholes formula and compares them with market prices across multiple strikes.

The analysis also visualizes several important option market characteristics including:

Market vs Black–Scholes model prices

Model mispricing across strikes

Volatility smile

Option Greeks across strikes

These visualizations help illustrate how theoretical pricing models interact with real-world market behavior.

Key Insights

Market vs Model Prices

When strike-wise implied volatility is used as an input, the Black–Scholes model closely reproduces market prices. This occurs because implied volatility is itself derived from the market price.

Volatility Smile

Plotting implied volatility across strikes reveals a clear volatility smile/skew structure. This highlights a key real-world deviation from the Black–Scholes assumption of constant volatility.

Option Greeks

The model also computes and visualizes option Greeks across strikes:

Delta

Gamma

Vega

Theta

Rho

These curves provide intuition about how option sensitivities change as strikes move away from the at-the-money level.

Model Limitation

Since the model relies on implied volatility from the option chain, some deep out-of-the-money options with extremely low liquidity do not have reliable implied volatility values available.

Those strikes were excluded from this version of the model.

Future iterations will extend the analysis using a constant volatility assumption, which will allow comparison between theoretical Black–Scholes prices and actual market prices across all strikes.

Future Improvements

Possible extensions of this project include:

Testing the model with constant volatility assumptions

Studying the term structure of volatility across different maturities

Building a volatility surface (strike vs maturity)

Detecting systematic option mispricing patterns
