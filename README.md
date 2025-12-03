# Ojoto Union NA1 Community Platform

A comprehensive community management platform for Ojoto Union NA1 members built with Flask.

## 🌟 Features

- **Community Announcements** - Share important updates and news
- **Q&A Forum** - Ask questions and get answers from community members
- **Discussion Forums** - Engage in community conversations
- **Member Directory** - Connect with other community members
- **Photo Gallery** - Share and view community photos
- **Volunteer Opportunities** - Find ways to contribute to the community
- **Admin Panel** - Manage users, announcements, and volunteer opportunities

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- **Python 3.8 or higher** (Python 3.13.9 recommended)
- **pip** (Python package installer)

You can check your Python version by running:
```bash
python --version
```

## 🚀 Installation & Setup

### Step 1: Clone or Download the Repository

If you have the repository URL:
```bash
git clone https://github.com/your-username/ojoto-union-na1.git
cd ojoto-union-na1
```

Or if you already have the project folder, navigate to it:
```bash
cd ojoto-union-main
```

### Step 2: Install Dependencies

Install the required Python packages using pip:

```bash
pip install flask flask-sqlalchemy
```

Or if you prefer to install all dependencies at once:
```bash
pip install -r requirements.txt
```

**Note:** If you don't have a `requirements.txt` file, the main dependencies are:
- `flask` - Web framework
- `flask-sqlalchemy` - Database ORM
- `werkzeug` - Security utilities (usually comes with Flask)

### Step 3: Verify Installation

You can verify that Flask is installed correctly by running:
```bash
python -c "import flask; print('Flask installed successfully!')"
```

## ▶️ Running the Application

### Method 1: Direct Python Execution

Simply run the application using Python:

```bash
python app.py
```

### Method 2: Using Flask CLI (Alternative)

If you have Flask CLI installed, you can also run:

```bash
flask run
```

Or with specific host and port:

```bash
flask run --host=0.0.0.0 --port=5000
```

## 🌐 Accessing the Application

Once the server starts, you will see output similar to:

```
✅ Database tables created successfully!
🚀 Website running at: http://127.0.0.1:5000
✅ Database is ready with updated schema
📝 You can now register and login
❓ Q&A Forum is now active
👥 Member Directory is ready
💬 Discussion Forums are implemented
🔧 Admin Panel is now available at /admin/dashboard
 * Serving Flask app 'app'
 * Debug mode: on
 * Running on http://127.0.0.1:5000
```

**Open your web browser and navigate to:**
- **Local access:** http://127.0.0.1:5000
- **Network access:** http://192.168.1.12:5000 (your local IP may vary)

## 📁 Project Structure

```
ojoto-union-main/
│
├── app.py                 # Main application file
├── README.md              # This file
│
├── instance/              # Database instance folder
│   └── ojoto_union.db     # SQLite database (auto-created)
│
├── static/                # Static files (CSS, JS, images)
│   ├── css/
│   │   ├── main.js
│   │   ├── responsive.css
│   │   └── style.css
│   └── images/
│       └── [various images]
│
└── templates/             # HTML templates
    ├── admin/
    │   ├── announcements.html
    │   ├── dashboard.html
    │   ├── users.html
    │   └── volunteers.html
    ├── base.html
    ├── index.html
    ├── login.html
    ├── register.html
    └── [other templates]
```

## 🗄️ Database

The application uses **SQLite** database which is automatically created in the `instance/` folder when you first run the application.

- **Database file:** `instance/ojoto_union.db`
- **Auto-initialization:** Database tables are created automatically on first run
- **Reset database:** Visit `/reset-db` route (development only) to reset the database

## 👤 Getting Started

1. **Register a new account:**
   - Navigate to http://127.0.0.1:5000/register
   - Fill in your username, email, and password
   - Choose your role (student, coordinator, etc.)

2. **Login:**
   - Go to http://127.0.0.1:5000/login
   - Enter your credentials

3. **Explore Features:**
   - View announcements on the homepage
   - Ask questions in the Q&A Forum
   - Browse member directory
   - Check volunteer opportunities
   - View photo gallery

4. **Admin Access:**
   - Admin panel available at `/admin/dashboard`
   - Requires admin privileges (set `is_admin=True` in database)

## 🔧 Configuration

The application configuration is set in `app.py`:

```python
app.config['SECRET_KEY'] = 'ojoto-union-secret-key-2024'
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///ojoto_union.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
```

**For production:** Change the `SECRET_KEY` to a secure random string.

## 🛑 Stopping the Server

To stop the running server, press:
- **Windows/Linux:** `CTRL + C` in the terminal
- **Mac:** `CMD + C` in the terminal

## 🐛 Troubleshooting

### Port Already in Use
If port 5000 is already in use, you can:
1. Stop the other application using port 5000
2. Or modify `app.py` to use a different port:
   ```python
   app.run(debug=True, host='0.0.0.0', port=5001)
   ```

### Database Errors
If you encounter database errors:
- Delete the `instance/ojoto_union.db` file
- Restart the application (it will recreate the database)

### Missing Dependencies
If you get import errors:
```bash
pip install flask flask-sqlalchemy werkzeug
```

### Python Not Found
Make sure Python is installed and added to your PATH:
```bash
python --version
```

## 📝 Development Notes

- **Debug Mode:** Currently enabled for development
- **Database:** SQLite (suitable for development and small deployments)
- **Production:** Use a production WSGI server (e.g., Gunicorn, uWSGI) for production deployment

## 🔐 Security Notes

⚠️ **Important:** This is a development server. For production:
- Change the `SECRET_KEY` to a secure random value
- Use a production WSGI server
- Enable HTTPS
- Set `debug=False` in production
- Use a proper database (PostgreSQL, MySQL) instead of SQLite for production

## 📞 Support

For issues or questions, please refer to the project documentation or contact the development team.

## 📄 License

[Add your license information here]

---

**Happy Coding! 🎉**
