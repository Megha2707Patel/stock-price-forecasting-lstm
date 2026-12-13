# Stock Price Forecasting with LSTM

Forecasts future closing prices with a stacked LSTM in Keras / TensorFlow.

## Files
- `HW11_part1_kd90393n.ipynb`: downloads historical prices with `yahoo_fin`, scales them with MinMax scaling, and trains a stacked LSTM (60 and 120 units, dropout 0.3) for 80 epochs with batch size 8. Forecasts Amazon (AMZN) closing prices five days ahead.
- `HW11_part2_kd90393n.ipynb`: a second LSTM notebook with sections on obtaining and cleaning data, creating the training data, network architecture, testing and evaluating the model, and evaluation.

## Running it
`yahoo_fin` scrapes Yahoo Finance and may need updating if the site has changed since the notebooks were written.

---
Course: Introduction to Deep Learning (CS 672), Pace University. Notebooks were written for Google Colab. Credentials and email addresses from the original notebooks were replaced with REDACTED placeholders.
