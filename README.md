# 💼 Smart Job Portal Application

A modern, full-stack Job Portal web application designed to seamlessly connect job seekers with potential employers. Built using the robust **MERN Stack** (MongoDB, Express.js, React, Node.js), this platform offers real-time application tracking, comprehensive job management, and distinct user role flows.

---

## 🚀 Key Features

### 👤 For Job Seekers
* **Interactive Dashboard:** Track the live status of all submitted applications (Pending, Interview, Rejected, Selected).
* **Smart Job Search:** Filter jobs instantly by title, location, industry, or employment type (Full-time, Part-time, Remote, Internship).
* **Profile Builder:** Upload dynamic resumes, showcase skills, and maintain a professional developer portfolio.

### 🏢 For Employers / Recruiters
* **Job Management Console:** Seamlessly create, update, edit, and archive job postings.
* **Applicant Tracking System (ATS):** Review applicant profiles, download attached resumes, and change application statuses in a single click.
* **Company Profile:** Build a branded presence to attract top industry talent.

---

## 🛠️ Tech Stack

* **Frontend:** React.js, Tailwind CSS, Vite, Redux Toolkit (State Management)
* **Backend:** Node.js, Express.js
* **Database:** MongoDB Atlas (Mongoose ODM)
* **Authentication:** JSON Web Tokens (JWT) with HTTP-Only Cookies & Bcrypt.js password hashing
* **File Uploads:** Cloudinary (for resumes and profile pictures)

---

## 📂 Architecture & Directory Structure

```text
smart-job-portal/
├── backend/
│   ├── config/          # Database configuration (MongoDB Atlas connection)
│   ├── controllers/     # Request handlers & business logic (Jobs, Users, Apps)
│   ├── middleware/      # Auth protection, error handling, role verification
│   ├── models/          # Mongoose schemas (User, Job, Application)
│   ├── routes/          # Express API endpoints
│   └── server.js        # Main entry point
├── frontend/
│   ├── src/
│   │   ├── assets/      # Global images and custom icons
│   │   ├── components/  # Reusable UI layout elements (Navbar, Sidebar, Cards)
│   │   ├── context/     # Global state management / Redux slices
│   │   ├── pages/       # Page components (Home, Dashboard, JobDetails, Login)
│   │   └── utils/       # Global constants, API clients (Axios instance)
└── README.md
