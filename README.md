
# Amazon Stock Price Forecasting Using LSTM (PyTorch)

## Project Overview

This project focuses on forecasting Amazon (AMZN) stock closing prices using a Long Short-Term Memory (LSTM) neural network developed with PyTorch.

The model learns patterns from historical stock closing prices and predicts future closing prices based on the previous 7 days of data.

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
├── .gitignore                      # Git ignore configuration
├── amazon_stock_forecasting.ipynb  # Main Jupyter Notebook
├── AMZN.csv                        # Amazon historical stock dataset
├── requirements.txt                # Project dependencies
└── README.md                       # Project documentation
```

## Project Workflow

1. Load historical Amazon stock data from the CSV file.
2. Select Date and Closing Price columns.
3. Convert dates into datetime format.
4. Visualize historical stock closing prices.
5. Prepare time-series sequences using a 7-day lookback window.
6. Normalize data using MinMaxScaler.
7. Split the dataset into 95% training data and 5% testing data.
8. Convert the prepared data into PyTorch tensors.
9. Create a custom PyTorch Dataset and DataLoader.
10. Build an LSTM neural network.
11. Train the model using the Adam optimizer and MSE loss function.
12. Generate predictions and visualize actual vs. predicted stock prices.

## Model Configuration

| Parameter | Value |
|---|---|
| Model Architecture | LSTM |
| Framework | PyTorch |
| Input Feature | Closing Price |
| Lookback Window | 7 Days |
| Hidden Size | 4 |
| Number of LSTM Layers | 1 |
| Batch Size | 16 |
| Learning Rate | 0.001 |
| Epochs | 10 |
| Optimizer | Adam |
| Loss Function | MSELoss |
| Training Data | 95% |
| Testing Data | 5% |

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/LahiruButhsara34/Amazon-Stock-Price-Forecasting-Using-LSTM.git
```

### 2. Navigate to the Project Directory

```bash
cd Amazon-Stock-Price-Forecasting-Using-LSTM
```

### 3. Create a Virtual Environment

```bash
python -m venv env
```

### 4. Activate the Virtual Environment

For Windows:

```bash
cd env/Scripts/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

## Run the Project

1. Open the project folder in Visual Studio Code.
2. Select the Python interpreter from the virtual environment.
3. Open `amazon_stock_forecasting.ipynb`.
4. Run the notebook cells sequentially.

Make sure the `AMZN.csv` dataset is available in the project directory.

## Results and Visualization

The project generates visualizations to compare actual and predicted Amazon stock closing prices.

The visualizations include:

- Historical Amazon Stock Closing Prices.
- Actual vs. Predicted Training Prices.
- Actual vs. Predicted Testing Prices.

## Key Learning Outcomes

- Understanding Time Series Forecasting.
- Building LSTM Neural Networks using PyTorch.
- Working with PyTorch Datasets and DataLoaders.
- Data Preprocessing and Normalization.
- Model Training and Prediction.
- Visualizing Machine Learning Results.

## Disclaimer

This project is developed for educational purposes only. Stock price predictions are not guaranteed to be accurate and should not be considered financial advice or investment recommendations.
