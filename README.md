# Flask + MySQL Cloud Student Deployment Test

This repository contains a lightweight Flask web application integrated
with a MySQL database. It is designed as a practical lab exercise for
cloud computing students to practise deploying a web application and
database integration on a cloud virtual machine such as AWS EC2, Azure
VM, or Google Compute Engine.

The screenshots in this repository document the CloudLab home page,
registration and login pages, user dashboard, and MySQL database
verification.

## 📋 Features Included

-   **User Registration:** Register new accounts with password hashing
    using Werkzeug.
-   **User Login & Session Management:** Session-based login for users
    and administrators.
-   **User Dashboard:** Protected dashboard displaying the logged-in
    user's account details.
-   **Password Reset:** Password update functionality using username or
    email.
-   **Admin Portal:** Admin login and dashboard with user counts and a
    registered-user directory.
-   **Responsive Dark Theme:** Glassmorphism-inspired interface with
    status badges and animations.
-   **MySQL Integration:** Stores account information in the
    `cloud_test_db` database.

## 🏗️ Application Architecture

<img width="1600" height="900" alt="WhatsApp Image 2026-12-02 at 11 27 09 PM" src="https://github.com/user-attachments/assets/212139bf-42f1-48e5-a242-ab4b619c41ce" />

     
**Request flow:** 1. A user opens the application using the EC2 public
IP address and port `5000`. 2. Gunicorn accepts the HTTP request and
serves the Flask application. 3. Flask handles registration, login,
password reset, and dashboard requests. 4. The application reads from or
writes user records to MySQL. 5. After successful login, the user is
redirected to the protected dashboard.

> **Deployment note:** The supplied terminal screenshot confirms
> Gunicorn running with `--bind 0.0.0.0:5000`, and a MySQL/MariaDB CLI
> session showing `cloud_test_db` and the `users` table. It does not
> conclusively show whether MySQL is installed on the same EC2 instance
> or hosted on a separate database server. Configure `MYSQL_HOST` to
> match your actual deployment.

## 🧰 Technologies Used

  Technology             Purpose
  ---------------------- ------------------------------------------------------------
  AWS EC2 / Cloud VM     Hosts the application environment
  Linux / Amazon Linux   Server operating system
  Python                 Application programming language
  Flask                  Web application framework
  Gunicorn               WSGI server for running Flask
  MySQL / MariaDB        Relational database
  PyMySQL                Python-to-MySQL connectivity (as described by the project)
  Werkzeug               Password hashing
  HTML, CSS, Bootstrap   Frontend and responsive styling
  SSH                    Remote server administration

## 🔌 Ports Used

  -----------------------------------------------------------------------
  Port                    Protocol / Service      Purpose
  ----------------------- ----------------------- -----------------------
  **5000/TCP**            Flask / Gunicorn        Web application access;
                                                  confirmed by browser
                                                  URL and Gunicorn bind
                                                  command

  **22/TCP**              SSH                     Remote Linux
                                                  administration; allow
                                                  only trusted IP
                                                  addresses

  **3306/TCP**            MySQL / MariaDB         Default database port;
                                                  confirm it matches your
                                                  MySQL configuration
  -----------------------------------------------------------------------

For an AWS EC2 Security Group, allow inbound TCP `5000` only from the
required client IP range during testing. Restrict SSH `22` to your own
trusted public IP. Do not expose MySQL `3306` to the public internet;
allow it only from the application server or trusted private network.

## 🗄️ MySQL Database Setup & SQL Queries

Run the following commands in the MySQL CLI, or execute the repository's
`schema.sql` file.

### 1. Create the database

``` sql
CREATE DATABASE IF NOT EXISTS `cloud_test_db`
DEFAULT CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

USE `cloud_test_db`;
```

### 2. Create the users table

``` sql
CREATE TABLE IF NOT EXISTS `users` (
    `id` INT AUTO_INCREMENT PRIMARY KEY,
    `username` VARCHAR(50) NOT NULL UNIQUE,
    `email` VARCHAR(100) NOT NULL UNIQUE,
    `password_hash` VARCHAR(255) NOT NULL,
    `role` ENUM('user', 'admin') DEFAULT 'user',
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 3. Insert the default admin account

The project-provided seed SQL uses the following default test account:

-   **Username:** `admin`
-   **Email:** `admin@cloudtest.com`
-   **Password:** `admin123`

Use the admin seed statement supplied in `schema.sql`. The password hash
must correspond to the password expected by the application.

**Security warning:** Change or remove the default admin credentials
before exposing the application to the internet or using it beyond a
temporary lab. Never store real passwords in source control.

### 4. Import `schema.sql`

``` bash
mysql -u root -p < schema.sql
```

### 5. Verify the database

``` sql
SHOW DATABASES;
USE cloud_test_db;
SHOW TABLES;
SELECT * FROM users;
```

The supplied database screenshot shows the `cloud_test_db` database and
a successful query against the `users` table.

## 🚀 Quickstart Instructions

### 1. Clone the repository

Replace `<repository_url>` with your actual Git repository URL.

``` bash
git clone <repository_url>
cd flask_with_mysql
```

### 2. Create and activate a virtual environment

**Windows:**

``` powershell
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

``` bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file from the example template.

**Windows PowerShell:**

``` powershell
Copy-Item .env.example .env
```

**Linux / macOS:**

``` bash
cp .env.example .env
```

Edit `.env` and set the values for your environment:

``` env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_mysql_password
MYSQL_DB=cloud_test_db

SECRET_KEY=replace_with_a_long_random_secret
PORT=5000
```

If MySQL is hosted on another server or managed database service,
replace `MYSQL_HOST` with that database's private endpoint or hostname.
Do not commit `.env` to Git.

### 5. Run the application

For local development:

``` bash
python app.py
```

For the Gunicorn deployment shown in the terminal screenshot:

``` bash
gunicorn --bind 0.0.0.0:5000 app:app --daemon
```

Check the Gunicorn process:

``` bash
ps aux | grep gunicorn
```

Open the application:

``` text
http://localhost:5000
```

For an EC2 deployment, use:

``` text
http://<EC2-PUBLIC-IP>:5000
```

## 🔐 Default Admin Test Credentials

  Field              Test value
  ------------------ -------------------------------------
  Username           `admin`
  Email              `admin@cloudtest.com`
  Password           `admin123`
  Admin login page   `http://localhost:5000/admin/login`

These are lab credentials from the supplied project description. Change
them before any public or production deployment.

## 📸 Project Screenshots

The following selected screenshots are included in the `screenshots/`
directory.

### 1. Home Page -- Application Landing Page

<img width="1917" height="1075" alt="Screenshot 2026-12-02 223347" src="https://github.com/user-attachments/assets/f08dc313-7cae-4bbe-8129-614defcd6da8" />

### 2. User Registration Page

<img width="1917" height="1078" alt="Screenshot 2026-12-02 223502" src="https://github.com/user-attachments/assets/4ff0671d-53b1-4980-b0ae-8506597dc014" />

### 3. User Login Page

<img width="1917" height="1078" alt="Screenshot 2026-12-02 223622" src="https://github.com/user-attachments/assets/9146d387-595b-48d5-b85a-66124c7b4776" />

### 4. User Dashboard

<img width="1917" height="1078" alt="Screenshot 2026-12-02 223658" src="https://github.com/user-attachments/assets/264952f1-c399-4952-91d9-506152885bd3" />

### 5. MySQL Database Verification

<img width="1920" height="1080" alt="Screenshot (7)" src="https://github.com/user-attachments/assets/6688e0c5-1252-4d28-b3d9-198718cc3890" />

## 📂 Project Structure

``` text
flask_with_mysql/
├── app.py                  # Flask routes and PyMySQL logic
├── config.py               # Environment configuration loader
├── schema.sql              # Database schema and admin seed SQL
├── requirements.txt        # Python dependencies
├── .env.example            # Environment variable template
├── .env                    # Local secrets (do not commit)
├── README.md               # Project documentation
├── screenshots/
│   ├── 01-home-page.jpg
│   ├── 02-registration-page.jpg
│   ├── 03-login-page.jpg
│   ├── 04-user-dashboard.jpg
│   └── 05-mysql-database.jpg
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── register.html
│   ├── login.html
│   ├── reset_password.html
│   ├── dashboard.html
│   ├── admin_login.html
│   └── admin_dashboard.html
└── static/
    └── css/
        └── style.css
```

## ✅ Deployment Verification

The supplied screenshots provide evidence of the following:

-   The application home page loads in a browser at port `5000`.
-   The registration page is available.
-   The login page displays a successful registration message.
-   A logged-in user dashboard displays account details.
-   The home page displays a database-connected status.
-   The MySQL/MariaDB CLI shows the `cloud_test_db` database and `users`
    table.
-   Gunicorn `23.0.0` is running with the application bound to
    `0.0.0.0:5000`.

## 🔒 Security Best Practices

-   Do not commit `.env`, passwords, private SSH keys, or other secrets
    to GitHub.
-   Use a strong, unique Flask `SECRET_KEY`.
-   Change the default admin password before public deployment.
-   Store password hashes, never plain-text passwords.
-   Restrict SSH access to trusted IP addresses.
-   Keep MySQL port `3306` private and allow only trusted application
    hosts.
-   Use HTTPS for public deployments.

## 🎯 Learning Outcomes

-   Deploying a Python Flask application on a cloud virtual machine.
-   Configuring Gunicorn to serve a Flask application.
-   Connecting a Flask application to MySQL / MariaDB.
-   Creating and verifying database schemas and records.
-   Configuring environment variables.
-   Testing registration, login, sessions, and dashboard functionality.
-   Performing basic Linux server administration and troubleshooting.

## 🏁 Conclusion

The Flask + MySQL Cloud Student Deployment Test demonstrates a practical
cloud-hosted web application with user registration, login, session
management, and a dashboard. The project combines a Python Flask
backend, Gunicorn application server, and MySQL-compatible database. The
included screenshots document the key application pages, database
verification, and deployment process.

**Project: Flask + MySQL Cloud Student Deployment Test**

**Author: Tushar Thorat**
