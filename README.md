
# 🏎️ F1 Grand Prix Prediction Model (XGBoost)

This project features a machine learning pipeline built using Python and XGBoost to predict F1 race pace. It leverages the FastF1 library for detailed historical lap data and integrates real-time weather data (via OpenWeatherMap) to predict podium finishers.

## 🚀 Setup and Usage

### Prerequisites

1.  **Clone the Repository:**
    
    git clone [YOUR_REPO_URL]
    
2.  **Install Libraries:** Navigate to the project root and install all dependencies:
    
    pip install -r requirements.txt
    
3.  **API Key:** Insert your **OpenWeatherMap API Key** into the notebook where prompted to retrieve live weather data.

### Running the Model

1.  Start Jupyter Notebook from the project root:
    
    jupyter notebook
    
2.  Navigate to the `notebooks/` folder and open **`f1_prediction_final.ipynb`**.
3.  Run all cells sequentially to download data, train the model, and view the predicted podium and feature importance chart.