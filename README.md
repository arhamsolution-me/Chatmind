# 🧠 ChatMind - Real-Time Messaging Platform

![ChatMind Banner](https://img.shields.io/badge/ChatMind-Connect_with_Friends-818cf8?style=for-the-badge&logo=messenger)
![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.3.3-000000?style=for-the-badge&logo=flask&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-Real--time-010101?style=for-the-badge&logo=socket.io&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

ChatMind is a modern, responsive real-time messaging platform built with Flask and Socket.IO. It features a sleek glassmorphic UI, secure authentication, and a wide array of social features designed for seamless communication.

---

## ✨ Key Features

- ⚡ **Real-Time Messaging:** Instant message delivery using WebSockets (Socket.IO).
- 🔐 **Secure Authentication:** 
  - Password hashing with Bcrypt.
  - Email verification with OTP.
  - Google OAuth integration.
- 👥 **Social Connectivity:**
  - Friend request system.
  - Group chats & announcements.
  - User status tracking (Online/Offline/Last Seen).
- 📁 **Rich Media:**
  - File uploads and sharing.
  - Profile picture management.
  - Message reactions (Emojis).
- 🛠️ **Advanced Tools:**
  - Message search & filtering.
  - Scheduled messages.
  - Message templates.
  - Chat export functionality.
- 🎨 **Premium UI:**
  - Glassmorphic design.
  - Responsive layout for mobile & desktop.
  - Interactive animations.

---

## 🚀 Tech Stack

- **Backend:** Python, Flask, Flask-SocketIO
- **Frontend:** HTML5, CSS3 (Vanilla), JavaScript (ES6+)
- **Database:** SQLite
- **Security:** Bcrypt, Authlib (Google OAuth)
- **Communication:** SMTP (Email OTP), smtplib

---

## 🛠️ Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/your-username/chatmind.git
cd chatmind
```

### 2. Create a virtual environment
```bash
python -m venv venv
# On Windows:
.\venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create a `.env` file in the root directory:
```env
# Flask Configuration
SECRET_KEY=your-secret-key

# Email Configuration (for OTP)
SENDER_EMAIL=your-email@gmail.com
SENDER_PASSWORD=your-app-password
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587

# Google OAuth (Optional)
GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-client-secret
GOOGLE_REDIRECT_URI=http://127.0.0.1:5001/auth/google/callback
```

### 5. Run the application
```bash
python backend/app.py
```
Open your browser and visit `http://127.0.0.1:5001`.

---

## 📂 Project Structure

```text
chatmind/
├── backend/
│   └── app.py              # Main Flask application & Socket.IO logic
├── frontend/
│   ├── static/             # CSS, JS, and Images
│   └── templates/          # HTML templates
├── database/
│   └── users.db            # SQLite database (auto-generated)
├── venv/                   # Virtual environment
├── .env                    # Environment variables
├── requirements.txt        # Python dependencies
└── README.md               # You are here!
```

---

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📬 Contact

Project Link: [https://github.com/your-username/chatmind](https://github.com/your-username/chatmind)
