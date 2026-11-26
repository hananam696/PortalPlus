

<div align="center">

  # PortalPlus
  
*UDST Capstone Project · April 2026 · Supervised by Dr. Mostafa Hamadi*
   
  
![PortalPlus Logo](/public/logo.png)


[![Next.js](https://img.shields.io/badge/Next.js-14.0-black)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18.2-blue)](https://reactjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC)](https://tailwindcss.com/)
[![Firebase](https://img.shields.io/badge/Firebase-9.0-FFCA28)](https://firebase.google.com/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248)](https://www.mongodb.com/)
[![Azure](https://img.shields.io/badge/Azure-Blob%20Storage-0078D4)](https://azure.microsoft.com/)
[![Groq](https://img.shields.io/badge/Groq-Llama%203.3-F55036)](https://groq.com/)

*A smart eco-aesthetic hub connecting sustainability initiatives, campus resources, and student achievements at UDST*

   *An independent student project. Not affiliated with or endorsed by the university.*
   
</div>

---

## Demo


https://github.com/user-attachments/assets/f587ac51-fbb4-495a-abdd-5e1d09f83b5c

---

## About PortalPlus

PortalPlus is a comprehensive student platform designed specifically for UDST (University of Doha for Science and Technology) students. It combines sustainability tracking, resource sharing, campus navigation, and certificate management into one seamless experience.

### Mission
To create an all-in-one platform that empowers UDST students to manage their academic life, access campus resources, stay organized, and connect with campus opportunities—built by students, for students.

---

## Features

### **Sustainability Hub**

### **EcoQuest: Sustainability Learning**
- 5-level course (Planet First → Impact Maker) with 50 topics and quizzes
- Levels unlock as you pass each quiz
- Eco points, 5 tiers and achievement badges based on your results

### **Eco Clash Leaderboard**
- Opt in with a display name and compete on eco points
- Live top-50 ranking, refreshed every 30 seconds

### **Sage: AI Sustainability Assistant**
- Chatbot powered by Groq (Llama 3.3 70B)
- Personalised answers using your quiz progress, points and tier
- Quick actions: eco tips, footprint check, quiz me, my progress

### **Rental Hub**
- Borrow and share textbooks with fellow students
- Browse available calculators for exams
- Post items you're willing to share
- Manage your active listings
- Reduce waste through resource sharing

### **Campus Map**
- Interactive map of UDST campus
- Locate important buildings and facilities
- Find classrooms, labs, and offices
- Navigate campus efficiently

### **Certificate Repository**
- Upload and store your academic certificates
- Manage extracurricular achievements
- Secure cloud storage for important documents
- Easy access to your credentials

### **Smart Search**
- Live search across rental items and certificates, grouped by type

### **User Profile**
- Personal dashboard with eco points
- Academic information tracking
- Certificate management
- Account settings and preferences

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Next.js 14** | React framework with App Router and API routes |
| **React 18** | UI library |
| **Tailwind CSS** | Styling and responsive design |
| **Framer Motion** | Animations and transitions |
| **MongoDB Atlas** | Users, rental listings, leaderboard |
| **SQLite** | Certificate records |
| **Azure Blob Storage** | Certificate files and rental images |
| **JWT + bcrypt** | Authentication |
| **Groq API (Llama 3.3 70B)** | Sage AI assistant |
| **react-zoom-pan-pinch** | Interactive campus map |
| **Lucide Icons** | Icon set |

---

## Installation & Setup

### Prerequisites
- Node.js 18+
- A MongoDB Atlas database, an Azure Storage account, and a Groq API key

### Step 1: Clone the repository
```
git clone https://github.com/hananam696/PortalPlus.git
cd PortalPlus
```

### Step 2: Install dependencies
```
npm install
```

### Step 3: Add environment variables
Copy `.env.template` to `.env.local` and fill in your own values
(MongoDB URI, JWT secret, Azure connection string and container names, Groq API key).
Never commit `.env.local`.

### Step 4: Run the app
```
npm run dev
```
Then open http://localhost:3000

---

## Team

Supervised by **Dr. Mostafa Hamadi**, University of Doha for Science and Technology.

Aisha Uddin · Asma Ruma · Hanan Ahmed Moosa · [Maryam Mahaboob](https://github.com/maryam843) · Rabiya Ishaq · Rawana Poovathingal

---

## Slides

<a href="https://canva.link/l7s5tabz5knbzf8"><img src="https://github.com/user-attachments/assets/b81c1a7a-aa96-404f-8f13-94f9ef3ff2c8" width="100%" alt="PortalPlus slides"></a>

[View slides](https://canva.link/l7s5tabz5knbzf8)


*This platform was informed by our scoping review of sustainability education in IT (16 studies, PRISMA-ScR) and a 61-response student survey.*
