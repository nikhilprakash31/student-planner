# 📚 Student Planner

### Plan Better. Stay Focused. Make Progress.

\<p align="center">
&#x20; A web-based academic productivity dashboard designed to help students organize subjects, manage weekly schedules, track study progress, and build consistent study habits.
\</p>

\<p align="center">
&#x20; \<a href="[https://student-planner-hazel.vercel.app/](https://student-planner-hazel.vercel.app/)">
&#x20;   \<img src="[https://img.shields.io/badge/LIVE%20DEMO-Visit%20Application-6C63FF?style=for-the-badge&logo=vercel&logoColor=white](https://img.shields.io/badge/LIVE%20DEMO-Visit%20Application-6C63FF?style=for-the-badge\&logo=vercel\&logoColor=white)" alt="Live Demo">
&#x20; \</a>
&#x20; \<a href="[https://github.com/nikhilprakash31/student-planner](https://github.com/nikhilprakash31/student-planner)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge\&logo=github)" alt="GitHub">
&#x20; \</a>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?style=flat-square\&logo=html5\&logoColor=white)">
&#x20; \<img src="[https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?style=flat-square\&logo=css3\&logoColor=white)">
&#x20; \<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square\&logo=javascript\&logoColor=black)">
&#x20; \<img src="[https://img.shields.io/badge/Storage-LocalStorage-orange?style=flat-square](https://img.shields.io/badge/Storage-LocalStorage-orange?style=flat-square)">
&#x20; \<img src="[https://img.shields.io/badge/Deployed%20on-Vercel-black?style=flat-square&logo=vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?style=flat-square\&logo=vercel)">
\</p>

---

## 📌 Overview

**Student Planner** is a lightweight, browser-based academic productivity application built to simplify everyday study management.

Managing multiple subjects, assignment deadlines, weekly study plans, and personal productivity can become difficult without a structured system.

Student Planner brings these activities together in a single dashboard, allowing students to organize their academic responsibilities, monitor progress, and maintain focused study sessions.

The application uses vanilla JavaScript and browser LocalStorage to provide an interactive experience without requiring a backend server or database setup.

### 🌐 Live Demo

[**Launch Student Planner →**](https://student-planner-hazel.vercel.app/)

---

## 🖥️ Application Preview

\<p align="center">   \<img src="study planner.png" alt="Student Planner Application Dashboard" width="100%"> \</p>

\<p align="center">   \<em>Student Planner dashboard — subject management, academic scheduling, focused study sessions, music integration, and progress tracking.\</em> \</p>

---

## ✨ Features

\<table> \<tr> \<td width="50%">

### 📚 Subject Management

- Add and manage academic subjects.
- Set individual subject deadlines.
- Assign High, Medium, and Low priorities.
- Track subject completion percentages.
- Remove subjects when no longer needed.

\</td> \<td width="50%">

### 📅 Academic Scheduling

- Weekly Monday–Friday timetable.
- Organize study activities by time.
- Add tasks to schedule slots.
- Mark completed activities.
- Maintain a structured study routine.

\</td> \</tr> \<tr> \<td width="50%">

### ⏱️ Study Timer

- Configurable countdown sessions.
- Custom study duration.
- Real-time countdown display.
- Session completion notification.
- Study streak integration.

\</td> \<td width="50%">

### 📊 Progress Tracking

- Monitor subject completion.
- Identify completed subjects.
- Track consecutive study days.
- View study streak information.
- Monitor academic progress.

\</td> \</tr> \<tr> \<td width="50%">

### 🎵 Study Music

- Integrated Spotify playlist.
- Embedded music player.
- Access focus-oriented music.
- Listen while managing study tasks.

\</td> \<td width="50%">

### 💾 Data Persistence

- Browser-based LocalStorage.
- Save subject information.
- Preserve weekly schedule tasks.
- Maintain study streak information.
- Retain data between browser sessions.

\</td> \</tr> \</table>

---

## 🛠️ Technology Stack

| Technology        | Role                                                     |
| ----------------- | -------------------------------------------------------- |
| HTML5             | Application structure and interface                      |
| CSS3              | Dashboard styling, layouts, gradients and visual effects |
| JavaScript (ES6+) | Application logic, DOM manipulation and event handling   |
| LocalStorage API  | Client-side data persistence                             |
| Font Awesome      | Interface icons                                          |
| Spotify Embed     | Study music integration                                  |
| Vercel            | Hosting and deployment                                   |

---

## 🏗️ Application Architecture

The application follows a simple client-side architecture where JavaScript manages user interactions and updates the interface.

```mermaid
flowchart TD
    A["Student Planner Dashboard"]

    A --> B["Subject Management"]
    A --> C["Academic Schedule"]
    A --> D["Study Timer"]
    A --> E["Progress Tracker"]
    A --> F["Study Music"]

    B --> G["JavaScript Application Logic"]
    C --> G
    D --> G
    E --> G

    G --> H[("Browser LocalStorage")]
    F --> I["Spotify Embed"]

    H --> J["Saved Subjects"]
    H --> K["Schedule Data"]
    H --> L["Study Streak"]
```

### Application Workflow

1. The application initializes and retrieves previously saved information.
2. Students interact with the dashboard to manage their academic activities.
3. JavaScript processes user actions and updates the interface.
4. Updated information is stored in browser LocalStorage.
5. Previously saved information is restored when the application is reopened.

---

## 📂 Project Structure

```text
student-planner/
│
├── index.html
│   └── Main application structure
│
├── style.css
│   └── Dashboard styling and layouts
│
├── script.js
│   └── Application logic and interactions
│
├── study planner.png
│
└── README.md
    └── Project documentation
```

---

## ⚙️ Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Git
- Modern web browser
- Visual Studio Code (recommended)

### Step 1: Clone the repository

```bash
git clone https://github.com/nikhilprakash31/student-planner.git
```

### Step 2: Navigate to the project directory

```bash
cd student-planner
```

### Step 3: Run the application

Open `index.html` in your browser.

Alternatively, use the Live Server extension in Visual Studio Code.

**No additional dependencies, package installation, or build process are required.**

---

## 🌍 Deployment

The application is deployed using Vercel.

**Live URL:** [https://student-planner-hazel.vercel.app/](https://student-planner-hazel.vercel.app/)

To deploy your own version:

1. Import the repository into Vercel.
2. Configure it as a static frontend project.
3. Select the appropriate project root.
4. Deploy the application.
5. Access the generated deployment URL.

---

## 🔮 Future Enhancements

The following improvements are planned for future iterations:

- [ ] User authentication and personalized dashboards.
- [ ] Cloud database integration and cross-device synchronization.
- [ ] Advanced Pomodoro timer with pause and resume.
- [ ] Customizable weekly and weekend schedules.
- [ ] Interactive academic analytics and progress charts.
- [ ] Subject editing, searching, and filtering.
- [ ] Assignment and examination reminders.
- [ ] Study session history and productivity reports.
- [ ] Data export and backup functionality.
- [ ] Automated testing and accessibility improvements.

---

## ⚠️ Current Limitations

- Data is stored locally in the browser and is not synchronized across devices.
- The weekly timetable currently uses predefined weekday and time slots.
- Timer controls are limited to starting a countdown session.
- Study streaks are updated through completed timer sessions.
- Spotify functionality depends on external service availability.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/your-feature
```

3. Implement and test your changes.
4. Commit your changes.

```bash
git add .
git commit -m "Add: describe your improvement"
```

5. Push your branch.

```bash
git push origin feature/your-feature
```

6. Open a Pull Request.

---

## 👨‍💻 Author

**Nikhil Prakash**

Software development enthusiast interested in building practical applications, improving programming skills, and exploring technology-driven solutions.

\<p>
&#x20; \<a href="[https://github.com/nikhilprakash31](https://github.com/nikhilprakash31)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-nikhilprakash31-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-nikhilprakash31-181717?style=for-the-badge\&logo=github)" alt="GitHub Profile">
&#x20; \</a>
\</p>

**Repository:** [nikhilprakash31/student-planner](https://github.com/nikhilprakash31/student-planner)

**Live Application:** [Student Planner](https://student-planner-hazel.vercel.app/)

---

\<p align="center">
&#x20; \<b>Built to make student productivity simpler and more organized.\</b>
\</p>
