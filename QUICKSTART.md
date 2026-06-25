# 🚗 AI-Powered Car Valuation System - Quick Start

## 📦 Installation & Setup

### 1. Clone Repository
```bash
git clone https://github.com/srivigneshr07-IT/ai-powered-car-cost-estimation-final-version.git
cd ai-powered-car-cost-estimation-final-version
```

### 2. Install Dependencies
```bash
pip install -r backend/requirements.txt
```

### 3. Setup Environment Variables
```bash
cp .env.example .env
# Edit .env with your credentials (AWS keys, PostgreSQL details)
```

### 4. Run Backend Server
```bash
cd backend
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 5. Open Frontend
- Open `frontend/index.html` in your browser
- Or use: `python -m http.server 3000` in frontend folder

## 🌐 Access Points
- Backend API: http://localhost:8000
- API Docs: http://localhost:8000/docs
- Frontend: http://localhost:3000 (or open index.html)

## ✅ System Ready!
- Ensemble Model: 12.97% MAPE, 0.8399 R²
- Market Intelligence: 965 real listings
- All features working

## 🔧 Troubleshooting
- If port 8000 busy: `pkill -f uvicorn`
- If imports fail: Ensure you're in `backend` folder
- If frontend issues: Hard refresh (Ctrl+Shift+R)
