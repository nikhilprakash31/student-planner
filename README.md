# 📚 Student Planner

### Plan Better. Stay Focused. Make Progress.

A browser-based academic productivity dashboard that helps students organize subjects, plan weekly study activities, track completion, and build consistent study habits.

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Open_Student_Planner-6C63FF?style=for-the-badge&logo=vercel&logoColor=white)](https://student-planner-hazel.vercel.app/)
[![GitHub Repository](https://img.shields.io/badge/SOURCE_CODE-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nikhilprakash31/student-planner)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![LocalStorage](https://img.shields.io/badge/Storage-LocalStorage-orange?style=flat-square)
![Vercel](https://img.shields.io/badge/Hosting-Vercel-black?style=flat-square&logo=vercel&logoColor=white)

---

## 📌 Overview

Student Planner brings everyday study-management activities into one dashboard. Instead of keeping subject deadlines, weekly plans, and study sessions in separate places, students can manage these activities through a single browser-based application.

The project is built with HTML, CSS, and vanilla JavaScript. It uses the browser's `localStorage` API to retain planner information between visits on the same browser and origin.

**Live application:** [Launch Student Planner](https://student-planner-hazel.vercel.app/)

---

## 🖥️ Application Preview

![Student Planner dashboard](./Study%20Planner.png)

*The dashboard brings together subject management, the academic timetable, a study timer, Spotify study music, and progress tracking.*

---

## ✨ Features

| Feature | What it does |
|---|---|
| **Subject management** | Add subjects with a priority level and deadline; update progress or remove a subject. |
| **Deadline awareness** | Display deadline information and urgency based on the remaining days. |
| **Academic schedule** | Add tasks to weekday timetable slots and mark scheduled tasks as complete. |
| **Study timer** | Set a study-session duration and run a countdown timer. |
| **Progress tracking** | View subject completion and the current study streak. |
| **Study music** | Listen through an embedded Spotify playlist. |
| **Local persistence** | Save subjects, schedule tasks, and streak information in browser storage. |

### 📚 Subject Management

- Add subjects with individual names and deadlines.
- Assign High, Medium, or Low priority.
- Monitor subject completion percentages.
- View subjects in an organized dashboard.
- Remove subjects when they are no longer needed.

### 📅 Academic Schedule

- Plan activities across Monday to Friday.
- Add tasks to available timetable slots.
- Mark completed tasks.
- Keep schedule information saved in the browser.

### ⏱️ Focus Timer

- Choose a study-session duration.
- Start a countdown-based session.
- Receive a notification when the timer finishes.
- Update the study streak when a timed session is completed.

### 📊 Progress Tracking

- Monitor subject completion.
- Identify completed subjects.
- View the current study streak.
- Keep track of study activity through the dashboard.

### 🎵 Study Music

- Access an embedded Spotify playlist.
- Listen to focus-oriented music while using the planner.
- Keep study music available within the application.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and application sections |
| CSS3 | Layout, styling, gradients, and visual presentation |
| JavaScript (ES6+) | Application logic, DOM updates, event handling, and timer |
| Browser `localStorage` | Client-side data persistence |
| Font Awesome 6 | Interface icons |
| Spotify Embed | Embedded study playlist |
| Vercel | Application hosting and deployment |

---

## 🏗️ Application Architecture

The application uses a client-side architecture. JavaScript manages user interactions, updates the interface, and saves planner information in browser storage.

```mermaid
flowchart TD
    A["Student Planner Dashboard"] --> B["Subject Management"]
    A --> C["Academic Schedule"]
    A --> D["Study Timer"]
    A --> E["Progress Tracker"]
    A --> F["Study Music"]

    B --> G["JavaScript Application Logic"]
    C --> G
    D --> G
    E --> G

    G --> H[("Browser localStorage")]
    F --> I["Spotify Embed"]

    H --> J["Subjects"]
    H --> K["Schedule Tasks"]
    H --> L["Study Streak"]
```

### Application Workflow

1. The application initializes and retrieves previously saved information.
2. Students use the dashboard to manage their academic activities.
3. JavaScript processes user actions and updates the interface.
4. Updated planner information is saved in browser `localStorage`.
5. Previously saved information is restored when the application is reopened.

### Browser Data Storage

| Storage key | Information |
|---|---|
| `subjects` | Subject names, priorities, deadlines, and progress |
| `schedule` | Schedule tasks and their completion status |
| `streak` | Current study streak |
| `lastStudyDate` | Date of the last completed study session |

Data is stored per browser and website origin. It is not synchronized across devices.

---

## 📂 Project Structure

```text
student-planner/
├── index.html
├── style.css
├── script.js
├── Study Planner.png
└── README.md
```

| File | Description |
|---|---|
| `index.html` | Main application structure |
| `style.css` | Dashboard styling and layout |
| `script.js` | Application logic and interactions |
| `Study Planner.png` | Application dashboard screenshot |
| `README.md` | Project documentation |

---

## ⚙️ Getting Started

### Prerequisites

- Git
- A modern web browser
- Visual Studio Code (optional)

### 1. Clone the repository

```bash
git clone https://github.com/nikhilprakash31/student-planner.git
```

### 2. Navigate to the project directory

```bash
cd student-planner
```

### 3. Run the application

Open `index.html` directly in your browser.

Alternatively, use the Live Server extension in Visual Studio Code.

No package installation or build command is required.

---

## 🌐 Deployment

The application is deployed using **Vercel**.

**Live URL:** [https://student-planner-hazel.vercel.app/](https://student-planner-hazel.vercel.app/)

The repository can be connected to Vercel for deployment. Configure the project as a static frontend and select the directory containing `index.html`.

---

## ⚠️ Current Limitations

- Planner information is stored in the current browser's local storage; there is no account system or cloud synchronization.
- The timetable uses predefined weekday and time slots.
- The timer currently supports starting a countdown; pause and resume controls are not implemented.
- The study streak is updated when a timed study session finishes.
- Spotify playback depends on Spotify and browser/network availability.

---

## 🔮 Potential Improvements

- [ ] Add subject editing, searching, and filtering.
- [ ] Add pause, resume, and reset controls to the study timer.
- [ ] Support customizable timetable days and time slots.
- [ ] Add study-session history and productivity analytics.
- [ ] Add data export and import.
- [ ] Add optional authentication and cloud synchronization.
- [ ] Add automated tests and a GitHub Actions workflow.
- [ ] Improve keyboard navigation and accessibility.

---

## 🤝 Contributing

Suggestions and contributions are welcome.

1. Fork the repository.
2. Create a branch for your change:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Make and test your changes in a browser.
4. Commit your work:

   ```bash
   git add .
   git commit -m "Add: describe your change"
   ```

5. Push your branch:

   ```bash
   git push origin feature/your-feature
   ```

6. Open a Pull Request with a clear description of the change.

---

## 👨‍💻 Author

**Nikhil Prakash**

- GitHub: [@nikhilprakash31](https://github.com/nikhilprakash31)
- Repository: [student-planner](https://github.com/nikhilprakash31/student-planner)
- Live application: [Student Planner](https://student-planner-hazel.vercel.app/)

---

*Built to make student productivity simpler and more organized.*
