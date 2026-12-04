# Amazon Stock Price Forecasting Using LSTM (PyTorch)

## Project Overview

This project uses a Long Short-Term Memory (LSTM) neural network built with PyTorch to forecast Amazon (AMZN) stock closing prices from historical stock market data.

The model uses the previous 7 days of closing prices to predict the next closing price. The notebook demonstrates a time-series forecasting workflow, including data preparation, normalization, model training, prediction, and visualization.

## Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
Amazon Stock Price Forecasting Using LSTM/
│
├── env/                            # Python virtual environment
├── .gitignore                      # Files and folders excluded from Git
├── amazon_stock_forecasting.ipynb  # Main Jupyter Notebook
├── AMZN.csv                        # Amazon historical stock data
├── README.md                       # Project documentation
└── requirements.txt                # Python dependencies
```

## Project Workflow

1. Load the Amazon stock dataset from `AMZN.csv`.
2. Select the `Date` and `Close` columns.
3. Convert the date column to datetime format and visualize historical closing prices.
4. Create time-series sequences using a 7-day lookback window.
5. Normalize the data using `MinMaxScaler`, scaling values between -1 and 1.
6. Split the dataset into training (95%) and testing (5%) sets.
7. Convert the prepared data into PyTorch tensors and create PyTorch DataLoaders.
8. Build an LSTM neural network with a fully connected output layer.
9. Train the model using the Adam optimizer and Mean Squared Error (MSE) loss.
10. Generate predictions and compare them with actual closing prices.

## Model Configuration

| Parameter | Value |
|---|---|
| Model | LSTM |
| Deep Learning Framework | PyTorch |
| Input Feature | Closing Price |
| Lookback Window | 7 days |
| Hidden Size | 4 |
| Number of LSTM Layers | 1 |
| Batch Size | 16 |
| Learning Rate | 0.001 |
| Number of Epochs | 10 |
| Optimizer | Adam |
| Loss Function | Mean Squared Error (MSE) |
| Training / Testing Split | 95% / 5% |

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/amazon-stock-price-forecasting-lstm.git
cd amazon-stock-price-forecasting-lstm
```

Replace `your-username` with your GitHub username.

### 2. Create and Activate a Virtual Environment (Optional)

```bash
python -m venv env
```

On Windows:

```bash
env\\Scripts\\activate
```

### 3. Install Dependencies

Make sure your virtual environment is activated, then run:

```bash
pip install -r requirements.txt
```

## Run the Project

1. Open the project folder in Visual Studio Code.
2. Select the Python interpreter from the `env` virtual environment.
3. Open `amazon_stock_forecasting.ipynb`.
4. Run the notebook cells in order.

Make sure `AMZN.csv` is in the project root folder so the notebook can load the dataset.

## Visualizations

The notebook generates visualizations for:

- Historical Amazon stock closing prices.
- Actual vs. predicted closing prices for the training data.
- Actual vs. predicted closing prices for the testing data.

## Disclaimer

This project is intended for educational purposes only. Stock price predictions are not guaranteed to be accurate and should not be used as financial advice or as the sole basis for investment decisions.
