# Lab-3.2-Portfolio-Risk-Analysis-and-Stress-Testing
A Python-based Portfolio Risk Analysis project using historical stock market data of HDFC Bank, ICICI Bank, and State Bank of India. The project analyses daily returns, asset correlations, Value at Risk (VaR), portfolio diversification benefits, and stress testing under different market conditions to understand investment risk.

- This project demonstrates the practical application of Python in portfolio risk analysis, asset correlation, Value at Risk (VaR), diversification and stress testing.

- Historical stock market data was collected using the Yahoo Finance library (yfinance).

- The analysis focuses on three major Indian banking stocks:
  - HDFC Bank
  - ICICI Bank
  - State Bank of India (SBIN)

- Historical price data was analysed to understand stock price movements and calculate daily returns.

- A correlation matrix was developed to examine the relationship between the daily returns of the three banking stocks.

- The correlation analysis showed moderate positive relationships:
  - HDFC Bank and ICICI Bank: 0.4604.
  - HDFC Bank and SBIN: 0.3544.
  - ICICI Bank and SBIN: 0.4422.

- These results indicate that the stocks do not move completely together, providing some potential diversification benefits.

- Historical Value at Risk was calculated at 95% and 99% confidence levels to estimate potential daily portfolio losses.

- At the 95% confidence level, individual stock VaR results were:
  - HDFC Bank: 1.62%.
  - ICICI Bank: 1.54%.
  - SBIN: 2.00%.

- SBIN showed the highest estimated daily downside risk among the three stocks.

- An equally weighted portfolio was created by allocating approximately 33.33% to each stock.

- The portfolio's 1-day VaR was approximately 1.31% at the 95% confidence level and 2.06% at the 99% confidence level.

- The results indicate that combining these assets reduced historical portfolio VaR compared with the individual stocks.

- Stress testing was conducted under two hypothetical market conditions:

  - **Scenario 1 – Market Decline:** A 15% fall in stock prices reduced the portfolio value from ₹3,262.27 to ₹2,772.93, resulting in an estimated loss of ₹489.34.

  - **Scenario 2 – Banking Sector Decline:** A 10% fall in banking stock prices reduced the portfolio value to ₹2,936.04, resulting in an estimated loss of ₹326.23.

- The project demonstrates the importance of portfolio diversification and risk measurement in investment management.

- Practical knowledge was gained in Python, Pandas, NumPy, Matplotlib, Seaborn, yfinance, correlation analysis and historical VaR calculations.

- Future improvements can include adding stocks from different sectors, incorporating gold and other asset classes, applying Monte Carlo simulation and using alternative VaR methodologies.

- Overall, this project provides practical understanding of portfolio risk management and demonstrates how quantitative analysis can support informed investment decisions and better financial risk assessment.
