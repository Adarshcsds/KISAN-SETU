# 🌾 KisanSetu (किसानसेतु)

### Connecting Farmers, Buyers & Agricultural Markets Through Technology

KisanSetu is an Android-based agricultural market platform designed to bring farmers, buyers and logistics providers together through a unified digital system. It combines market information, commodity listings, demand and supply management, trade workflows, logistics coordination and AI-powered assistance.

The project uses a React frontend packaged for Android with Capacitor, a FastAPI backend, PostgreSQL and machine-learning components.

---

## 🚀 Key Features

- **Farmer & Buyer Registration:** Separate registration and user experiences for agricultural participants.
- **Commodity Listings:** Explore and manage agricultural commodities.
- **Mandi Price Information:** Access agricultural market price information.
- **Demand & Supply Management:** Connect buyer requirements with farmer offerings.
- **Order Management:** Support agricultural trade workflows.
- **Logistics Coordination:** Include logistics-related services in the trading process.
- **Price Prediction:** Machine-learning-based agricultural price forecasting.
- **AI Chatbot:** AI-powered assistance using Google's Gemini API.
- **Community:** A space for agricultural participants to interact.
- **Payments:** Payment-related functionality integrated into the application.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Capacitor]
    B --> C[React + TypeScript Frontend]
    C -->|HTTPS REST API| D[FastAPI Backend]
    D --> E[PostgreSQL Database]
    D --> F[ML Engine]
    D --> G[Google Gemini API]
    D --> H[Market Data Services]
```

### Application Components

| Component | Technology |
|---|---|
| Frontend | React, TypeScript |
| Android Integration | Capacitor |
| Backend | Python, FastAPI |
| API Server | Uvicorn |
| Database | PostgreSQL |
| Machine Learning | NumPy, Pandas, Scikit-learn |
| AI Integration | Google Gemini API |
| API Documentation | Swagger UI, ReDoc |
| Backend Hosting | Render |

## 🛠️ Technology Stack

**Frontend**
- React
- TypeScript
- Vite
- Tailwind CSS
- Lucide React
- Recharts

**Backend**
- Python
- FastAPI
- Uvicorn
- Pydantic
- Psycopg2
- Python-dotenv

**AI & Machine Learning**
- Google GenAI SDK
- NumPy
- Pandas
- Scikit-learn

**Mobile**
- Capacitor
- Android

**Database**
- PostgreSQL

## 🌐 Deployment

| Service | URL |
|---|---|
| FastAPI Backend | https://kisansetu-api-epc0.onrender.com |
| Swagger API Documentation | https://kisansetu-api-epc0.onrender.com/docs |
| ReDoc API Documentation | https://kisansetu-api-epc0.onrender.com/redoc |
| API Health Check | https://kisansetu-api-epc0.onrender.com/api/health |

The Android application uses Capacitor to package the React frontend into an Android application.

## 📂 Project Structure

```text
KISAN-SETU/
│
├── android/                 # Native Android project
├── backend/
│   ├── main.py              # FastAPI application entry point
│   ├── auth.py              # Authentication logic
│   ├── database.py          # PostgreSQL connectivity
│   ├── models.py            # Data models
│   ├── ml_engine.py         # Machine learning engine
│   ├── market_data.py       # Market data functionality
│   ├── routers/             # API route modules
│   ├── migrations/          # Database migrations
│   └── requirements.txt     # Python dependencies
│
├── src/
│   └── services/
│       └── api.ts           # Frontend API service
│
├── public/                  # Static frontend assets
├── data/                    # Project data
├── dist/                    # Production frontend build
├── capacitor.config.ts      # Capacitor configuration
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Local Setup & Installation

### Prerequisites

- Node.js and npm
- Python 3.10 or later
- PostgreSQL
- Android Studio (for Android development)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Adarshcsds/KISAN-SETU.git
cd KISAN-SETU
```

### 2. Set up the frontend

```bash
npm install
```

Create a `.env.local` file in the project root:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000/api
```

### 3. Set up the backend

Create and activate a virtual environment:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Install backend dependencies:

```bash
pip install -r backend/requirements.txt
```

### 4. Configure environment variables

Configure the backend environment with the required PostgreSQL connection details and API credentials.

Example:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password

GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.5-flash
DATA_GOV_API_KEY=your_data_gov_api_key
```

Use your actual database and service credentials. Never commit `.env` files or expose API keys publicly.

### 5. Start the FastAPI backend

Run this command from the repository root:

```bash
uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

Backend documentation:

```text
http://127.0.0.1:8000/docs
```

### 6. Start the React frontend

In a separate terminal:

```bash
npm run dev
```

Vite will display the local development URL in the terminal.

### 7. Build the Android application

Build the frontend:

```bash
npm run build
```

Synchronize the web build with Capacitor:

```bash
npx cap sync android
```

Open the Android project:

```bash
npx cap open android
```

Build and run the Android application using Android Studio.

## 📡 API Documentation

KisanSetu exposes REST API endpoints through FastAPI.

Available API modules include:

- Authentication
- Commodities
- Mandis
- Predictions
- Orders
- Demands and offers
- Logistics
- Payments
- Support
- Administration
- Communities
- Chat

Explore the interactive API documentation:

**[Open Swagger UI](https://kisansetu-api-epc0.onrender.com/docs)**

## 🔐 Security & Configuration

- Keep database credentials and API keys in environment variables.
- Do not commit `.env` files.
- Configure CORS origins appropriately for production.
- Use HTTPS for deployed API communication.
- Protect authentication and payment-related operations with appropriate access controls.

## 🔮 Future Improvements

Potential areas for further development include:

- Improved agricultural price forecasting.
- Expanded market and commodity coverage.
- More logistics integrations.
- Enhanced farmer-buyer matching.
- Additional regional language support.
- Further improvements to mobile usability.

## 👨‍💻 Author

**Adarsh Dubey**

- GitHub: [@Adarshcsds](https://github.com/Adarshcsds)
- LinkedIn: [Adarsh Dubey](https://www.linkedin.com/in/adarsh-sushil-dubey-14b997323/)

## 📄 License

No license information has been specified yet. Please add a license before presenting the project as open source.

---

**KisanSetu — Building stronger connections between farmers, buyers and agricultural markets.** 🌱
