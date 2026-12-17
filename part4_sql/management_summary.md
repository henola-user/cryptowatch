# CryptoWatch – Part 4 Management Summary

## Project Overview

SQL was used to analyse cryptocurrency prices,
social media sentiment and scored posts.

Four database tables were created:
coins, prices_daily, daily_sentiment and posts_scored.

## Key Findings

1. BTC recorded the highest average closing price.

2. Telegram had the highest average sentiment
   among social media sources.

3. Bot-like posts showed higher average sentiment
   than human posts.

4. The highest sentiment quintile had an average
   next-day return of 0.3125%.

5. The lowest sentiment quintile had an average
   next-day return of 0.0221%.

## Statistical Results

The sentiment-return analysis used 3,286 observations.

The permutation test produced a p-value of 0.014.

The SQL quintile results matched the Pandas results
across all four validation measures.

## Recommendation

Social media sentiment can be considered an
additional market-monitoring indicator.

It should not be used alone to predict prices
or make trading decisions.

## Limitations

The dataset is synthetic.

Sentiment scoring is rule-based.

Correlation does not prove causation.