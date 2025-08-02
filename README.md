# House Price Predictor - Backend API

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0.0-green.svg)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A Flask-based REST API for house price prediction using Linear Regression machine learning model. This backend serves as the data processing and ML inference engine for the House Price Predictor application.

## 🏠 Overview

This API provides endpoints for:
- Training a Linear Regression model on housing data
- Making real-time price predictions
- Generating data visualizations
- Retrieving model performance metrics
- Analyzing dataset statistics

## 🚀 Features

- **Machine Learning Pipeline**: Complete ML workflow from data preprocessing to model training
- **RESTful API**: Clean and well-documented endpoints
- **Data Visualization**: Matplotlib/Seaborn plots served as base64 images
- **Real-time Predictions**: Instant house price predictions via API
- **Model Analytics**: Performance metrics and feature importance analysis
- **CORS Enabled**: Ready for frontend integration
- **Error Handling**: Comprehensive error handling and validation

## 📋 Prerequisites

- Python 3.8 or higher
- UV package manager (recommended) or pip
- Housing dataset (`train.csv`)

## 🛠️ Installation

### Using UV (Recommended)

```bash
# Clone the repository
git clone git@github.com:AlNomanCSE/house-price-using-Linear_Regression-BACKEND.git
cd house-price-using-Linear_Regression-BACKEND

# Initialize UV project
uv init

# Install dependencies
uv add flask flask-cors pandas numpy matplotlib seaborn scikit-learn
```

### Using pip

```bash
# Clone the repository
git clone git@github.com:AlNomanCSE/house-price-using-Linear_Regression-BACKEND.git
cd house-price-using-Linear_Regression-BACKEND

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## 📊 Dataset Requirements

Place your `train.csv` file in the root directory. The dataset should contain the following columns:

- `GrLivArea`: Above ground living area (square feet)
- `BedroomAbvGr`: Number of bedrooms above ground
- `OverallQual`: Overall quality rating (1-10)
- `SalePrice`: House sale price (target variable)

## 🏃‍♂️ Running the Application

### With UV
```bash
uv run python app.py
```

### With Python
```bash
python app.py
```

The API will be available at `http://localhost:5000`

## 📡 API Endpoints

### Health Check
```http
GET /
```
Returns server status.

### Train Model
```http
POST /train
```
Trains the Linear Regression model using the provided dataset.

**Response:**
```json
{
  "success": true,
  "message": "Model trained successfully",
  "metrics": {
    "rmse": 12345.67,
    "r2_score": 0.85,
    "features": ["GrLivArea", "BedroomAbvGr", "OverallQual"],
    "coefficients": [120.5, -5000.2, 8500.3],
    "intercept": 15000.0
  }
}
```

### Make Prediction
```http
POST /predict
```

**Request Body:**
```json
{
  "GrLivArea": 2000,
  "BedroomAbvGr": 3,
  "OverallQual": 7
}
```

**Response:**
```json
{
  "prediction": 185000.50,
  "features_used": {
    "GrLivArea": 2000,
    "BedroomAbvGr": 3,
    "OverallQual": 7
  }
}
```

### Get Model Metrics
```http
GET /metrics
```
Returns model performance metrics and feature coefficients.

### Generate Plots
```http
GET /plot/<plot_type>
```

Available plot types:
- `actual_vs_predicted`: Scatter plot of actual vs predicted prices
- `feature_importance`: Bar chart showing feature coefficients
- `area_vs_price`: Living area vs price colored by quality

**Response:**
```json
{
  "plot": "base64_encoded_image_string",
  "plot_type": "actual_vs_predicted"
}
```

### Data Summary
```http
GET /data-summary
```
Returns dataset statistics and summary information.

## 🏗️ Project Structure

```
house-price-backend/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── train.csv          # Housing dataset (you provide)
├── pyproject.toml     # UV configuration (auto-generated)
└── README.md          # This file
```

## 🔧 Configuration

### Environment Variables

You can configure the following environment variables:

```bash
FLASK_ENV=development    # or production
FLASK_DEBUG=True        # Enable debug mode
PORT=5000              # Server port
```

### CORS Configuration

The API is configured to accept requests from any origin. For production, update the CORS settings in `app.py`:

```python
CORS(app, origins=['http://localhost:3000'])  # Restrict to specific origins
```

## 📈 Model Details

- **Algorithm**: Linear Regression (scikit-learn)
- **Features**: 3 input features (GrLivArea, BedroomAbvGr, OverallQual)
- **Target**: SalePrice (house price in USD)
- **Data Split**: 80% training, 20% testing
- **Preprocessing**: Missing value imputation using mean values

### Model Performance Metrics

- **RMSE (Root Mean Square Error)**: Average prediction error in dollars
- **R² Score**: Coefficient of determination (percentage of variance explained)

## 🧪 Testing the API

### Using curl

```bash
# Train the model
curl -X POST http://localhost:5000/train

# Make a prediction
curl -X POST http://localhost:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"GrLivArea": 2000, "BedroomAbvGr": 3, "OverallQual": 7}'

# Get model metrics
curl http://localhost:5000/metrics

# Generate a plot
curl http://localhost:5000/plot/actual_vs_predicted
```

### Using Python requests

```python
import requests
import json

base_url = "http://localhost:5000"

# Train model
response = requests.post(f"{base_url}/train")
print(response.json())

# Make prediction
prediction_data = {
    "GrLivArea": 2000,
    "BedroomAbvGr": 3,
    "OverallQual": 7
}
response = requests.post(f"{base_url}/predict", json=prediction_data)
print(f"Predicted price: ${response.json()['prediction']:,.2f}")
```

## 🚀 Deployment

### Local Development
The application runs on `http://localhost:5000` by default.

### Production Deployment

#### Heroku
```bash
# Install Heroku CLI and login
heroku create your-app-name
git push heroku main
```

#### Railway
```bash
# Install Railway CLI
railway login
railway new
railway up
```

#### Docker
```dockerfile
FROM python:3.9-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
CMD ["python", "app.py"]
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🐛 Troubleshooting

### Common Issues

1. **"train.csv not found"**
   - Ensure the CSV file is in the root directory
   - Check file permissions

2. **CORS errors**
   - Verify Flask-CORS is installed
   - Check frontend URL configuration

3. **Memory issues with large datasets**
   - Consider data sampling for very large files
   - Optimize pandas operations

4. **Plot generation fails**
   - Ensure matplotlib backend is properly configured
   - Check available system memory

### Debug Mode

Enable debug mode for detailed error messages:
```bash
export FLASK_DEBUG=True
python app.py
```

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/AlNomanCSE/house-price-using-Linear_Regression-BACKEND/issues)
- **Discussions**: [GitHub Discussions](https://github.com/AlNomanCSE/house-price-using-Linear_Regression-BACKEND/discussions)

## 🙏 Acknowledgments

- Built with [Flask](https://flask.palletsprojects.com/)
- Machine learning powered by [scikit-learn](https://scikit-learn.org/)
- Data visualization with [Matplotlib](https://matplotlib.org/) and [Seaborn](https://seaborn.pydata.org/)
- Data processing with [Pandas](https://pandas.pydata.org/)

---

**Made with ❤️ by [AlNomanCSE](https://github.com/AlNomanCSE)**