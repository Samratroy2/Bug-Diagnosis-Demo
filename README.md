# BugAI – Intelligent Bug Diagnosis Platform

**An AI-assisted platform for software bug diagnosis, knowledge-base search, and fix recommendations.**

## 🌐 Live Demo

- **Frontend:** https://bug-detection-26e4d.web.app
- **Backend API:** https://bug-diagnosis-backend-aarg.onrender.com

## 📌 About the Project

BugAI is an intelligent bug diagnosis platform designed to help developers analyze software errors and discover relevant solutions.

The platform provides a centralized interface for submitting bugs, analyzing error descriptions, searching a knowledge base, and exploring similar bug reports.

The demo version uses a lightweight lexical-search approach with a sample knowledge base of 100 records.

## ✨ Key Features

- **User Authentication:** Account creation and login using Firebase Authentication.
- **Bug Submission:** Submit software bugs for analysis.
- **Bug Analysis:** Analyze submitted bug descriptions and retrieve relevant information.
- **Knowledge Base:** Search existing bug reports and solutions.
- **Semantic Similarity Interface:** Explore related bug reports and potential solutions.
- **Dashboard:** Access the platform's main features from one place.
- **Cloud Deployment:** Frontend hosted on Firebase Hosting and backend hosted on Render.

## 🛠️ Technology Stack

### Frontend
- HTML5
- CSS3
- JavaScript
- Firebase Authentication
- Firebase Firestore

### Backend
- Python
- Flask
- Flask-CORS
- Gunicorn
- NumPy

### Deployment
- Firebase Hosting
- Render
- GitHub

## 🏗️ System Architecture

```text
                 USER
                   |
                   v
          Firebase Hosting
             (Frontend)
                   |
                   v
             Flask Backend
                (Render)
                   |
                   v
          Bug Analysis Engine
                   |
                   v
          Lexical Search Engine
                   |
                   v
        Demo Knowledge Base
             (100 Records)
```

Firebase services handle authentication and frontend-related data, while the Flask backend provides bug analysis and knowledge-base search APIs.

## 🚀 Live Deployment

| Component | Platform | URL |
|---|---|---|
| Frontend | Firebase Hosting | https://bug-detection-26e4d.web.app |
| Backend | Render | https://bug-diagnosis-backend-aarg.onrender.com |
| Source Code | GitHub | https://github.com/Samratroy2/Bug-Diagnosis-Demo |

## ⚙️ Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/Samratroy2/Bug-Diagnosis-Demo.git
```

### 2. Navigate to the Project

```bash
cd Bug-Diagnosis-Demo
```

### 3. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Configure the following environment variables for the demo backend:

```env
BUGAI_DEMO_MODE=1
BUGAI_ALLOW_INDEX_BUILD=0
BUGAI_CORS_ORIGINS=http://127.0.0.1:5000,http://localhost:5000
```

### 5. Start the Backend

```bash
python backend/app.py
```

The backend will be available at:

```text
http://127.0.0.1:5000
```

### 6. Open the Frontend

Open `index.html` in a browser or use a local development server from the project root.

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check backend health |
| GET | `/api/search` | Search the knowledge base |
| POST | `/api/analyze` | Analyze a submitted bug |

### Health Check Example

```text
GET https://bug-diagnosis-backend-aarg.onrender.com/api/health
```

## 📂 Project Structure

```text
Bug-Diagnosis-Demo/
│
├── Analytics/
├── Architecture/
├── Bug-Submission/
├── Create-Account/
├── Dashboard/
├── Knowledge-Base/
├── Knowledge-Base-Growth/
├── Knowledge-Base-Pipeline/
├── login/
├── Semantic-Similarity/
├── Settings/
├── Validation/
├── Workflow/
│
├── backend/
│   └── app.py
│
├── data/
│
├── firebase.js
├── firebase.json
├── index.html
├── requirements.txt
├── .python-version
└── README.md
```

## 🧪 Demo Version Limitations

This publicly deployed version is configured as a lightweight demonstration.

- Uses a sample knowledge base containing 100 records.
- Uses lexical search for bug matching.
- FAISS indexing is disabled.
- Full semantic embedding-based search is not enabled in the demo.
- Knowledge-base index building is disabled.

These settings help keep the demo backend lightweight and suitable for deployment on limited hosting resources.

## 🔮 Future Improvements

- Enable full semantic similarity using sentence embeddings.
- Integrate FAISS for scalable vector search.
- Expand the knowledge base with additional software bug datasets.
- Improve automated fix recommendations.
- Add support for more programming languages and error types.
- Introduce advanced bug analytics and reporting.

## 👨‍💻 Author

**Samrat Roy**

Computer Science and Engineering  
Techno International New Town

GitHub: https://github.com/Samratroy2

---

*BugAI – Making software bug diagnosis smarter and more accessible.*