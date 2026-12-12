#  AI Wealth Manager

<p align="center">
  <b>AI-Powered Portfolio Analytics & Intelligent Wealth Planning</b>
  <br>
  A smarter way to explore investments, analyze risk, and visualize portfolio performance.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit" alt="Streamlit">
  <img src="https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange?logo=scikitlearn" alt="Machine Learning">
  <img src="https://img.shields.io/badge/GenAI-Gemini-8E75B2" alt="Gemini AI">
</p>

---

## ✨ Overview

**AI Wealth Manager Pro** is an interactive financial analytics application designed to simplify portfolio analysis through **machine learning, financial visualization, and generative AI**.

The platform enables users to explore stock opportunities, understand portfolio risk, simulate investment scenarios, and obtain AI-generated explanations of financial metrics.

## 🚀 Features

| Feature | Description |
|---|---|
| 📊 **Smart Stock Screening** | Analyze IT, Banking, and Pharma stocks using fundamentals, momentum, and volatility. |
| 💼 **Portfolio Planning** | Explore allocations across asset classes based on risk profiles. |
| 📈 **Market Visualization** | Interactive charts for historical prices and market comparisons. |
| 🎲 **Monte Carlo Simulation** | Visualize potential portfolio growth under simplified assumptions. |
| ⚖️ **Portfolio Optimization** | Calculate constrained minimum-volatility stock allocations. |
| 🤖 **AI Financial Assistant** | Gemini-powered explanations of portfolio metrics and insights. |

## 🧠 Tech Stack

**Languages & Frameworks**

`Python` `Streamlit`

**Data & Machine Learning**

`Pandas` `NumPy` `Scikit-learn` `TensorFlow` `SciPy`

**Visualization & APIs**

`Plotly` `yfinance` `Google Gemini API`

## 🏗️ Architecture

```mermaid
flowchart TD
    A[Yahoo Finance Data] --> B[Data Processing]
    B --> C[Stock Scoring Engine]
    B --> D[Portfolio Analytics]
    C --> E[Streamlit Dashboard]
    D --> E
    E --> F[Portfolio Optimization]
    E --> G[Monte Carlo Simulation]
    E --> H[Gemini AI Assistant]
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Wealth-Manager.git
```

### 2. Navigate to the project directory

```bash
cd AI-Wealth-Manager
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure your Gemini API key

Set your `GEMINI_API_KEY` environment variable to enable AI-powered assistance.

For Windows PowerShell:

```powershell
$env:GEMINI_API_KEY="your_api_key"
```

### 5. Run the application

```bash
streamlit run app.py
```

## 🔮 Future Enhancements

- Advanced risk metrics and drawdown analysis
- Dynamic asset allocation
- Enhanced backtesting capabilities
- Explainable ML-based investment insights
- Secure cloud deployment

## ⚠️ Disclaimer

This project is intended for educational and analytical purposes only. Portfolio projections and simulations rely on historical data and simplified assumptions. They do not guarantee future returns and should not be considered financial advice.

---

<p align="center">
  Built with ❤️ using Python, Machine Learning & Generative AI
</p>
