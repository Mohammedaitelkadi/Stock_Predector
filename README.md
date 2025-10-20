# 📈 Stock Prediction Portal

<div align="center">

![Stock Prediction Portal](https://img.shields.io/badge/Stock-Prediction-blue?style=for-the-badge&logo=trending-up)
![React](https://img.shields.io/badge/React-18.3.1-61DAFB?style=for-the-badge&logo=react)
![Django](https://img.shields.io/badge/Django-5.0.6-092E20?style=for-the-badge&logo=django)
![Machine Learning](https://img.shields.io/badge/ML-LSTM-orange?style=for-the-badge&logo=tensorflow)

**An intelligent stock market prediction platform powered by LSTM neural networks**

[🚀 Features](#-features) • [🛠️ Tech Stack](#️-tech-stack) • [📦 Installation](#-installation) • [🎯 Usage](#-usage) • [📊 API Documentation](#-api-documentation) • [🤝 Contributing](#-contributing)

</div>

---

## 🌟 Overview

The **Stock Prediction Portal** is a sophisticated web application that leverages advanced machine learning algorithms to predict stock market trends. Built with a modern React frontend and Django REST Framework backend, it provides users with comprehensive stock analysis, interactive visualizations, and AI-powered predictions.

### 🎯 Key Highlights

- **🤖 AI-Powered Predictions**: Utilizes LSTM (Long Short-Term Memory) neural networks for accurate stock forecasting
- **📊 Interactive Visualizations**: Dynamic charts showing price trends, moving averages, and predictions
- **🔐 Secure Authentication**: JWT-based authentication system with protected routes
- **📱 Responsive Design**: Modern, mobile-friendly interface built with React
- **⚡ Real-time Data**: Live stock data integration using Yahoo Finance API
- **📈 Technical Analysis**: Advanced indicators including 100-day and 200-day moving averages

---

## 🚀 Features

### 📊 **Advanced Analytics**
- **Stock Price Visualization**: Interactive charts showing historical price data
- **Moving Averages**: 100-day and 200-day moving average analysis
- **Prediction Models**: LSTM-based neural network predictions
- **Model Evaluation**: Comprehensive metrics including MSE, RMSE, and R² scores

### 🔐 **User Management**
- **Secure Registration**: User account creation with validation
- **JWT Authentication**: Token-based authentication system
- **Protected Routes**: Secure access to prediction features
- **Session Management**: Automatic token refresh and logout

### 🎨 **Modern UI/UX**
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Interactive Dashboard**: Intuitive user interface for stock analysis
- **Real-time Loading**: Dynamic loading states and progress indicators
- **Error Handling**: Comprehensive error management and user feedback

### 📈 **Stock Analysis Tools**
- **Multi-timeframe Analysis**: 10-year historical data analysis
- **Technical Indicators**: Advanced moving average calculations
- **Prediction Accuracy**: Model performance evaluation and metrics
- **Export Capabilities**: Downloadable charts and analysis reports

---

## 🛠️ Tech Stack

### **Frontend**
- **React 18.3.1** - Modern UI library with hooks and functional components
- **Vite** - Lightning-fast build tool and development server
- **React Router DOM** - Client-side routing and navigation
- **Axios** - HTTP client for API communication
- **FontAwesome** - Comprehensive icon library
- **CSS3** - Custom styling and responsive design

### **Backend**
- **Django 5.0.6** - Robust Python web framework
- **Django REST Framework** - Powerful API development toolkit
- **JWT Authentication** - Secure token-based authentication
- **CORS** - Cross-origin resource sharing support
- **SQLite** - Lightweight database for development

### **Machine Learning**
- **TensorFlow/Keras** - Deep learning framework for LSTM models
- **Scikit-learn** - Machine learning utilities and preprocessing
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib** - Data visualization and plotting
- **Yahoo Finance API** - Real-time stock data integration

### **Development Tools**
- **ESLint** - Code quality and consistency
- **Python Decouple** - Environment variable management
- **CORS Headers** - Cross-origin request handling

---

## 📦 Installation

### Prerequisites
- **Node.js** (v16 or higher)
- **Python** (v3.8 or higher)
- **pip** (Python package manager)
- **npm** or **yarn** (Node package manager)

### Backend Setup

1. **Navigate to the backend directory:**
   ```bash
   cd backend-drf
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Python dependencies:**
   ```bash
   pip install django
   pip install djangorestframework
   pip install django-cors-headers
   pip install djangorestframework-simplejwt
   pip install python-decouple
   pip install yfinance
   pip install pandas
   pip install numpy
   pip install matplotlib
   pip install scikit-learn
   pip install tensorflow
   ```

4. **Set up environment variables:**
   Create a `.env` file in the `backend-drf` directory:
   ```env
   SECRET_KEY=your-secret-key-here
   DEBUG=True
   ```

5. **Run database migrations:**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

6. **Start the Django development server:**
   ```bash
   python manage.py runserver
   ```

### Frontend Setup

1. **Navigate to the frontend directory:**
   ```bash
   cd frontend-react
   ```

2. **Install Node.js dependencies:**
   ```bash
   npm install
   ```

3. **Create environment configuration:**
   Create a `.env` file in the `frontend-react` directory:
   ```env
   VITE_BACKEND_ROOT=http://localhost:8000
   ```

4. **Start the development server:**
   ```bash
   npm run dev
   ```

### 🚀 Quick Start

```bash
# Clone the repository
git clone <repository-url>
cd stock-prediction-portal-main

# Start backend (Terminal 1)
cd backend-drf
pip install -r requirements.txt  # Create this file with dependencies
python manage.py runserver

# Start frontend (Terminal 2)
cd frontend-react
npm install
npm run dev
```

---

## 🎯 Usage

### 1. **User Registration & Authentication**
- Navigate to the application URL (typically `http://localhost:5173`)
- Click "Register" to create a new account
- Use "Login" to access existing accounts
- JWT tokens are automatically managed for secure sessions

### 2. **Stock Prediction Analysis**
- Access the dashboard after authentication
- Enter a stock ticker symbol (e.g., AAPL, GOOGL, TSLA)
- Click "See Prediction" to generate analysis
- View comprehensive charts and predictions

### 3. **Understanding the Results**
- **Price Chart**: Historical closing prices over 10 years
- **100-Day Moving Average**: Short-term trend analysis
- **200-Day Moving Average**: Long-term trend analysis
- **LSTM Predictions**: AI-powered future price predictions
- **Model Metrics**: Accuracy indicators (MSE, RMSE, R²)

---

## 📊 API Documentation

### **Authentication Endpoints**

#### `POST /api/auth/register/`
Register a new user account.
```json
{
  "username": "user@example.com",
  "password": "securepassword"
}
```

#### `POST /api/auth/login/`
Authenticate user and receive JWT tokens.
```json
{
  "username": "user@example.com",
  "password": "securepassword"
}
```

### **Prediction Endpoints**

#### `POST /api/predict/`
Generate stock prediction analysis.
```json
{
  "ticker": "AAPL"
}
```

**Response:**
```json
{
  "status": "success",
  "plot_img": "/media/AAPL_plot.png",
  "plot_100_dma": "/media/AAPL_100_dma.png",
  "plot_200_dma": "/media/AAPL_200_dma.png",
  "plot_prediction": "/media/AAPL_final_prediction.png",
  "mse": 0.001234,
  "rmse": 0.035123,
  "r2": 0.987654
}
```

---

## 🏗️ Project Structure

```
stock-prediction-portal-main/
├── 📁 backend-drf/                 # Django REST API
│   ├── 📁 accounts/               # User authentication
│   ├── 📁 api/                    # Stock prediction API
│   ├── 📁 stock_prediction_main/  # Django settings
│   ├── 📄 manage.py               # Django management
│   └── 📄 stock_prediction_model.keras  # Trained LSTM model
├── 📁 frontend-react/             # React application
│   ├── 📁 src/
│   │   ├── 📁 components/         # React components
│   │   │   ├── 📁 dashboard/      # Dashboard components
│   │   │   ├── 📄 Login.jsx       # Authentication
│   │   │   ├── 📄 Register.jsx    # User registration
│   │   │   └── 📄 Header.jsx      # Navigation
│   │   ├── 📄 App.jsx             # Main application
│   │   └── 📄 AuthProvider.jsx    # Authentication context
│   ├── 📄 package.json            # Dependencies
│   └── 📄 vite.config.js          # Vite configuration
└── 📁 Resources/                  # Data and models
    ├── 📄 stock_prediction_model.keras
    ├── 📄 TSLA.csv               # Sample data
    └── 📄 *.ipynb                # Jupyter notebooks
```

---

## 🔧 Configuration

### **Environment Variables**

#### Backend (`.env`)
```env
SECRET_KEY=your-django-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

#### Frontend (`.env`)
```env
VITE_BACKEND_ROOT=http://localhost:8000
```

### **Model Configuration**
- **LSTM Architecture**: 50 neurons, 3 layers
- **Training Data**: 10 years of historical data
- **Sequence Length**: 100 days
- **Features**: Closing prices with MinMax scaling
- **Validation Split**: 30% for testing

---

## 🧪 Testing

### **Backend Testing**
```bash
cd backend-drf
python manage.py test
```

### **Frontend Testing**
```bash
cd frontend-react
npm run test
```

### **API Testing**
Use tools like Postman or curl to test endpoints:
```bash
curl -X POST http://localhost:8000/api/predict/ \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"ticker": "AAPL"}'
```

---

## 🚀 Deployment

### **Production Setup**

1. **Backend Deployment:**
   ```bash
   # Install production dependencies
   pip install gunicorn
   pip install psycopg2-binary  # For PostgreSQL
   
   # Configure production settings
   DEBUG=False
   ALLOWED_HOSTS=your-domain.com
   ```

2. **Frontend Deployment:**
   ```bash
   npm run build
   # Deploy dist/ folder to your hosting service
   ```

3. **Database Migration:**
   ```bash
   python manage.py migrate
   python manage.py collectstatic
   ```

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit your changes**: `git commit -m 'Add amazing feature'`
4. **Push to the branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### **Development Guidelines**
- Follow PEP 8 for Python code
- Use ESLint for JavaScript/React code
- Write comprehensive tests
- Update documentation for new features
- Ensure all tests pass before submitting

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Yahoo Finance** for providing real-time stock data
- **TensorFlow/Keras** for the machine learning framework
- **React Community** for the excellent documentation
- **Django REST Framework** for the robust API toolkit

---

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/your-repo/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-repo/discussions)
- **Email**: support@stockprediction.com

---

<div align="center">

**⭐ Star this repository if you found it helpful!**

Made with ❤️ by the Stock Prediction Team

[🔝 Back to Top](#-stock-prediction-portal)

</div>
