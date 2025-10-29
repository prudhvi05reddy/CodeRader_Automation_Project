# 💻 CodeRader – Smart Coding Performance Tracker

## 📘 Overview
**CodeRader** is a smart, automated coding performance tracking system designed to monitor students’ progress across platforms such as **LeetCode**, **GeeksforGeeks**, and **CodeChef**.  
Built using **Microsoft Power Automate**, **Excel**, **SharePoint**, and **Outlook**, it automatically sends personalized performance updates, assigns badges, and motivates students to enhance their coding skills.  

The primary objective of **CodeRader** is to create a **data-driven evaluation system** that promotes continuous learning and performance improvement among students.

---

## ⚙️ Technologies Used
- **Microsoft Power Automate** – Automates email notifications and badge assignments.  
- **Microsoft Excel** – Maintains and processes student performance data.  
- **SharePoint** – Serves as a centralized data storage and access hub.  
- **Microsoft Outlook** – Sends automated, personalized emails.  

---

## 🧩 Project Components

### 1️⃣ Dataset  
📁 **File:** `CodeRader_Dataset.png`  
Contains details of student coding activity, including:
- Problems solved on LeetCode, GFG, and CodeChef  
- Number of badges earned  
- Certifications and coding scores  
- Total problem counts and performance progress  

---

### 2️⃣ SharePoint  
📁 **File:** `CodeRader_SharePoint_Files.png`  
The SharePoint document library includes:
- `cleaned_data.xlsm` – Preprocessed coding performance data  
- `DR_Coding_Data.csv` – Master dataset containing all students’ details  
- Dashboards and reports for visualization  

---

### 3️⃣ Power Automate Flows

#### 🔹 Code Tracker Flow  
📁 **File:** `CodeRader_Tracker_Flow.png`  
This flow automatically reads the coding data from Excel and sends performance-based email updates to each student.  
**Email includes:**
- Personalized greetings (Student ID and Name)  
- Scores and progress on each coding platform  
- Motivational messages and suggestions  

#### 🔹 Badges Analysis Flow  
📁 **File:** `CodeRader_Badges_Analysis_Flow.png`  
Automatically assigns badges based on the total number of problems solved and performance growth.  
**Badges include:** Bronze, Silver, Gold, and Platinum levels.  

---

## 🖼️ Dashboard Preview  
📊 **File:** `CodeRader_Dashboard.png`  
A Power BI–style dashboard built in Excel to visualize:
- Platform-wise progress comparison  
- Student ranking and performance growth  
- Weekly and monthly insights  

---

## 🌟 Key Advantages (Pros)

✅ **Automation-Driven:** No manual effort is required — all performance updates and emails are automated.  
✅ **Centralized System:** Data is securely managed using SharePoint integration.  
✅ **Motivational Feedback:** Students receive timely insights and personalized motivation to improve.  
✅ **Scalable:** Easily adaptable for larger institutions and multiple coding platforms.  
✅ **Data Transparency:** Faculty and mentors can track progress in real time.  

---

## 🏷️ License
This project is licensed under the **MIT License** — free to use, modify, and distribute with proper attribution.

---

## 📬 Contact
**Author:** Prudhvi (CodeRader Team)  
**Technologies:** Power Automate | SharePoint | Excel | Outlook  
**Email:** billakurthiprudhvireddy@gmail.com 

**LinkedIn:** https://www.linkedin.com/in/prudhvi-reddy-billakurthi/



