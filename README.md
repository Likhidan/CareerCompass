🧭 CareerCompass AI
An intelligent career co-pilot that transforms static resumes into dynamic career roadmaps using Generative AI.

📖 Project Overview
CareerCompass AI bridges the gap between academic learning and professional success. Instead of just storing a resume, this application actively analyzes a user's experience, extracts their core competencies, and maps them to real-world industry roles. It serves as a personalized dashboard for career growth, skill tracking, and job hunting.

✨ Key Features
1. AI Resume Analyzer (/analyzer)
Intelligent Parsing: Users paste their raw resume text into the analyzer.
Gemini 2.5 Flash Integration: The app sends the text to Google's Gemini AI with a strict JSON schema to ensure structured, predictable outputs.
Scoring & Feedback: Generates an overall "Resume Score" (1-100) and provides 3-5 highly contextual, actionable tips to improve the resume's impact.
Skill Extraction: Automatically detects technical and soft skills, categorizes them (e.g., Frontend, Backend, Data), and estimates a proficiency score based on the context of the resume.

2. Interactive Professional Dashboard (/)
Visual Analytics: Uses recharts to render a dynamic Radar Chart showing skill distribution across different categories, and a Bar Chart highlighting the user's top 5 strongest skills.
Quick Stats: Displays the user's overall resume score, top recommended role, and total skills detected at a glance.

3. Personalized Career Pathing (/paths)
Role Matching: Based on the extracted skills, the AI suggests 3 specific industry roles (e.g., "Frontend Developer", "Data Analyst").
Gap Analysis: For each recommended role, the app calculates a "Match Score" and lists specific Missing Skills the user needs to acquire to become a perfect fit for that role.

4. Curated Job Board (/jobs)
Dynamic Listings: Automatically generates and curates job listings tailored specifically to the AI-recommended career tracks.
Smart Filtering: Users can search for jobs by title, company, or location.
Match Indicators: Each job card displays how well the user's current resume matches the position.

5. GitHub Integration Simulation (/github)
Profile Enhancement: A simulated integration where users can "connect" their GitHub account.
Activity Tracking: Mocks the retrieval of repositories, stars, total commits, pull requests, and top programming languages to visually demonstrate how external data can verify and boost a user's skill profile.
