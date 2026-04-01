```markdown
# JKM-TTF Price Dynamics and Geopolitical Shocks (Expanded Analysis)

## Overview
This notebook performs an extensive econometric analysis of the relationship between Asian (JKM) and European (TTF) natural gas benchmark prices, using Brent crude oil as a global energy price proxy and the Geopolitical Risk (GPR) index to quantify geopolitical tensions. The primary goal is to investigate price transmission mechanisms, the presence of a long-term equilibrium, and how various geopolitical shocks (Ukraine War, Red Sea Crisis, Iran War) impact the speed of price adjustment between these markets. The analysis incorporates advanced econometric techniques to ensure robustness and address common time series challenges.

## Data Sources
-   **JKM Daily Prices:** Investing.com (USD/MMBtu)
-   **TTF Daily Prices:** Investing.com (USD/MWh, converted to USD/MMBtu)
-   **Brent Crude Oil Prices:** Investing.com (USD/barrel)
-   **Geopolitical Risk (GPR) Index:** Caldara-Iacoviello (daily index)
-   **Henry Hub Gas Price:** FRED (USD/MMBtu) - Used as an instrumental variable.

Data covers the period from January 2018 up to early March 2026, incorporating the latest geopolitical developments.

## Methodology
1.  **Data Loading and Cleaning:** Raw data from various sources is loaded, cleaned, standardized, and merged into a single daily time series DataFrame.
2.  **Descriptive Statistics & Visualization:** Initial insights into data distributions and time series plots of JKM, TTF, Brent, GPR, and the JKM-TTF spread.
3.  **Correlation Analysis:** Pearson and Spearman correlations are calculated across different sub-periods (Pre-Ukraine, Post-Ukraine, Post-Red Sea/Iran) to assess changing relationships.
4.  **Unit Root Tests:** Augmented Dickey-Fuller (ADF), Phillips-Perron (PP), and KPSS tests are performed on price levels and first differences to determine stationarity and establish integration order (I(1)).
5.  **Cointegration Analysis:**
    *   **Engle-Granger Two-Step Approach:** A long-run cointegrating regression is estimated (JKM = f(TTF, Brent)), and the stationarity of its residuals is tested using ADF. 
    *   **Johansen Test:** A multivariate cointegration test is conducted for robustness, identifying the number of cointegrating vectors.
6.  **Error Correction Model (ECM):**
    *   **Baseline ECM:** An initial ECM is estimated to quantify the speed of adjustment (`λ`) to the long-run equilibrium.
    *   **Expanded ECM with Geopolitical Shocks:** Dummy variables and interaction terms are introduced for the Ukraine War, Red Sea Crisis, and Iran War periods, allowing `λ` to vary across these regimes. GPR index is also included as an interaction term.
7.  **Robustness Checks & Diagnostics:**
    *   **Heteroscedasticity Tests:** Breusch-Pagan and White tests are used to detect non-constant error variance.
    *   **Serial Correlation Tests:** Breusch-Godfrey test and Durbin-Watson statistic are used to check for autocorrelation in residuals.
    *   **Robust Estimation:** Newey-West HAC standard errors are applied to correct for heteroscedasticity and serial correlation. Cochrane-Orcutt estimation is used as an alternative serial correlation correction.
    *   **Ramsey RESET Test:** Checks for functional form misspecification.
    *   **ARCH LM Test & GARCH(1,1) Model:** Tests for volatility clustering and models time-varying conditional volatility.
    *   **CUSUM/CUSUMSQ Tests:** Assesses parameter and variance stability over time.
8.  **Granger Causality Tests:** Examines the directional influence between JKM and TTF in the short run.
9.  **Arbitrage Threshold Analysis:** Two approaches are used to identify the spread magnitude at which arbitrage (and thus error correction) effectively kicks in: binned analysis and a continuous interaction term.
10. **Instrumental Variables (IV/2SLS):** Henry Hub is used as an instrument for TTF to address potential endogeneity in the cointegrating regression.

## Key Findings
*   **Strong Long-Run Relationship:** JKM, TTF, and Brent are I(1) and cointegrated, confirming a long-term equilibrium relationship between Asian and European gas markets.
*   **Variable Speed of Adjustment:** The speed of error correction (`λ`) varies significantly across geopolitical regimes:
    *   **Ukraine War (Supply Shock):** The market corrected significantly faster, with the spread closing by ~12.4% per day (half-life of ~5 days) compared to ~1.7% per day in normal times. This indicates intensified arbitrage activity during severe supply disruptions.
    *   **Red Sea Crisis (Transit Shock):** The impact on `λ` was less pronounced, with the effective `λ` around 4.2% per day (half-life of ~16 days). This suggests a moderate slowdown compared to Ukraine.
    *   **Iran War (Chokepoint Closure):** This shock uniquely affected both markets simultaneously, compressing the spread. Despite high volatility, the effective `λ` was negative but not statistically significant, implying the error correction mechanism became largely dormant due to the simultaneous impact on supply and demand in both basins.
*   **Arbitrage Threshold:** A clear arbitrage activation threshold was identified, estimated to be around **$3.30/MMBtu**. When the absolute spread exceeds this level, market forces (e.g., cargo diversions) are activated, leading to significant price convergence. Below this, correction is weak or non-existent.
*   **Volatility Clustering:** Strong ARCH effects and high GARCH persistence (approaching IGARCH) indicate that volatility shocks are long-lived, particularly during crises.
*   **Granger Causality:** Tests suggest evidence of bidirectional Granger causality between JKM and TTF (or at least TTF influencing JKM), supporting the notion of interconnected global LNG markets.
*   **Robustness:** Findings are robust across various diagnostic tests (heteroscedasticity, serial correlation, functional form, structural stability) and alternative estimation methods (Newey-West, Cochrane-Orcutt).

## Conclusion
This analysis highlights the critical role of geopolitical events in shaping the dynamics of global LNG markets. While a long-run equilibrium exists, the speed and nature of its restoration are highly sensitive to the type and intensity of geopolitical shocks. The identified arbitrage threshold provides a quantitative measure for market participants to gauge when price disparities are likely to trigger correctional forces. The Iran War scenario reveals a unique dynamic where simultaneous shocks across basins can neutralize the error correction mechanism despite extreme price volatility.

## Figures Generated
-   **Figure 1 (v3):** Three-crisis price series with Henry Hub
-   **Figure 2 (v3):** Spread with threshold and three crises
-   **Figure 3:** Cointegrating Regression Residuals (Equilibrium Error)
-   **Figure 4 (v3):** Market Correction Speed Across Four Geopolitical Regimes (Bar chart of effective λ and half-life)
-   **Figure 5:** Ukraine Interaction Coefficient — Robustness Across Methods
-   **Figure 6:** ACF and PACF of Expanded ECM Residuals
-   **Figure 7:** Arbitrage Activation — Correction Speed as a Function of Price Spread
-   **Figure 8 (v3):** GARCH(1,1) Conditional Volatility — Three Crises
-   **Figure 9:** CUSUM and CUSUMSQ Structural Stability Tests
-   **Figure 10:** Iran Crisis — Prices and Spread (Zoomed)

```
