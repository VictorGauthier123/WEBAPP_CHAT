# WebApp Flask - School Project

This project is a web application built with **Flask** that allows:  
- user authentication (sign up / log in / log out),  
- sending messages in a chat by channels,  
- image upload,  
- data persistence in an **SQLite** database.

---

## Features

- **Secure Sign Up / Login**
  - Passwords are hashed using `werkzeug.security` (`pbkdf2:sha256`).
  - User session management via `Flask-Login`.

- **Channel-based Chat**
  - Each user can send text messages.
  - Option to attach an image to a message.
  - Messages are stored in the database and displayed per channel.

- **User Management**
  - Each message is linked to the user who posted it.
  - Users can log out and log back in.

---

## Exemple


![img.png](img_readme/img.png)
---

## Installation

1. **Clone the project**
   ```bash
   git clone https://github.com/VictorGauthier123/webapp_chat.git
   cd webapp_chat
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate    # Linux / macOS
   venv\Scripts\activate     # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```


4. **Initialize the database**
   ```bash
   flask db init
   flask db migrate
   flask db upgrade
   ```

---

## Run the Application

```bash
python app.py
```

Then open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

---

## Usage

- **Sign Up**: via `/register`  
- **Log In**: via `/login`  
- **Chat**: available after login → `/chat/general`  
- **Log Out**: via `/logout`  

---

## Project Structure

```
.
├── app.py              # Main Flask application
├── test.py             # Script to read data from the database
├── migrations/         # Migration scripts (Flask-Migrate)
├── static/
│   └── uploads/        # Uploaded user images
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   └── chat.html
└── site.db             # SQLite database (generated after migration)
```




