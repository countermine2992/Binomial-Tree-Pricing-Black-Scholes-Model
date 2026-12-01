# Binomial Tree and Black-Scholes Option Pricer

## Introduction:
A binomial tree pricer for European and American options and a closed-form Black-Scholes pricer written in Python, and validated with 24 tests using put-call parity, Hull’s textbook example and input checks. The tree converges to Black-Scholes with error proportional to 1/N (fitted log-log slope of -1.00 over N = 1 to 500). American puts are priced above their European equivalents (6.09 vs 5.57) reflecting the value of early exercise, while American and European calls match when there are no dividends.

## Method:

Project Structure:

## Getting started
pip install -r requirements.txt

## Usage:
```python price = binomial_model(S0=100, K=100, T=1, r = 0.05, sigma = 0.2, N = 500, option_type = ‘put’, american = TRUE) # 6.0888

## Results: The two charts, plus a small table: Black-Scholes vs tree prices, and American vs European puts.

## Limitations:

## Disclaimer:
Educational project, not financial advice.

## License:
MIT
