# 🏛️ Task 1 – Court Data Fetcher & Mini Dashboard

This is my submission for **Task 1** of the internship assignment.  
The project is a simple web app that allows users to input Indian court case details and view corresponding metadata and order PDFs — simulated with demo data due to real-site restrictions.

---

## ✅ Court Chosen
**Delhi High Court**  
🔗 https://delhihighcourt.nic.in/

---

## 💡 Features
- 📥 Form input for:
  - Case Type
  - Case Number
  - Filing Year
- 🔍 Parses and displays:
  - Parties involved
  - Filing Date
  - Next Hearing Date
  - Downloadable PDF of latest order
- 🧠 User-friendly UI using Flask
- 🗃️ Query logging into SQLite database
- 🛡️ Handles missing/invalid input gracefully

---

## 🔐 CAPTCHA Strategy
Delhi High Court website is protected by CAPTCHA and session restrictions.  
Hence, this app simulates the scraping with **static demo data**, but the backend is structured and ready to support live scraping with CAPTCHA handling in future.

---

## 📥 Sample Input (For Testing)
| Field         | Value  |
|---------------|--------|
| Case Type     | WPC    |
| Case Number   | 1234   |
| Filing Year   | 2023   |

---

##  Demo Video
🎥 Watch the working demo here:  
👉 [Click to Watch Video](https://www.loom.com/share/f96f52eaa812440eaf1653ade097507e?sid=35aada81-d50b-4751-a504-4f79499b0c9d)

