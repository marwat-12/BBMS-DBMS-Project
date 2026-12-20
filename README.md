<div align="center">

# 🩸 LifeLine BBMS

**Blood Bank Management System — an Oracle database with a Java Swing desktop application for donors, patients, screening, testing, requests and inventory.**

![Java](https://img.shields.io/badge/Java_Swing-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle_SQL-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![PL/SQL](https://img.shields.io/badge/PL%2FSQL-C74634?style=for-the-badge&logo=oracle&logoColor=white)
![JDBC](https://img.shields.io/badge/JDBC-007396?style=for-the-badge&logo=java&logoColor=white)

[![LifeLine BBMS screenshots](assets/preview.gif)](assets/preview.mp4)

**[▶ Watch preview video](assets/preview.mp4)**

</div>

---

## 📖 About

**LifeLine BBMS** is a Database Management Systems (DBMS) course project. It manages the complete blood donation workflow in a desktop application: a donor is registered, screened through an essential test, the donated blood is tested, recorded, and added to inventory. Patients raise blood requests, and admins approve, reject or fulfil them by allocating stock.

- **Student:** Mudassir Ghazi (41015)
- **Program:** BS Software Engineering
- **Course:** Database Management Systems (DBMS)
- **Instructor:** Ms Sana Yousaf

The screenshots above are real screens of the running application, taken from the project report.

## ✨ Features

- 🔐 Login and registration with role-based access (Admin, Donor, Patient)
- 🧑‍🤝‍🧑 Donor, patient and admin management with add, update, delete and search
- 🩸 Blood requests: patients raise requests, admins approve, reject or fulfil (allocate stock)
- 🩺 Essential Test screening: hemoglobin, pulse, weight, blood pressure and eligibility
- 🧪 Blood Testing records: HIV, Hepatitis B, Hepatitis C and Syphilis results
- 📋 Blood Record log for every completed donation
- 📦 Blood Inventory tracking by blood group, expiry date and availability status
- 🖨️ Printable summary slips for donor and patient records
- ⚠️ Error handling with clear messages in the application

## 📸 Screenshots

| Login Screen | Main Dashboard (Admin View) |
|---|---|
| ![Login screen](assets/screenshots/01-login-screen.png) | ![Main dashboard](assets/screenshots/02-main-dashboard.png) |

| Blood Requests | Essential Test Screening |
|---|---|
| ![Blood requests](assets/screenshots/03-blood-requests.png) | ![Essential test](assets/screenshots/04-essential-test.png) |

| Blood Inventory | Entity Relationship Diagram |
|---|---|
| ![Blood inventory](assets/screenshots/05-blood-inventory.png) | ![ERD diagram](assets/screenshots/06-erd-diagram.png) |

## 🗄️ Database Design

The Oracle schema has **9 tables**, normalized up to BCNF (the normalization steps UNF → 1NF → 2NF → 3NF → BCNF are documented in the project report):

`USERS` · `ADMINS` · `DONORS` · `PATIENTS` · `BLOOD_REQUESTS` · `ESSENTIAL_TESTS` · `BLOOD_TESTING` · `BLOOD_RECORDS` · `BLOOD_INVENTORY`

Database objects included in the SQL files:

- Primary key, foreign key, unique and check constraints, with sample data
- Simple, join and subquery SELECT queries
- View `VW_DONATION_PIPELINE`
- Indexes on donor blood group and patient CNIC
- Sequence `seq_request_id`
- PL/SQL procedure `approve_request`, function `get_eligibility`, trigger `trg_check_inventory`, and a cursor

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Database | Oracle Database (SQL and PL/SQL) |
| Frontend | Java Swing desktop application |
| Connectivity | JDBC with the Oracle `ojdbc` driver |
| Data access | DAO classes, one per entity |
| Tools | IntelliJ IDEA, Oracle SQL Developer |

## 📂 Project Structure

```text
BBMS-DBMS-Project/
├── BBMS/                          Java frontend project (IntelliJ)
│   ├── src/
│   │   ├── BBMSApp.java           Main dashboard window with tabs
│   │   ├── AuthFrame.java         Login and registration screens
│   │   ├── DBConnection.java      Oracle JDBC connection
│   │   ├── UserDAO.java           Data access objects:
│   │   ├── DonorDAO.java          Donor, Patient, Admin,
│   │   ├── PatientDAO.java        BloodRequest, EssentialTest,
│   │   ├── AdminDAO.java          BloodTesting, BloodRecord,
│   │   ├── BloodRequestDAO.java   BloodInventory
│   │   ├── EssentialTestDAO.java
│   │   ├── BloodTestingDAO.java
│   │   ├── BloodRecordDAO.java
│   │   └── BloodInventoryDAO.java
│   ├── login_bg.jpg               Login screen background
│   └── register_bg.jpg            Registration screen background
├── BBMS.sql                       Tables, constraints and sample data
├── ALL_QUERIES_COMBINED.sql       Queries, view, indexes, sequence, PL/SQL
├── Project report.pdf             Full project report (25 pages)
└── assets/                        Preview GIF, video and screenshots
```

## 🚀 How to Run

1. Open **Oracle SQL Developer** and connect to your Oracle database.
2. Run `BBMS.sql` to create the 9 tables and insert the sample data.
3. Run `ALL_QUERIES_COMBINED.sql` to create the queries, view, indexes, sequence and PL/SQL objects.
4. Open the `BBMS` folder in **IntelliJ IDEA**.
5. Add the Oracle JDBC driver (`ojdbc` jar) to the project libraries.
6. Open `src/DBConnection.java` and enter your own database URL, username and password.
7. Run the main class of the application and log in.

> Note: database credentials are not shared in this repository. Enter your own details in `DBConnection.java` before running.

## 📄 Documents Included

- `Project report.pdf` — full 25-page report: introduction, ERD, normalization to BCNF, SQL, PL/SQL and application screenshots
- `BBMS.sql` — complete schema and sample data in run order
- `ALL_QUERIES_COMBINED.sql` — all queries and PL/SQL objects combined
- `assets/preview.gif` and `assets/preview.mp4` — screenshot slideshow and video

## 👨‍💻 Author

**Mudassir Ghazi** (41015) — BS Software Engineering student, Islamabad, Pakistan

GitHub: [github.com/marwat-12](https://github.com/marwat-12)

---

⭐ If you find this project useful, consider giving the repository a star!
