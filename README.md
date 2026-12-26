# Lerni – AI-Powered Emotion-Aware Learning Platform

<p align="center">

  **Learn Smarter. Stay Focused. Grow Better.**

  An intelligent learning platform designed to make education more adaptive, engaging, and personalized through AI-powered assistance and optional emotion-aware learning.

</p>

---

## Overview

**Lerni** is an AI-powered, emotion-aware study platform designed to create a more personalized and engaging learning experience for students.

Traditional learning platforms generally provide the same learning experience to every student, regardless of their understanding, engagement, or learning difficulties.

Lerni aims to make learning more adaptive by combining interactive study materials, AI-powered assistance, optional camera-based expression estimation, quizzes, and personalized progress tracking.

The platform provides students with a structured learning environment where they can explore subjects, study lessons, evaluate their understanding, and monitor their academic progress.

Its emotion-aware learning concept can help guide students toward different learning activities depending on their estimated engagement state.

**The main goal of Lerni is to make learning more personalized, understandable, and student-friendly.**

## Problem Statement

Students often face several challenges during self-paced learning:

- Difficulty understanding complex academic topics.
- Lack of personalized explanations.
- Reduced engagement during long study sessions.
- Difficulty identifying their learning progress.
- Limited feedback about their quiz performance.
- Lack of structured breaks during extended study sessions.

Most traditional learning platforms focus primarily on delivering educational content rather than adapting the experience to the learner.

Lerni addresses these challenges through a combination of structured lessons, AI-powered learning assistance, optional emotion estimation, interactive quizzes, and progress analytics.

## Key Features

### 1. User Authentication

Lerni provides an account-based learning environment.

- User registration and login.
- Secure password hashing using bcryptjs.
- JWT-based authentication.
- Protected routes for authenticated users.
- Individual user profiles.
- User-specific learning progress and activity records.

### 2. Study Catalogue

The Study Catalogue provides a centralized place for students to explore available learning subjects.

- Eight subject categories.
- Subject-wise organization.
- Subject overview pages.
- Available lesson information.
- Dedicated lesson navigation.
- Direct lesson URLs.

**Current implementation:** Lessons are available only for subjects with matching content in the lesson content dataset. Subjects without available lesson content are shown as unavailable rather than displaying placeholder lessons.

### 3. Interactive Study Experience

Lerni provides a structured reading experience to help students understand educational topics.

The dedicated Study reader includes:

- Lesson objectives.
- Organized lesson sections.
- Structured explanations.
- Previous and next lesson navigation.
- Lesson completion action.
- Refresh-safe lesson URLs.

Lesson content loads independently of navigation state, allowing users to open direct lesson links and refresh the browser without losing the selected lesson.

### 4. Emotion-Aware Learning

One of Lerni's distinctive concepts is emotion-aware learning.

The platform includes optional camera-based expression estimation in its legacy lesson experience.

The system is designed to estimate learning-related expression categories, including:

| Estimated state | Adaptive learning response |
|---|---|
| Focused | Continue the normal lesson |
| Happy | Provide positive reinforcement |
| Confused | Offer simplified explanations |
| Bored | Encourage interactive quizzes |
| Sleepy | Suggest taking a short break |

The legacy lesson interface can display:

- Estimated emotional state.
- Confidence percentage.
- Emotion distribution.
- XP tracking.
- Adaptive learning suggestions.

Camera access is optional. Students can browse the Study Catalogue and complete available Study lessons without enabling their camera.

*Important: Camera-based expression estimation is an experimental learning-support feature. It does not establish a student's actual emotional state or diagnose their mental condition.*

### 5. AI-Powered Study Assistance

Lerni is designed to provide AI-powered educational support through its AI Tutor integration.

The Gemini API is used for server-side AI Tutor functionality when configured.

The AI Tutor aims to help students:

- Understand difficult academic concepts.
- Ask questions about study topics.
- Receive explanations in simpler language.
- Get additional learning guidance.
- Interact with an AI-powered study assistant.

The API key remains on the backend rather than being exposed in frontend code.

### 6. Quiz and Assessment System

The legacy learning experience includes interactive quizzes to help students evaluate their understanding.

Features include:

- Multiple-choice questions.
- Five questions per quiz in the existing legacy flow.
- Answer selection.
- Quiz progress indicator.
- Automatic score calculation.
- Percentage-based performance.
- Performance feedback.
- XP rewards based on quiz results.
- Quiz retry option.

Quiz results contribute to the user's learning progress and analytics.

### 7. Simplified Learning Content

When students find a topic difficult, the legacy experience provides an option to view simplified content.

The simplified learning experience includes:

- Easy-to-understand explanations.
- Real-life analogies.
- Visual examples and diagrams.
- Step-by-step concept breakdowns.
- Key-point summaries.
- Options to take a quiz or continue learning.

The purpose is to make complex academic concepts easier to understand.

### 8. Smart Break System

Lerni includes a break experience designed to encourage healthy study sessions.

Features include:

- Two-minute countdown timer.
- Circular progress indicator.
- Break recommendations.
- Hydration reminders.
- Stretching suggestions.
- Eye-rest reminders.
- Short walking suggestions.
- Option to extend the break.
- Option to skip the break.

The system automatically completes the break when the timer reaches zero and returns the student to the lesson experience.

### 9. Learning Analytics Dashboard

The Analytics Dashboard helps students review their learning activities and performance.

It is designed to display:

- Total study time.
- Focus-related metrics.
- XP earned.
- Topics completed.
- Emotion distribution in the legacy experience.
- Quiz performance.
- Achievement badges.
- Personalized learning recommendations.

Students can use the dashboard to review their progress and decide what to study next.

### 10. Personalized Progress Tracking

Lerni maintains learning information separately for each user.

The backend stores:

- User account profiles.
- Lesson completion records.
- Quiz results.
- Dashboard progress information.

This allows students to maintain their learning history across sessions.

---

## How Lerni Works

The following workflow explains the overall learning experience.

### Step 1: Create an Account or Log In

Students register or log in to access their personal learning dashboard.

Authentication is handled through the backend using JWT-based sessions.

### Step 2: Explore the Study Catalogue

After authentication, students can access the Study section.

The catalogue displays eight available subject categories and the lessons that currently have matching content.

### Step 3: Select a Subject

Students open a subject overview page to explore its available lessons.

### Step 4: Start Learning

Students open a dedicated lesson and study the content through structured sections.

They can review lesson objectives, navigate between sections, and explicitly mark a lesson as complete.

### Step 5: Get Learning Support

Depending on the learning experience being used, students can access additional learning support.

- AI Tutor for AI-powered educational assistance.
- Simplified explanations in the legacy learning experience.
- Optional camera-based expression estimation.
- Interactive quizzes.
- Short study breaks.

### Step 6: Evaluate Understanding

Students can complete quizzes in the legacy experience to assess their understanding.

The system calculates the score and provides performance feedback.

### Step 7: Review Learning Progress

Students can access their analytics and review recorded learning activities, quiz results, and progress.

---

## System Architecture

Lerni follows a client-server architecture with separate frontend and backend responsibilities.

```text
                 STUDENT
                    |
                    v
             React Frontend
                    |
          +---------+---------+
          |                   |
          v                   v
    Study Interface      Optional Camera
          |                   |
          |                   v
          |             Expression
          |             Estimation
          |                   |
          +---------+---------+
                    |
                    v
              Express Backend
                    |
          +---------+---------+
          |         |         |
          v         v         v
       JWT       Gemini    Database
       Auth       API      Layer
          |         |         |
          +---------+---------+
                    |
                    v
          Learning Information
          Quiz Results & Progress
                    |
                    v
             Student Dashboard
```

*This diagram represents the platform's logical architecture. The optional camera-based functionality and AI Tutor are separate capabilities; neither is required to browse or complete Study lessons.*

## AI and Emotion-Aware Learning Workflow

### AI Tutor Workflow

The AI Tutor uses a backend-mediated integration with the Gemini API.

```text
Student Question
       |
       v
React Frontend
       |
       v
Express Backend
       |
       v
Gemini API
       |
       v
AI-Generated Response
       |
       v
Backend Response
       |
       v
Student Interface
```

The backend handles communication with Gemini so that the API key is not exposed in the browser.

AI Tutor conversation history is currently maintained in backend memory and is cleared when the backend restarts.

### Emotion-Aware Learning Workflow

```text
Optional Camera Activation
          |
          v
   Expression Estimation
          |
          v
 Estimated Learning State
          |
          v
 Adaptive Learning Suggestion
          |
     +----+----+----+
     |    |    |    |
     v    v    v    v
 Simplify Quiz Break Continue
```

The emotion-aware workflow is intended to provide learning suggestions based on estimated expressions. It is optional and does not control access to the core Study experience.

---

## Complete Learning Journey

The platform contains a newer Study experience and a separate legacy adaptive learning experience.

### Current Study Experience

```text
Login / Sign Up
       |
       v
Study Catalogue
       |
       v
Select Subject
       |
       v
Subject Overview
       |
       v
Open Available Lesson
       |
       v
Study Lesson Content
       |
       v
Navigate Sections
       |
       v
Complete Lesson
       |
       v
Progress Saved
```

### Legacy Adaptive Learning Experience

```text
Login
  |
  v
Start Study
  |
  v
Subject Selection
  |
  v
Topic Selection
  |
  v
Legacy Lesson
  |
  +---- Confused? ----> Simplified Content
  |
  +---- Bored? -------> Quiz
  |                       |
  |                       v
  |                    Analytics
  |
  +---- Sleepy? ------> Break Screen
  |                       |
  |                       v
  |                   Return to Lesson
  |
  +---- Complete Lesson
              |
              v
             Quiz
              |
              v
           Analytics
              |
        +-----+------+
        |            |
        v            v
     New Session   Next Topic
```

**Note:** The legacy routes remain available, but the current Study Catalogue lesson links do not route through the legacy lesson, quiz, simplified-content, or break pages.

---

## Application Routes

### Current Study Routes

| Route | Description |
|---|---|
| `/` | Login page |
| `/signup` | User registration |
| `/start-study` | Learning dashboard |
| `/study` | Study catalogue |
| `/study/:subjectSlug` | Subject overview |
| `/study/:subjectSlug/lessons/:lessonSlug` | Dedicated lesson reader |

### Legacy Routes

| Route | Description |
|---|---|
| `/subject-selection` | Legacy subject selection |
| `/topic-selection` | Legacy topic selection |
| `/lesson` | Legacy interactive lesson |
| `/quiz` | Legacy quiz experience |
| `/simplified` | Simplified lesson content |
| `/break` | Study break screen |
| `/analytics` | Learning analytics |

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 18 |
| Routing | React Router 6 |
| Styling | Custom CSS |
| Backend | Node.js, Express.js |
| Authentication | JWT |
| Password Security | bcryptjs |
| AI Integration | Google Gemini API |
| Emotion-Aware Feature | Optional camera-based expression estimation |
| Local Database | SQLite |
| Production Database | PostgreSQL |
| API Communication | HTTP / REST APIs |
| Development Tools | npm, Git, GitHub |

## Database and Data Management

Lerni uses a database-backed approach to manage user-specific learning information.

### Local Development

SQLite is used during local development.

Local database files are stored in the ignored `backend/data/` directory.

### Production Environment

PostgreSQL is required for production deployment.

The backend uses the `DATABASE_URL` environment variable to connect to the production database.

### User-Specific Records

The platform maintains user-specific information, including:

- Account profiles.
- Lesson completions.
- Quiz results.
- Dashboard progress.

This ensures that one user's learning progress is not mixed with another user's records.

---

## Project Structure

The following is a conceptual overview of the frontend and backend organization. Refer to the actual repository for the complete file structure.

```text
Lerni/
│
├── public/
│
├── src/
│   ├── components/
│   ├── pages/
│   ├── data/
│   │   └── lessonContent.js
│   ├── assets/
│   ├── App.js
│   └── index.js
│
├── backend/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── data/
│   ├── .env.example
│   └── server.js
│
├── package.json
└── README.md
```

*Folder names are illustrative; adjust them to match your actual repository structure.*

---

## Installation and Setup

Follow these instructions to run Lerni locally.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Git
- A Gemini API key (optional, for AI Tutor functionality)

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

```bash
cd Lerni
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Start the Frontend

```bash
npm start
```

Open the application:

```text
http://localhost:3000
```

### 4. Configure the Backend

Open another terminal:

```bash
cd backend
```

Install backend dependencies:

```bash
npm install
```

Copy the environment example file:

```bash
copy .env.example .env
```

On macOS or Linux, use:

```bash
cp .env.example .env
```

Configure the required environment variables in `backend/.env`.

Example:

```env
JWT_SECRET=your_long_random_secret_at_least_32_characters
GEMINI_API_KEY=your_gemini_api_key
DATABASE_URL=your_postgresql_connection_string
FRONTEND_URL=http://localhost:3000
```

Use the actual variable names expected by the backend configuration. `DATABASE_URL` is required for production PostgreSQL; local development uses SQLite.

### 5. Start the Backend

```bash
npm start
```

The backend runs at:

```text
http://localhost:5000
```

For additional backend configuration and production deployment instructions, refer to:

`backend/README.md`

---

## Environment and Security

To protect user information and application credentials:

- Keep API keys in backend environment variables.
- Never expose the Gemini API key in React frontend code.
- Use a strong, private JWT secret.
- Hash passwords before storing them.
- Keep `.env` files out of version control.
- Configure production database credentials securely.
- Configure production frontend origins through `FRONTEND_URL` or `CORS_ORIGINS`.
- Keep local SQLite data and sensitive files out of GitHub.

The local demo account, when seeded in non-production SQLite development, is:

```text
Email: emma@example.com
Password: password123
```

This account is intended only for local development. Do not use these credentials in production.

---

## Current Implementation Status

Lerni is an actively developed learning platform. The following table distinguishes implemented functionality from remaining work.

| Feature | Status |
|---|---|
| User registration and authentication | Implemented |
| Protected Study routes | Implemented |
| Eight-subject Study catalogue | Implemented |
| Dedicated lesson routes | Implemented |
| Available lesson content | Implemented for matching content |
| Lesson completion tracking | Implemented |
| Per-user progress storage | Implemented |
| Legacy quiz experience | Implemented |
| Legacy simplified content | Implemented |
| Legacy break experience | Implemented |
| Legacy analytics experience | Implemented |
| Optional camera-based expression estimation | Available in legacy experience |
| Gemini AI Tutor | Backend integration available when configured |
| PostgreSQL production support | Required for production |
| AI Tutor persistent conversation history | Not yet implemented |
| Lesson-specific quizzes in the new Study reader | Remaining work |
| Additional subject lesson content | Remaining work |

## Future Enhancements

Lerni can be extended with additional capabilities to improve the learning experience.

### 1. Expanded Study Content
- Add lessons for all eight subjects.
- Introduce more structured academic resources.
- Expand lesson-specific learning objectives.

### 2. Advanced AI Tutor
- Context-aware explanations based on the selected lesson.
- Persistent AI conversation history.
- Personalized question-and-answer sessions.
- AI-generated practice questions.

### 3. Improved Adaptive Learning
- More personalized learning recommendations.
- Improved expression-estimation experience.
- Additional learning engagement indicators.

### 4. Enhanced Analytics
- Long-term learning progress reports.
- Subject-wise performance comparisons.
- Personalized study recommendations.
- Detailed quiz history.

### 5. Learning Experience Improvements
- Integrate lesson-specific quizzes into the current Study reader.
- Add additional interactive exercises.
- Improve accessibility and responsive design.

---

## Why Lerni?

Lerni is built around a simple idea: **every student should have a learning experience that supports their individual learning needs.**

Instead of focusing only on delivering study material, Lerni brings together structured lessons, AI-powered assistance, optional emotion-aware learning, interactive assessments, and progress tracking.

The platform aims to make studying more engaging while helping students understand their learning activities and identify areas for improvement.

## Project Information

| Attribute | Details |
|---|---|
| Project Name | Lerni |
| Category | AI-Powered EdTech |
| Project Type | Full-Stack Web Application |
| Development | Independent Project |
| Frontend | React 18 |
| Backend | Node.js and Express.js |
| AI Integration | Gemini API |
| Database | SQLite / PostgreSQL |
| Project Status | Actively Developing |

## Author

**Developed as an independent AI-powered full-stack learning platform project.**

- **GitHub:** https://github.com/SHRABANTI044
- **LinkedIn:** http://www.linkedin.com/in/shrabanti-saha-2650a1310

---

<p align="center">

  **Lerni – Learn Smarter. Stay Focused. Grow Better.**

  *Making learning more adaptive, engaging, and personalized.*

</p>
