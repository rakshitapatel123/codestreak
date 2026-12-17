# 🚀 CodeStreak – Gamified Coding Practice Tracker

### Build Coding Habits. Maintain Streaks. Earn Rewards.

CodeStreak is a web-based coding practice tracker designed to help students and developers build consistent daily coding habits. It uses gamification features such as daily streaks, points, achievement badges, and leaderboards to make coding practice more engaging and motivating.

The application allows users to track their daily coding progress, monitor achievements, and visualize their learning consistency through an interactive dashboard.

---

## 📌 Project Overview

| Category | Details |
|---|---|
| Project Name | CodeStreak |
| Project Type | Web Development |
| Level | Intermediate |
| Frontend | HTML, CSS, JavaScript |
| Storage | Browser LocalStorage |
| Design | Responsive UI |
| Theme | Dark Mode & Light Mode |

---

## ✨ Features

### 1. Daily Coding Tracker
- Record the number of coding problems solved each day.
- Maintain daily coding streaks.
- Prevent multiple progress submissions on the same day.
- Automatically reset streaks after missed days.

### 2. Gamification System
- Earn 10 points for every problem solved.
- Unlock achievement badges.
- Track coding milestones.

**Available Badges:**

| Badge | Requirement |
|---|---|
| 🔰 Beginner | 3-Day Streak |
| 🔥 Consistent | 7-Day Streak |
| 🏆 Master | 30-Day Streak |

### 3. Interactive Dashboard
- View current coding streak.
- Monitor total problems solved.
- Track accumulated points.
- View unlocked badges.
- Check recent coding activity.

### 4. Leaderboard
- Display user rankings.
- Compare coding streaks.
- Compare total points.
- Sort users based on points.

### 5. Theme Customization
- Dark Mode.
- Light Mode.
- Save theme preferences in LocalStorage.

### 6. Responsive Design
- Mobile-friendly interface.
- Interactive navigation.
- Responsive dashboard and cards.
- Smooth animations and notifications.

### 7. Activity History
- Store daily coding progress.
- Display recent activity.
- Maintain the latest 50 activity records.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| JavaScript | Application logic and functionality |
| LocalStorage | Store user progress and preferences |
| Google Fonts | Typography |

---

## 📂 Project Structure

```text
CodeStreak/
│
├── index.html       # Main HTML structure
├── style.css        # Styling and responsive design
├── script.js        # Application logic
│
└── README.md        # Project documentation
```

---

## ⚙️ How to Run the Project

Follow these steps to run CodeStreak on your computer.

**Step 1: Clone the Repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Open the Project Folder**

```bash
cd CodeStreak
```

**Step 3: Open the Application**

- Open the project folder in Visual Studio Code.
- Open `index.html`.
- Run it using the Live Server extension.

**Step 4: Start Tracking**

- Navigate to the Tracker section.
- Enter the number of coding problems solved.
- Click Mark as Completed.
- Earn points and maintain your streak!

---

## 🧠 How It Works

1. The user enters the number of coding problems solved.
2. JavaScript validates the submitted information.
3. The application calculates the daily coding streak.
4. Points are awarded based on problems solved.
5. Achievement badges are unlocked when streak milestones are reached.
6. Progress and activity history are saved in browser LocalStorage.
7. The dashboard updates automatically with the latest statistics.

### Points Calculation

**Formula:**

`Total Points = Problems Solved × 10`

**Example:**

If a user solves 5 coding problems:

`5 × 10 = 50 Points`

---

## 💾 Data Storage

CodeStreak uses browser LocalStorage to save application data.

The following information is stored:

- Current coding streak.
- Total problems solved.
- Total points earned.
- Last activity date.
- Coding activity history.
- Theme preference.

**Note:** Data is stored locally in the browser and is not
