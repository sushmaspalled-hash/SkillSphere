# 🎓 SkillSphere – Career & Skill Development Platform

SkillSphere is a web-based career and skill development platform designed to help students identify skill gaps, explore career opportunities, improve their technical skills and connect with mentors.

The platform combines AI-powered recommendations, personalized career roadmaps, learning resources and mentor support in one place.

## 🌟 Features

### 👨‍🎓 Student Features
- User Registration and Login
- Personalized Student Dashboard
- Skill Management and Tracking
- Skill Gap Analysis
- Career Roadmap Generation
- Course Recommendations
- Resume Builder
- Resume Analyzer
- Job Matching
- AI Interview Preparation
- AI Career Advisor
- AI Project Generator

### 👨‍🏫 Mentor Features
- Mentor Registration and Login
- Mentor Dashboard
- Student Communication
- Mentor Messaging System

### 🔐 Admin Features
- Admin Login
- Admin Dashboard
- Student Analytics

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| SQLite | Database |
| HTML5 | Frontend structure |
| CSS3 | Styling and design |
| JavaScript | Frontend functionality |
| OpenAI API | AI-powered features |
| Git | Version control |
| GitHub | Source code management |
| Render | Cloud deployment |

## 📂 Project Structure

~~~text
SkillSphere/
│
├── app.py
│   └── Main Flask application
│
├── ai_service.py
│   └── AI integration and services
│
├── requirements.txt
│   └── Python dependencies
│
├── Procfile
│   └── Deployment configuration
│
├── .gitignore
│   └── Git ignored files configuration
│
├── static/
│   └── style.css
│       └── Application styling
│
└── templates/
    │
    ├── index.html
    ├── login.html
    ├── signup.html
    ├── dashboard.html
    ├── skills.html
    ├── skill_gap.html
    ├── career_roadmap.html
    ├── recommendations.html
    ├── courses.html
    ├── course_detail.html
    ├── mentors.html
    ├── message_mentor.html
    ├── mentor_dashboard.html
    ├── mentor_login.html
    ├── mentor_signup.html
    ├── mentor_messages.html
    ├── mentor_forgot_password.html
    ├── mentor_reset_password.html
    ├── forgot_password.html
    ├── reset_password.html
    ├── ai_career_advisor.html
    ├── ai_interview.html
    ├── ai_project_generator.html
    ├── ai_resume_builder.html
    ├── ai_skill_gap.html
    ├── resume_analyzer.html
    ├── job_matcher.html
    ├── admin_login.html
    ├── admin_dashboard.html
    └── student_analytics.html
~~~

## ⚙️ Installation and Setup

Follow these steps to run SkillSphere locally.

### 1. Clone the Repository

~~~bash
git clone https://github.com/sushmaspalled-hash/SkillSphere.git
~~~

### 2. Navigate to the Project Directory

~~~bash
cd SkillSphere
~~~

### 3. Install Dependencies

~~~bash
pip install -r requirements.txt
~~~

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

Add the following variables:

~~~env
SECRET_KEY=your_secret_key
ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password
OPENAI_API_KEY=your_openai_api_key
~~~

Replace the example values with your own credentials.

**Important:** Never upload your `.env` file or API keys to GitHub.

### 5. Run the Application

~~~bash
python app.py
~~~

Open your browser and visit:

~~~text
http://127.0.0.1:5000
~~~

## 🌐 Live Demo

**SkillSphere Application:**

https://skillsphere-ixbw.onrender.com

## 💻 GitHub Repository

**Source Code:**

https://github.com/sushmaspalled-hash/SkillSphere

## 🎯 Project Objective

The main objective of SkillSphere is to provide students with a centralized platform for career planning and skill development.

It aims to bridge the gap between students' existing skills and industry requirements through personalized recommendations, AI-powered assistance, learning resources and mentor interaction.

## 🚀 Deployment

The application is deployed using Render and uses GitHub for source code management.

## 👩‍💻 Project Information

**Project Name:** SkillSphere – Career & Skill Development Platform

**Backend:** Python Flask

**Database:** SQLite

**Frontend:** HTML, CSS and JavaScript

**AI Integration:** OpenAI API

**Deployment:** Render

---

*Developed to support smarter learning, skill development and career growth.*
