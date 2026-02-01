Flask Blog Application

A basic blog application built using Flask.
This project is created for learning purposes and demonstrates core Flask concepts.

Features :

  User registration and login
  
  Password hashing using Flask-Bcrypt
  
  Create, update, and delete blog posts
  
  User profiles with profile picture upload
  
  Pagination of posts
  
  Password reset functionality using email
  
  SQLite database with SQLAlchemy ORM

Technologies Used :

  Python
  
  Flask
  
  Flask-SQLAlchemy
  
  Flask-Login
  
  Flask-Bcrypt
  
  Flask-Mail
  
  SQLite

Project Structure :

  flask_blog/
  ├── flaskblog/
  │ ├── init.py
  │ ├── routes.py
  │ ├── models.py
  │ ├── forms.py
  │ ├── static/
  │ └── templates/
  ├── run.py
  ├── .gitignore
  └── README.md

How to Run the Project :

  Clone the repository
  git clone https://github.com/arushi-weber/flask_blog.git
  
  cd flask_blog
  
  Create and activate a virtual environment
  python -m venv flask_env
  source flask_env/Scripts/activate
  
  Install dependencies
  pip install -r requirements.txt
  
  Set environment variables
  export EMAIL_USER=your_email@gmail.com
  
  export EMAIL_PASS=your_app_password
  
  Run the application
  python run.py
  
  Open your browser and visit
  http://127.0.0.1:5000

Notes :

- Email password reset requires a Gmail App Password

- Environment variables are not committed to the repository

- This project is intended for educational use

Author :

Arushi Banyal
