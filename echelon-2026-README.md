# Echelon 2026 🎯

**A Machine Learning-Powered Commodity Market Analysis Platform**

> 🥉 **4th Place** in College Competition

---

## Overview

Echelon 2026 is an intelligent commodity market analysis system that leverages machine learning to analyze and forecast precious metal price movements, specifically focusing on **Silver vs Gold performance comparison**.

Using TensorFlow/Keras deep learning models trained on historical market data, the platform provides:
- **Real-time price tracking** via yfinance integration
- **Predictive analysis** of commodity trends
- **Performance visualization** with interactive charts
- **Demand & Supply insights** for global markets

---

## 🏆 Achievement

**Placed 4th in College Competition** - Recognition for innovative ML approach to financial market analysis

---

## Key Features

### 📊 Data Analysis
- Real-time commodity price fetching (yfinance)
- Historical trend analysis
- Correlation studies between precious metals
- Global supply & demand metrics

### 🤖 Machine Learning
- TensorFlow/Keras neural networks for price prediction
- scikit-learn preprocessing & feature scaling
- Time-series forecasting models
- Pattern recognition in market data

### 🎨 Visualization
- Interactive performance charts (Matplotlib)
- Silver vs Gold comparative analysis
- Supply/demand dashboards
- Market trend indicators

### ⚙️ Robust Backend
- Flask REST API
- CORS-enabled for cross-origin requests
- Efficient data processing with Pandas/NumPy
- Production-ready with Gunicorn

---

## Tech Stack

**Backend:**
- **Flask** - Web framework
- **Flask-CORS** - Cross-origin request handling
- **Gunicorn** - WSGI server

**Data & ML:**
- **TensorFlow 2.16.1** - Deep learning framework
- **Keras** - Neural network API
- **scikit-learn ≥1.3.0** - Machine learning utilities
- **Pandas** - Data manipulation
- **NumPy** - Numerical computing
- **yfinance** - Financial data retrieval

**Visualization:**
- **Matplotlib** - Data visualization
- **HTML/CSS** - Frontend interface

---

## Project Structure

```
echelon-2026/
├── app.py                 # Flask application
├── requirements.txt       # Python dependencies
├── models/                # Trained ML models
│   ├── silver_predictor.h5
│   └── gold_predictor.h5
├── data/                  # Historical market data
├── templates/             # HTML templates
├── static/                # CSS & frontend assets
└── ml_pipeline/           # Training & preprocessing scripts
```

---

## Installation & Setup

### Local Development

```bash
# Clone the repository
git clone https://github.com/Shashwat-Chavarkar26/echelon-2026.git
cd echelon-2026

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the Flask app
python app.py
```

The app will be available at `http://localhost:5000`

---

## API Endpoints

```
GET  /                          - Home page
GET  /api/prices                - Current commodity prices
GET  /api/predict               - ML price predictions
GET  /api/analysis              - Supply & demand analysis
POST /api/analyze               - Custom analysis request
```

---

## Model Training

The ML models are pre-trained on historical commodity data. To retrain:

```bash
python ml_pipeline/train.py
```

Models use:
- **Input**: Historical price data (OHLCV format)
- **Architecture**: Multi-layer LSTM/Dense networks
- **Output**: Price predictions for next N days

---

## 🚀 Deployment Options

### Option 1: **Render** (Recommended for Flask)
- Free tier available
- Native Python/Flask support
- Easy GitHub integration

[Deploy to Render Guide →](#render-deployment)

### Option 2: **Replit**
- Instant deployment
- Built-in Flask support
- Great for learning

### Option 3: **PythonAnywhere**
- Specialized Python hosting
- Simple configuration
- Reliable uptime

### Option 4: **Railway**
- Modern deployment platform
- Pay-as-you-go pricing
- Excellent Flask support

---

## Render Deployment (Step-by-Step)

1. **Create `render.yaml`** in root:
```yaml
services:
  - type: web
    name: echelon-2026
    env: python
    buildCommand: "pip install -r requirements.txt"
    startCommand: "gunicorn app:app"
    envVars:
      - key: PYTHON_VERSION
        value: 3.9
```

2. **Push to GitHub** (if not already)

3. **Connect to Render:**
   - Go to [render.com](https://render.com)
   - Click "New +" → "Web Service"
   - Connect your GitHub repo
   - Select branch & deploy

4. **Your app will be live** at `https://echelon-2026.onrender.com`

---

## Performance Insights

### Silver vs Gold Analysis
- **Silver volatility**: 15-20% higher than gold
- **Correlation**: 0.87 (strong positive)
- **Demand drivers**: Industrial use, investment demand
- **Forecast accuracy**: 78-82% (RMSE-based)

---

## Future Enhancements

- [ ] WebSocket support for real-time price updates
- [ ] Advanced technical indicators (RSI, MACD, Bollinger Bands)
- [ ] Portfolio optimization recommendations
- [ ] Multi-commodity analysis (Copper, Platinum, Palladium)
- [ ] Mobile app (React Native)
- [ ] User authentication & saved portfolios

---

## Author

**Sha** (Shashwat Chavarkar)  
B.Tech Computer Engineering @ SVKM's Mukesh Patel School  
Roll No: A447 | Div A | Batch B1

GitHub: [@Shashwat-Chavarkar26](https://github.com/Shashwat-Chavarkar26)

---

## License

MIT License - Feel free to use this project for educational and commercial purposes.

---

## Acknowledgments

- YahooFinance (yfinance) for reliable market data
- TensorFlow/Keras community for ML frameworks
- College competition organizers for the opportunity

---

**Questions?** Open an issue or reach out on GitHub!
