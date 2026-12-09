# 🩺 MedSense AI – Healthcare Intelligence Platform

<p align="center">

**Your Health, Smarter and Simpler.**

An AI-powered healthcare platform designed to make healthcare more accessible, organized, and personalized.

</p>

---

## 🌟 About MedSense

MedSense AI is a full-stack healthcare platform that brings multiple healthcare services together in one place. It helps users understand their symptoms, analyze medical reports, manage medicines, track daily health activities, and find nearby hospitals.

The platform uses **React.js, Django, Machine Learning, and Google Gemini AI** to provide an easier and smarter healthcare experience.

Our goal is to help people take better care of their health through technology.

---

## 🚨 Problems We Are Solving

Many people face common healthcare difficulties:

1. **Forgetting Medicines:** People often forget to take their medicines at the correct time.
2. **Lack of Health Guidance:** Users find it difficult to understand symptoms and basic health information.
3. **Finding Nearby Hospitals:** Searching for nearby hospitals can take time.
4. **Poor Health Tracking:** People do not regularly monitor their sleep, water intake, and exercise.
5. **Multiple Healthcare Applications:** Users need different applications for different healthcare services.

**Our Solution:** MedSense combines these services into one easy-to-use healthcare platform.

---

## ✨ Features

### 1. 🤖 AI Health Assistant
- AI-powered healthcare chatbot.
- Answers health-related questions.
- Provides easy-to-understand health information.
- Supports separate chat sessions.
- Maintains chat history.
- Supports multiple languages.

### 2. 🧬 Symptom & Disease Analysis
- Users can enter their symptoms.
- Uses a trained machine learning model to analyze symptoms.
- Predicts possible health conditions based on the dataset.
- Provides relevant health insights.

*Note: Predictions are informational and do not replace professional medical diagnosis.*

### 3. 📄 Medical Report Analysis
- Upload medical reports.
- AI-assisted report analysis.
- Explains medical information in simpler language.
- Helps users understand important report details.

### 4. 💊 Medicine Tracker & Smart Reminders
- Add medicine names and dosages.
- Set medicine schedules and reminder times.
- Track taken and pending medicines.
- Receive email reminders through SMTP.
- SMS reminders through TextBee (when configured).
- Track medicine adherence.

### 5. 🏥 Nearby Hospital Finder
- Finds hospitals based on the user's location.
- Interactive map integration.
- Displays nearby hospital locations.
- Provides directions using Google Maps.
- Includes hospital search filters.

### 6. 💧 Daily Health Tracker
Monitor daily health activities:

- Water intake.
- Sleep duration.
- Daily steps and exercise.
- Medicine completion.

### 7. 📊 Health Score
- Calculates a health score using tracked activities.
- Displays daily health progress.
- Encourages users to maintain healthy habits.
- Helps users monitor their consistency.

### 8. 🔐 User Authentication
- User registration.
- Secure login.
- JWT-based authentication.
- Forgot password functionality.
- OTP/email verification.
- Protected API endpoints.

---

## 🖼️ Application Preview

Add your actual application screenshots in the `screenshots` folder.

| Dashboard | AI Health Assistant |
|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![AI Chat](screenshots/chat.png) |

| Medicine Tracker |
|---|
| ![Medicine Tracker](screenshots/medicines.png) |

---

## 🏗️ System Architecture

MedSense follows a full-stack client-server architecture.

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Axios HTTP Requests]
    C --> D[Django REST Framework]
    D --> E[Views and Business Logic]
    E --> F[Serializers]
    E --> G[Database - SQLite]
    E --> H[Machine Learning Model]
    E --> I[Google Gemini AI]
    E --> J[External APIs]
    J --> K[Overpass API]
    J --> L[TextBee and SMTP]
    F --> M[JSON Response]
    M --> B
    B --> N[Updated User Interface]
```

### How Frontend and Backend Communicate

1. Users interact with the React frontend.
2. Axios sends HTTP requests to Django.
3. Django REST Framework receives the requests.
4. Views process the business logic.
5. Models communicate with the database.
6. AI models or external APIs are called when needed.
7. Serializers convert the response into JSON.
8. React receives the response and updates the interface.

---

## 🔄 Application Workflow

```mermaid
flowchart TD
    A[Open MedSense] --> B[Register / Login]
    B --> C[User Dashboard]
    C --> D[AI Health Chat]
    C --> E[Symptom Analysis]
    C --> F[Upload Medical Report]
    C --> G[Medicine Tracker]
    C --> H[Hospital Finder]
    C --> I[Daily Health Tracking]
    D --> J[AI Response]
    E --> K[ML Prediction]
    F --> L[Report Explanation]
    G --> M[Email / SMS Reminders]
    H --> N[Nearby Hospitals]
    I --> O[Health Score]
```

---

## 🛠️ Technology Stack

### Frontend
- React.js 18
- Vite
- JavaScript
- Tailwind CSS
- Axios
- React Router
- Framer Motion
- Leaflet
- Lucide React

### Backend
- Python
- Django 5
- Django REST Framework
- JWT Authentication
- SQLite
- APScheduler

### AI & Machine Learning
- Python
- Scikit-learn
- Healthcare Datasets
- Google Gemini AI

### External APIs & Services

| API / Service | Purpose |
|---|---|
| Google Gemini API | AI chatbot and AI-assisted responses |
| Overpass API | Nearby hospital data |
| OpenStreetMap | Map data |
| Leaflet | Interactive maps |
| TextBee API | SMS notifications |
| SMTP | Email notifications |
| Browser Geolocation | Current user location |

---

## 📂 Project Structure

```text
MedSense/
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Chat.jsx
│   │   │   ├── Medicines.jsx
│   │   │   ├── HospitalMap.jsx
│   │   │   ├── Auth.jsx
│   │   │   └── About.jsx
│   │   │
│   │   ├── components/
│   │   ├── context/
│   │   ├── services/
│   │   │   └── api.js
│   │   └── hooks/
│   │
│   └── package.json
│
├── backend/
│   ├── api/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── serializers.py
│   │   ├── urls.py
│   │   ├── ai_engine.py
│   │   ├── scheduler.py
│   │   └── datasets/
│   │
│   ├── medsense_backend/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   │
│   ├── manage.py
│   └── requirements.txt
│
└── README.md
```

*The folder names above are illustrative; adjust them to match your actual repository.*

---

## ⚙️ Installation & Setup

Follow these steps to run MedSense locally.

### Prerequisites

- Python 3.10 or above
- Node.js and npm
- Git
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/Swaliha1410/Medsense_AI.git

cd Medsense_AI
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run database migrations:

```bash
python manage.py migrate
```

Start the Django server:

```bash
python manage.py runserver
```

Backend runs at:

`http://localhost:8000/`

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

Frontend runs at:

`http://localhost:5173/`

---

## 🔑 Environment Variables

Create a `.env` file in the backend directory.

```env
SECRET_KEY=your_django_secret_key
DEBUG=True

GEMINI_API_KEY=your_gemini_api_key

TEXTBEE_API_KEY=your_textbee_api_key
TEXTBEE_DEVICE_ID=your_device_id

EMAIL_HOST_USER=your_email@gmail.com
EMAIL_HOST_PASSWORD=your_email_app_password

DATABASE_URL=sqlite:///db.sqlite3
```

**Important:**
- Never upload your actual API keys or passwords to GitHub.
- Add `.env` and `venv/` to `.gitignore`.
- Keep `DEBUG=False` in production.

---

## 🔮 Future Scope

We plan to improve MedSense with more advanced healthcare technologies:

1. **IoT Smart Pill Box:** Automatically track medicine usage.
2. **Smart Water Bottle:** Monitor daily water consumption.
3. **Smart Watch Integration:** Collect activity, sleep, and heart-rate data.
4. **Real-Time Health Monitoring:** Monitor health indicators through connected devices.
5. **Voice Assistant:** Allow users to interact with MedSense through voice.
6. **Advanced AI Recommendations:** Provide more personalized wellness insights.

---

## 👥 Our Team

| Name | Role |
|---|---|
| Swaliha Shaikh | Project Lead & Full Stack Developer |
| Sahil Katariya | AI/ML Developer |
| Zaid Ghanchi | Django Developer |

---

## 🎯 Project Objective

Our objective is to make healthcare easier and more accessible by combining Artificial Intelligence, Machine Learning, and modern web technologies into one platform.

**MedSense – Your Health, Our Intelligence.** 💙

---

## 📜 License

This project is developed for educational purposes.

---

## 🔗 Project Links

- **GitHub Repository:** https://github.com/Swaliha1410/Medsense_AI

---

<p align="center">
  Made with ❤️ by Team MedSense
</p>
