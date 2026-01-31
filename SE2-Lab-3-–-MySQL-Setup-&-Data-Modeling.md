# SE2 Lab 3 – MySQL Setup & Data Modeling (Windows OS)

## 🪟 Windows OS – MySQL Setup Instructions (Lab 3)

This section is **specifically for students using Windows OS**.

---

## 🧩 Part 1 – Install MySQL on Windows

### Step 1: Download MySQL Installer

1. Go to:  
👉 https://dev.mysql.com/downloads/installer/
2. Download **MySQL Installer for Windows**
   - Choose: **mysql-installer-community**

---

### Step 2: Run the Installer

1. Open the installer
2. Choose **Setup Type**:
   - ✅ **Developer Default (Recommended)**
3. Click **Next** and install all required components:
   - MySQL Server
   - MySQL Workbench
   - MySQL Shell

---

### Step 3: MySQL Server Configuration

During setup:

1. **Config Type**  
   - Select **Development Computer**
2. **Connectivity**
   - Port: `3306`
   - Leave default settings
3. **Authentication Method**
   - Select **Use Strong Password Encryption**
4. **Root Password**
   - Set a password and **REMEMBER IT**
5. Click **Next → Execute → Finish**

---

## ✅ Part 2 – Verify MySQL Installation (Windows)

### Option A: Using MySQL Workbench (Recommended)

1. Open **MySQL Workbench**
2. Click:
   - **Local instance MySQL80**
3. Enter your **root password**
4. You should see the **SQL Editor**

📸 **Screenshot required after successful login**

---

### Option B: Using Command Prompt / PowerShell

1. Open **Command Prompt** or **PowerShell**
2. Run:

```bash
mysql --version
```

If not recognized, try:

```bash
"C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" --version
```

---

## 🔐 Part 3 – Login to MySQL (Windows)

```bash
mysql -u root -p
```

Enter your root password when prompted.

---

## 🗄️ Part 4 – Create Database (Windows)

```sql
CREATE DATABASE mental_health_db;
USE mental_health_db;
```

📸 Screenshot showing:
```
Database changed
```

---

## 🧱 Part 5 – Create Tables (Windows)

### users table

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  full_name VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### mood_entries table

```sql
CREATE TABLE mood_entries (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  mood_text TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

---

### ai_responses table

```sql
CREATE TABLE ai_responses (
  id INT AUTO_INCREMENT PRIMARY KEY,
  mood_entry_id INT,
  ai_message TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (mood_entry_id) REFERENCES mood_entries(id)
);
```

---

## 🔍 Part 6 – Verify Tables (Windows)

```sql
SHOW TABLES;
```

Expected output:
```
users
mood_entries
ai_responses
```

📸 Screenshot required.

---

## ✏️ Part 7 – Test CRUD Operations (Windows)

### Insert User

```sql
INSERT INTO users (full_name)
VALUES ('Maria Santos');
```

---

### Insert Mood Entry

```sql
INSERT INTO mood_entries (user_id, mood_text)
VALUES (1, 'Feeling anxious about deadlines');
```

---

### Select Data

```sql
SELECT u.full_name, m.mood_text, m.created_at
FROM users u
JOIN mood_entries m ON u.id = m.user_id;
```

📸 Screenshot required.

---

## ⚠️ Common Windows Issues & Fixes

### ❌ mysql is not recognized

✅ Fix:
- Add MySQL **bin** folder to Environment Variables  
- Or use full path:

```bash
"C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe"
```

---

### ❌ Access denied for user 'root'

✅ Fix:
- Double-check password
- Restart MySQL service:
  - Open **Services**
  - Restart **MySQL80**

---

## 📌 Important Notes (Very Important)

🚫 **Do NOT push the following to GitHub:**
- Database passwords
- `.env` files
- MySQL configuration files

✅ Use `.gitignore` in **Lab 4**.

---

## 🔜 What This Prepares You For

After today, students are ready for:

### 👉 Lab 4 – CRUD API + MySQL + AI Integration

They will:
- Connect **Node.js** to MySQL
- Store **AI responses**
- Use **Vue frontend**

---

## 📤 Final Submission Reminder

Send all required screenshots to:

📧 **seperror@gmail.com**

Email Subject:
```
SE2 Lab 3 – MySQL Setup – Full Name
```
