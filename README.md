# 📬 Notification App (Email + SMS + Realtime)

## 🚀 Overview

A simple full‑stack app to send **Email** and **SMS** notifications with **realtime delivery updates**. Built with:

* **Frontend:** Vite.js (React)
* **Backend:** FastAPI (Python)
* **Database:** SQLite
* **Email Provider:** Ethereal SMTP (sandbox)
* **SMS Provider:** Twilio (trial account)
* **Realtime Updates:** WebSockets

---

## ✨ Features

* Send **Email notifications** (sandbox inbox using Ethereal).
* Send **SMS notifications** (real SMS via Twilio trial account).
* Realtime delivery status updates via WebSocket.
* Store notification history in SQLite database.
* Simple React UI with two forms (Email + SMS) and a live status table.

---

## 🔧 Tech Stack

### Frontend

* Vite.js (React)
* Fetch API (to call backend)
* WebSocket client

### Backend

* FastAPI (Python)
* FastAPI-Mail (for SMTP / Ethereal)
* Twilio Python SDK (for SMS)
* SQLAlchemy + SQLite
* FastAPI WebSockets

---

## 📂 Project Structure

```
notification-app
├── backend/
│   ├── main.py              # FastAPI entrypoint
│   ├── models.py            # SQLAlchemy models (Notification)
│   ├── schemas.py           # Pydantic schemas
│   ├── routes/
│   │   ├── email.py         # Email endpoints
│   │   ├── sms.py           # SMS endpoints
│   │   └── ws.py            # WebSocket endpoint
│   ├── services/
│   │   ├── email_service.py # Ethereal SMTP logic
│   │   ├── sms_service.py   # Twilio SMS logic
│   │   └── logger.py        # DB logging helper
│   ├── database.py          # SQLite config
│   ├── .env                 # Secrets (SMTP, Twilio, DB URL)
│   └── requirements.txt
│
└── frontend/
    ├── index.html
    ├── src/
    │   ├── App.jsx          # Root app
    │   ├── components/
    │   │   ├── EmailForm.jsx
    │   │   ├── SmsForm.jsx
    │   │   └── NotificationTable.jsx
    │   ├── services/
    │   │   ├── api.js       # Fetch helpers
    │   │   └── ws.js        # WebSocket client
    │   └── styles/
    │       └── main.css
    └── package.json
```

---

## ⚙️ Setup & Installation

### 1. Clone Repo

```bash
git clone https://github.com/YOUR-USERNAME/notification-app.git
cd notification-app
```

### 2. Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate   # or venv\Scripts\activate on Windows
pip install -r requirements.txt
```

Create a `.env` file in `backend/`:

```ini
# Ethereal SMTP (replace with generated creds)
SMTP_SERVER=smtp.ethereal.email
SMTP_PORT=587
SMTP_USER=your_ethereal_username
SMTP_PASS=your_ethereal_password

# Twilio
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_auth
TWILIO_PHONE_NUMBER=+1234567890

# Database
DATABASE_URL=sqlite:///./notifications.db
```

Run the backend:

```bash
uvicorn main:app --reload
```

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## 🛠 How It Works

1. User submits **Email** or **SMS** form in frontend.
2. FastAPI backend receives request and validates input.
3. Backend:

   * For Email → uses **Ethereal SMTP** to deliver.
   * For SMS → uses **Twilio API** to send.
4. Backend stores notification in SQLite DB.
5. WebSocket pushes realtime delivery status to frontend.
6. Frontend updates the live table instantly.

---

## ✅ Next Steps

* [ ] Implement **backend first** (FastAPI + providers + DB).
* [ ] Add **frontend forms + WebSocket client**.
* [ ] Deploy (optional).

---

## 📌 Notes

* Ethereal SMTP is **only for development/testing**. Use Resend/SendGrid for production.
* Twilio trial accounts can only send SMS to **verified numbers**.
* Realtime updates are simulated: status changes will be pushed via WebSocket for UX.
