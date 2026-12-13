# Stock Price Forecasting Using LSTM Neural Networks

**Graduate Deep Learning Coursework | Pace University | CS 672**

## Project Overview

This project explores the use of Long Short-Term Memory (LSTM) neural networks for forecasting stock closing prices from historical market data.

Two Jupyter notebooks demonstrate time-series preprocessing, recurrent neural network architectures, model training, prediction visualization, and evaluation.

The project was developed as part of the Introduction to Deep Learning course at Pace University.

## Objectives

- Explore LSTM neural networks for financial time-series prediction.
- Retrieve historical stock market data.
- Normalize closing prices using MinMaxScaler.
- Convert historical observations into sequences suitable for LSTM training.
- Implement stacked LSTM architectures using TensorFlow/Keras.
- Generate and visualize stock price predictions.
- Evaluate forecasting errors.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Implementation |
| TensorFlow / Keras | LSTM model development |
| NumPy | Numerical operations |
| Pandas | Time-series data processing |
| Scikit-learn | Scaling and evaluation |
| Matplotlib | Visualization |
| yahoo_fin | Historical market data retrieval |
| yfinance | Historical market data retrieval |
| Jupyter Notebook / Google Colab | Development environment |

## Part 1: Amazon Stock Price Forecasting

**Notebook:** `HW11_part1_Mp20233n.ipynb`

This notebook demonstrates LSTM-based forecasting of Amazon (AMZN) closing prices.

### Implementation

- Retrieves historical stock data using `yahoo_fin`.
- Uses a seven-day input sequence.
- Applies MinMax normalization.
- Implements two stacked LSTM layers containing 60 and 120 units.
- Applies dropout regularization with a rate of 0.3.
- Trains the model for 80 epochs with a batch size of 8.
- Generates predictions for horizons of one to five days.
- Visualizes historical and predicted closing prices.

## Part 2: Multi-Stock LSTM Forecasting

**Notebook:** `HW11_part2_Mp20233n.ipynb`

This notebook explores LSTM forecasting using historical stock prices, including NVIDIA (NVDA).

### Implementation

1. Retrieve historical stock data using `yfinance`.
2. Extract closing-price observations.
3. Normalize the time-series data.
4. Create training and testing sequences.
5. Construct stacked LSTM neural networks.
6. Train models and generate predictions.
7. Visualize actual versus predicted closing prices.
8. Evaluate prediction errors using regression metrics.

The notebook includes an 85:15 training/test split and calculates metrics such as Mean Absolute Percentage Error (MAPE) and Root Mean Squared Error (RMSE).

## Repository Structure

```text
stock-price-forecasting-lstm/
├── HW11_part1_Mp20233n.ipynb
├── HW11_part2_Mp20233n.ipynb
├── README.md
└── .gitignore
```

## How to Run

1. Open either notebook in Google Colab or Jupyter Notebook.
2. Install the required dependencies.
3. Run the notebook cells sequentially.
4. Ensure that the historical market-data source is accessible.
5. Review the predictions, visualizations, and evaluation outputs.

**Note:** The notebooks were developed in a course environment. Market-data APIs and dependencies may require updates to run successfully in a current environment.

## Limitations

- Historical stock prices do not guarantee future price behavior.
- The notebooks do not establish consistent out-of-sample forecasting performance across multiple market periods.
- Data scaling and evaluation procedures should be reviewed for potential leakage.
- The implementations are educational demonstrations rather than validated financial forecasting systems.

## Learning Outcomes

This coursework provided practical experience with:

- Recurrent neural networks and LSTM architectures.
- Sequential data preparation and sliding-window techniques.
- Time-series normalization.
- Multi-step forecasting.
- Dropout regularization.
- Forecast visualization and regression evaluation.
- Understanding challenges in financial time-series generalization.

## Future Improvements

- Implement walk-forward validation.
- Fit scalers using training data only.
- Compare LSTM against persistence and statistical forecasting baselines.
- Evaluate performance across different market conditions.
- Test sensitivity to sequence length and prediction horizon.
- Improve reproducibility through dependency versioning.

## Academic Context

**Institution:** Pace University, New York

**Course:** CS 672 — Introduction to Deep Learning

**Project Type:** Graduate Coursework

## References

- [TensorFlow Documentation](https://www.tensorflow.org/)
- [Keras LSTM Documentation](https://keras.io/api/layers/recurrent_layers/lstm/)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [yfinance Documentation](https://ranaroussi.github.io/yfinance/)

---

**Megha Patel**

Graduate Deep Learning Coursework Portfolio

Research Interests: Machine Learning, Deep Learning, Time-Series Modeling, and Reliable Model Evaluation.
