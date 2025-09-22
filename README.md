# ESSU-CCS Entrance Examination System

A **web-based entrance exam platform** built for the College of Computer Studies (CCS), Eastern Samar State University – Guiuan Campus.  

This project was developed to make the **student entrance exam process seamless and digital**, reducing the hassle of manual exams for both students and faculty. It allows students to register, take a timed exam, and instantly view results, while providing faculty with a dashboard to manage questions, track performance, and export data.


## 🚀 Features

### 👨‍🎓 Student
- Registration form (name, LRN, strand, etc.)
- 10-minute multiple-choice exam with real-time timer & navigation
- Instant results with **PDF download**
- Retake prevention (based on unique LRN)

### 🧑‍💼 Admin Dashboard
- **Question Management** – add, edit, delete questions with options
- **Student Records** – view all takers with score and timestamp, filter by strand
- **Export Tools** – one-click export to Excel for both questions and records


## 🛠️ Tech Stack
- **PHP** (procedural) + **MySQL/MariaDB**
- Frontend: **HTML, CSS, JavaScript**
- Tested on **XAMPP** (PHP 8.x, MariaDB 10.x)


## 📂 Project Structure
- `index.php` – Student registration & Admin login
- `form.php` – Exam UI (questions, timer, submit)
- `submit-exam.php` – Score calculation & storage
- `admin-dashboard.php` – Admin features
- `add-question.php`, `edit-question.php`, `delete-question.php` – Question CRUD
- `export_questions.php`, `export_students.php` – Excel exports
- `classes/connection.php` – DB connection
- `student_db.sql`, `admin_quiz.sql` – Database schema & seed data
- `js/` – client-side scripts (exam & UI logic)


## ⚡ Installation (Local / XAMPP)
1. Copy this folder to `C:\xampp\htdocs\ccs-exam`
2. Create the database in phpMyAdmin:
   - DB name: `student_db`
   - Import `student_db.sql`
   - (Optional) Import `admin_quiz.sql` for sample questions
3. Update DB settings in `classes/connection.php` if needed.
4. Run Apache + MySQL in XAMPP, then open:
   - `http://localhost/ccs-exam/index.php`


## 🧑‍💻 Usage
**Student Flow**
1. Register with unique 12-digit LRN.
2. Take the timed exam (10 mins).
3. Submit → see score → download as PDF.
4. No retakes allowed per LRN.

**Admin Flow**
1. Login via `index.php`.
2. Manage questions, filter/view records, export data.


## 🔐 Security Notes
- Passwords should be stored using `password_hash` & `password_verify`.
- Protect admin pages with session checks.
- Sanitize inputs, enforce validation.
- Review all queries for prepared statement usage.



## 📊 Database Schema (Simplified)
- `admin (id, username, password)`
- `admin_quiz (id, question, options, answer, created_at)`
- `student (id, name, lrn, strand, phone, gender, score, exam_date)`



## 👥 Team & Contributions
This project was built as a **collaborative effort** by CCS students.  
- Core contributors: [@jersoncaibog](https://github.com/jersoncaibog), [@codewmarx](https://github.com/codewmarx)  


## ⚖️ License
For institutional/academic use within **ESSU-CCS** unless otherwise noted.
