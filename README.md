
# 📘 Attendance Management System

🚀 A mini project developed as part of my **B.Tech Computer Science** journey.
This system helps **simplify and digitize attendance tracking** for students and faculty, improving accuracy, reducing manual effort, and providing real-time insights into attendance records.

---

## ✨ Features

* 👨‍🏫 **Faculty Dashboard** – Mark and manage student attendance easily.
* 🎓 **Student Dashboard** – View attendance history and course schedules.
* 🧑‍💼 **Admin Panel** – Add departments, assign subjects, and manage faculty & students.
* 📊 **Reports** – Generate attendance reports and insights.
* 💾 **Excel Upload Support** – Import student and faculty data quickly.
* 🔐 **Authentication System** – Secure login for Admin, Faculty, and Students.

---

## 🛠️ Tech Stack

| Component    | Technology                 |
| ------------ | -------------------------- |
| **Frontend** | Flutter                    |
| **Backend**  | PHP                        |
| **Database** | MySQL (via XAMPP)          |
| **Server**   | Localhost (Apache - XAMPP) |

---

## ⚙️ Installation & Setup

### 🔹 1. Clone the Repository

```bash
git clone https://github.com/Ibrahimnaseef/attendance-management-system-flutter.git
cd attendance-management-system-flutter
```

---

### 🔹 2. Setup Backend (PHP + XAMPP)

1. **Install XAMPP**
   Download from 👉 [https://www.apachefriends.org/](https://www.apachefriends.org/)

2. **Locate the `htdocs` folder**
   It’s usually found here:

   ```
   C:\xampp\htdocs\
   ```

3. **Copy the backend folder**

   * Inside your cloned project, locate the folder named:

     ```
     localconnect
     ```
   * Copy this folder and paste it inside your XAMPP `htdocs` directory:

     ```
     C:\xampp\htdocs\localconnect
     ```

4. **Start XAMPP services**

   * Open XAMPP Control Panel.
   * Start **Apache** and **MySQL**.

5. **Setup the Database**

   * Open your browser and go to:

     ```
     http://localhost/phpmyadmin
     ```
   * Create a new database (example: `attendance_db`)
   * Import the provided SQL file (usually found inside the `localconnect` folder).

6. **Test your backend connection**

   * Visit this in your browser:

     ```
     http://localhost/localconnect/
     ```

   You should see your PHP files or an API response if setup correctly.

---

### 🔹 3. Setup Flutter App

1. **Install dependencies**

   ```bash
   flutter pub get
   ```

2. **Update API URL (if needed)**

   * Open your Flutter project files.
   * Find where the base URL is defined (for example, in `config.dart` or `api_service.dart`).
   * Set it to:

     ```
     http://localhost/localconnect/
     ```

3. **Run the app**

   ```bash
   flutter run
   ```

✅ The app should now connect to your local PHP backend via XAMPP!

---

## 🧑‍🤝‍🧑 Team Members

* **Ibrahim Naseef**
* **Ijas Ahammed**

---

## 💡 Learnings

This project helped us strengthen our understanding of:

* Problem-solving & algorithmic thinking
* Full-stack app development
* Database design and RESTful API integration
* UI/UX design principles

---

## 🖼️ Screenshots

*(Add your screenshots here once available)*
You can drag images directly into this README on GitHub — they’ll be uploaded automatically.

---

## 🌟 Show Your Support
