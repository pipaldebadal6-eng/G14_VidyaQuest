# 🎮 VidyaQuest – Gamified Learning Platform for Rural Education

**Learn. Play. Achieve.**

VidyaQuest is a MERN stack-based gamified learning platform designed to make education more interactive, accessible, and engaging for rural students. It combines educational content with game-based learning, interactive quizzes, rewards, and progress tracking to enhance student motivation and learning outcomes.

## 📌 Problem Statement

Students in rural areas often face limited educational resources, poor internet connectivity, lack of interactive learning methods, and reduced engagement with traditional education systems. VidyaQuest aims to bridge this educational gap through an engaging, accessible, and student-friendly digital learning environment.

## 🎯 Objectives

- Improve student engagement through gamification.
- Make learning interactive and enjoyable.
- Provide accessible educational resources for rural students.
- Encourage continuous learning through rewards and achievements.
- Monitor student performance and learning progress.
- Reduce the digital education gap between rural and urban communities.

## ✨ Key Features

- **User Authentication:** Student registration and login.
- **Gamified Learning:** Educational activities integrated with game mechanics.
- **Interactive Quizzes:** Subject-based quizzes to evaluate knowledge.
- **Reward System:** Points and achievements to motivate students.
- **Progress Tracking:** Monitor individual learning performance.
- **Interactive Dashboard:** User-friendly access to learning activities.
- **Responsive Design:** Compatible with mobile phones, tablets, and desktops.
- **Rural-Focused Education:** Accessibility and simplified learning experiences.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Node.js | Backend runtime environment |
| Express.js | Backend framework |
| MongoDB | Database management |
| JavaScript | Application development |
| HTML5 & CSS3 | User interface and styling |
| REST APIs | Frontend and backend communication |
| Git & GitHub | Version control |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Student / User] --> B[React.js Frontend]
    B <--> C[REST API]
    C <--> D[Node.js + Express.js]
    D <--> E[(MongoDB)]
```

## 📂 Project Structure

Illustrative MERN directory structure; adjust to match the repository.

```text
VidyaQuest/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── App.jsx
│   └── package.json
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── package.json
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- MongoDB or MongoDB Atlas
- Git

### 1. Clone the Repository

```bash
git clone <repository-url>
cd VidyaQuest
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory. Example configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Never commit real credentials or your `.env` file to GitHub.

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal from the project root:

```bash
cd frontend
npm install
npm run dev
```

Open the local development URL displayed in the terminal. Match the directory names, environment variables, and scripts to the actual codebase.

## ⚙️ Working Methodology

1. Students register and log in to the platform.
2. Students access educational content and learning activities.
3. Students participate in interactive quizzes and gamified challenges.
4. Points and rewards are awarded based on performance.
5. Learning progress is recorded in the database.
6. Students monitor performance and achievements through the dashboard.

## 🌍 Sustainable Development Goals (SDGs)

- **SDG 4 – Quality Education:** Promotes accessible and interactive education.
- **SDG 10 – Reduced Inequalities:** Helps bridge the educational gap between rural and urban communities.

## 🔮 Future Enhancements

- AI-powered personalized learning recommendations.
- Multilingual educational content.
- Offline learning and low-bandwidth optimization.
- Advanced leaderboard and achievement system.
- Teacher and parent monitoring dashboards.
- Mobile application development.
- Voice-assisted learning.
- Adaptive difficulty levels based on student performance.

## 📸 Project Screenshots

<!-- Add screenshots of the home page, login, student dashboard, learning activities, quiz module and progress tracking here. -->

## 🔗 Live Demo

- **Live Application:** [Add live project URL]
- **YouTube Demonstration:** [Add YouTube video URL]

## 👨‍💻 Development Team

| Name | Role |
|---|---|
| Badal Pipalde | Project Team Member |
| Arun Chouhan | Project Team Member |
| Arnav Patil | Project Team Member |

**Department:** Computer Science and Engineering  
**Institute:** Acropolis Institute of Technology and Research, Indore  
**Project Type:** B.Tech Major Project

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome to improve the platform and expand its educational capabilities.

## 📜 License

This project has been developed for academic and educational purposes. No specific open-source license is declared here.

## 💙 Acknowledgement

We express our sincere gratitude to our project guide, faculty members, and Acropolis Institute of Technology and Research for their continuous guidance, encouragement, and support throughout the development of VidyaQuest.

---

**VidyaQuest – Transforming Education Through Gamification.**

*Making learning accessible, engaging, and rewarding for every student.*

⭐ If you find this project useful, consider giving the repository a star!
