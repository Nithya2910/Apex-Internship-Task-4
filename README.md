# 🚀 Task 4 - Security Enhancements

![PHP](https://img.shields.io/badge/PHP-8.x-blue?style=for-the-badge\&logo=php)
![MySQL](https://img.shields.io/badge/MySQL-Database-orange?style=for-the-badge\&logo=mysql)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.x-purple?style=for-the-badge\&logo=bootstrap)
![Git](https://img.shields.io/badge/Git-Version%20Control-red?style=for-the-badge\&logo=git)
![GitHub](https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge\&logo=github)

## 📌 Project Overview

This repository contains **Task 4 – Security Enhancements** developed as part of the **ApexPlanet Software Pvt. Ltd. Web Development Internship Program**.

In this phase, the blog management system was enhanced by implementing secure coding practices to protect the application from common web vulnerabilities while improving data validation and access control.

---

## 🎯 Objectives

* Secure the application against common web vulnerabilities.
* Prevent SQL Injection using prepared statements.
* Validate user inputs on both client and server sides.
* Implement role-based access control.
* Improve the overall security of the application.

---

## 🛠️ Technologies Used

| Technology  | Purpose                |
| ----------- | ---------------------- |
| PHP         | Server-Side Scripting  |
| MySQL       | Database Management    |
| Bootstrap 5 | Responsive UI          |
| HTML5       | Structure              |
| CSS3        | Styling                |
| JavaScript  | Client-Side Validation |
| Git         | Version Control        |
| GitHub      | Repository Hosting     |

---

## 🔐 Security Features Implemented

### 🛡️ Prepared Statements

* Secure database queries using PDO/MySQLi Prepared Statements.
* Protection against SQL Injection attacks.
* Safe parameter binding.

### ✅ Form Validation

#### Client-Side Validation

* Required fields validation
* Email format validation
* Password strength checks
* JavaScript validation

#### Server-Side Validation

* Input sanitization
* Empty field validation
* Data type validation
* Duplicate username checks

### 👥 User Roles & Permissions

* Admin Role
* Editor/User Role
* Role-based Dashboard Access
* Restricted Edit/Delete Operations

### 🔑 Authentication & Session Security

* Password Hashing using `password_hash()`
* Password Verification using `password_verify()`
* Secure Session Management
* Logout functionality
* Session protection for authenticated pages

### 🛡️ Additional Security Measures

* XSS Prevention using `htmlspecialchars()`
* Secure database configuration
* Authentication checks for protected pages
* Error handling and validation
* Secure access to admin features

---

## ✨ Existing Features

* User Registration
* User Login & Logout
* CRUD Operations
* Search Functionality
* Pagination
* Responsive Bootstrap UI

---

## 📂 Project Structure

```text
apexplanet-internship/
│
├── index.php
├── README.md
│
├── admin/
│   └── dashboard.php
│
├── auth/
│   ├── login.php
│   ├── logout.php
│   ├── register.php
│   └── auth_check.php
│
├── config/
│   └── database.php
│
├── database/
│   └── schema.sql
│
├── includes/
│   ├── auth_helpers.php
│   ├── header.php
│   ├── footer.php
│   └── navbar.php
│
├── posts/
│   ├── create.php
│   ├── edit.php
│   ├── delete.php
│   ├── index.php
│   └── view.php
│
├── assets/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── main.js
│
└── screenshots/
```

---

## ⚙️ Installation & Setup

### Clone Repository

```bash
git clone https://github.com/your-username/apexplanet-internship.git
```

### Navigate to Project

```bash
cd apexplanet-internship
```

### Database Setup

```sql
CREATE DATABASE blog;
```

Import:

```text
database/schema.sql
```

### Configure Database

Update your database credentials in:

```php
config/database.php
```

### Run Application

Place the project inside:

```text
xampp/htdocs/
```

Start Apache and MySQL from XAMPP, then open:

```text
http://localhost/apexplanet-internship/
```

---

## 📸 Features Demonstrated

✅ Prepared Statements

✅ SQL Injection Prevention

✅ Client-Side Validation

✅ Server-Side Validation

✅ Role-Based Access Control

✅ Password Hashing

✅ Session Management

✅ XSS Protection

✅ CRUD Operations

✅ Search & Pagination

---

## 📚 Learning Outcomes

* Secure PHP Development
* SQL Injection Prevention
* Form Validation Techniques
* Authentication & Authorization
* Role-Based Access Control
* Session Security
* Secure Database Programming
* Web Application Security Best Practices

---

## 👨‍💻 Author

**T. Nithya Santhoshini**

B.Tech Student | Web Development Intern

GitHub: https://github.com/your-username

LinkedIn: https://linkedin.com/in/your-profile

---

## 📄 Internship

**ApexPlanet Software Pvt. Ltd.**

**Web Development Internship (PHP & MySQL)**

**Task 4: Security Enhancements**
