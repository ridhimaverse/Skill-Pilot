# Skill-Pilot
SkillPilot is an AI-powered career guidance platform that bridges the gap between skills and employment. It helps users identify skill gaps, discover relevant job opportunities, get personalized upskilling recommendations, and follow structured learning roadmaps to become industry-ready.

🌐 Live Demo: skill-pilott.netlify.app

📖 About the Project
SkillPilot is a full-stack college project, hosted on Netlify with a Supabase backend. It reads the text of your resume, finds your skills, compares them with a target career and ranks what to learn next. Skills are detected by keyword matching, and ranking uses a transparent scoring formula. 

ℹ️ All job listings are fictional demonstration data, not real vacancies or live market statistics.

❓ Problem Statement
Students often don't know which skills a role needs, how close they are to it or what to learn first. SkillPilot turns a resume into a clear, ordered plan.

✨ Key Features Feature Description 📄 Resume scan Paste text or upload a .txt file (up to 1 MB) 🧩 Skill gap analysis Matched, partially matched and missing skills, with a radar chart 🎯 Career fit AI Engineer, Data Analyst, Web Developer, Machine Learning Engineer 📊 Ranked recommendations Priority score out of 100, with reasons 🔁 What-if simulator See how learning a skill changes your match 🗺️ Learning roadmap Ordered steps with time estimates and proof-of-work submission 💼 Job matches 28 sample listings with match percentages 🎤 Interview prep A practice question and hint for each career skill 🩺 Resume health Basic checks for contact details, projects, education and length 👤 Accounts and history Sign up, log in, reset password, save analyses, download reports ☁️ Saved data Profiles, skills and progress persist across logins 🌙 Interface Dark mode and responsive layout ⚙️ How It Works Resume text Keyword skill extraction Compare with target career Rank missing skills Learning roadmap Sample job matches.

🛠️ Technologies Used Area Technology Frontend HTML5, CSS3, vanilla JavaScript, inline SVG Backend Supabase (supabase-js) Database PostgreSQL with Row Level Security Authentication Supabase Auth (email and password) Hosting Netlify 📁 Project Structure text SkillPilot/ ├── index.html # Page layout ├── style.css # Styles ├── config.js # Supabase URL and publishable key ├── local_engine.js # Skill matching, scoring and demo mode ├── supabase_api.js # Database and authentication requests ├── script.js # User interface logic ├── schema.sql # Tables, security policies and sample jobs └── README.md 🗄️ Database Table Stores profiles Name and career goal resumes, user_skills Resume text and detected skills analyses Saved skill gaps, recommendations and roadmaps roadmap_progress Submitted file name, size and note interview_practice Practised questions jobs Sample job listings. 

📦 Installation and Setup
You need a modern browser and a Supabase account.
Download or clone this repository. Create a Supabase project and run schema.sql in the SQL Editor. Under Authentication, turn off Confirm email (demo setting) and set the minimum password length to 8. Add your site address under URL Configuration. Put your values in config.js: js window.SKILLPILOT_CONFIG = { SUPABASE_URL: "https://YOUR-PROJECT.supabase.co", SUPABASE_KEY: "YOUR_PUBLISHABLE_KEY" };

Built by the SkillPilot college project team.
📄 License
No license has been added yet.
