# Office Management System

A web-based Office Management System built with Flask and MySQL. This system allows you to manage employees, departments, projects, tasks, attendance, leaves, assets, notices, complaints, and users from a single dashboard.

---

## Features

- **Employee Management:** Add, edit, view, and delete employee records.
- **Department Management:** Organize employees into departments.
- **Project & Task Management:** Assign projects and tasks to employees, track progress.
- **Attendance Tracking:** Mark and view daily attendance for employees.
- **Leave Management:** Employees can apply for leave; admins can approve/reject.
- **Asset Management:** Track office assets and assign them to employees.
- **Notice Board:** Post and view important office notices.
- **Complaint System:** Employees can submit complaints; admins can manage them.
- **User Roles:** Admin and Employee roles with different permissions.
- **Search & CRUD:** Search and perform CRUD operations in all modules.
- **Responsive Dashboard:** Clean, responsive UI for desktop and mobile.

---

## Tech Stack

- **Backend:** Flask (Python)
- **Database:** MySQL
- **Frontend:** HTML, CSS (custom + FontAwesome)
- **Database Access:** MySQL Connector (raw SQL queries)

---

## Project Structure

```
app.py                  # Main Flask application
config.py               # Database configuration
requirements.txt        # Python dependencies
database/
    schema.sql          # MySQL schema and seed data
static/
    css/                # Custom stylesheets
    images/             # Project images/assets
templates/
    *.html              # Jinja2 HTML templates
```

---

## Setup Instructions

1. **Clone the repository**

   ```sh
   git clone <repo-url>
   cd officemang
   ```

2. **Install dependencies**

   ```sh
   pip install -r requirements.txt
   ```

3. **Set up the database**

   - Ensure MySQL is running on your system.
   - Edit `config.py` to match your MySQL username and password if needed.
   - Create the database and tables, and insert sample data:

     ```sh
     mysql -u root -p < database/schema.sql
     ```

4. **Run the application**

   ```sh
   python app.py
   ```

   The app will be available at [http://127.0.0.1:5000](http://127.0.0.1:5000).

---

## Default Users

- **Admin Login:**  
  - Username: `admin_user`  
  - Password: `admin123`

- **Employee Logins:**  
  - See `database/schema.sql` for sample employee usernames and passwords.

---

## Customization

- **Database:** Update `config.py` for your MySQL credentials and database name.
- **UI:** Edit HTML templates in `templates/` for layout and design changes.
- **Static Files:** Add or modify CSS/images in `static/`.

---

## License

This project is for educational purposes only.

---

**Developed
