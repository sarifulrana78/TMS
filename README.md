# ✅ TMS — Task Management System

A simple **Task Management System** built with **PHP, MySQL, and XAMPP** that allows **Admins** and **Employees** to manage tasks, assign roles, track task progress, and receive notifications.


---

## ✨ Features

- 👥 **User Role Management** — Supports two roles: **Admin** and **Employee**
- ✅ **Task Management** — Create, update, delete, and view tasks
- 🗂️ **Task Categorization** — Filter tasks by status and due date
- 🔐 **Authentication & Authorization** — Secure login with role-based access control
- 🔔 **Notifications** — Notify users of assigned tasks and important updates
- 🎯 **Task Filtering** — Filter by priority, status, and deadline
- ⏰ **Task Deadlines** — Track due dates and overdue tasks

---

## 🛠️ Tech Stack

<p align="left">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/php/php-original.svg" alt="php" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original.svg" alt="mysql" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original.svg" alt="html5" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original.svg" alt="css3" width="40" height="40"/>
</p>

- **PHP** — Server-side logic
- **MySQL** — Database
- **HTML/CSS** — Frontend structure & styling
- **XAMPP** — Local development environment (Apache + MySQL + PHP)

---

## 📁 Project Structure

```
TMS/
├── app/                    # Application logic
├── css/                    # Stylesheets
├── img/                    # Images & assets
├── inc/                    # Shared includes (headers, footers, etc.)
├── DB.sql                  # Database schema
├── task_management_db.sql  # Full database with sample data
├── DB_connection.php       # Database connection config
├── index.php               # Entry point
├── login.php / logout.php  # Authentication
├── tasks.php / my_task.php # Task listing & personal tasks
├── create_task.php         # Create new task
├── edit-task.php / edit-task-employee.php
├── delete-task.php
├── user.php / add-user.php / edit-user.php / delete-user.php
├── profile.php / edit_profile.php
└── notifications.php
```

---

## 🚀 Getting Started

### Requirements
- **XAMPP** (PHP, MySQL, Apache)
- **PHP** 7.4 or higher
- **MySQL** 5.7 or higher

### Installation

1. **Clone the repository into your XAMPP `htdocs` folder**
   ```bash
   cd C:/xampp/htdocs
   git clone https://github.com/sarifulrana78/TMS.git
   ```

2. **Start Apache & MySQL** from the XAMPP Control Panel

3. **Import the database**
   - Open **phpMyAdmin** (`http://localhost/phpmyadmin`)
   - Create a new database
   - Import `task_management_db.sql` (or `DB.sql`)

4. **Configure the database connection**
   - Update credentials in `DB_connection.php` if needed

5. **Run the project**
   - Visit `http://localhost/TMS` in your browser

---

## 🔑 Default Login Credentials

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `123` |
| Employee | `john` | `123` |

> ⚠️ Change default credentials before using this in any real/production environment.

---

## 👤 Author

**Sariful Islam Rana**
- GitHub: [@sarifulrana78](https://github.com/sarifulrana78)
- LinkedIn: [sariful-islam-rana](https://www.linkedin.com/in/sariful-islam-rana)
- Email: sarifulislam536@gmail.com

---

## 🤝 Contributing

Contributions are welcome! Fork the repository, make your changes, and submit a pull request.

---

## 📄 License

This project is open-source and available under the **MIT License**.
