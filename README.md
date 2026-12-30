# 🎓 Online Examination Management System

An Online Examination Management System that allows teachers to create and manage courses, prepare exams, add questions and multiple-choice answers, and evaluate student performance.

Students can register, browse available courses, take online exams, submit their answers, and view their examination results.

## 🚀 Project Overview

The main goal of this project is to provide a complete online platform for managing examinations and helping students evaluate their knowledge.

The system supports three main activities:

- **Admin:** Manage users, courses, and the overall platform.
- **Teachers:** Create courses, prepare exams, manage questions, and review student performance.
- **Students:** Enroll in courses, take exams, submit answers, and view results.

## ✨ Main Features

### 👨‍🏫 Teacher Features
- Create and manage courses.
- Create exams for each course.
- Add multiple-choice questions.
- Add multiple answer choices for each question.
- Identify the correct answer.
- Set exam duration and availability.
- Review student exam submissions and results.
- Track student performance.

### 👨‍🎓 Student Features
- Register and log in.
- Browse available courses.
- View available exams.
- Start and complete examinations.
- Answer multiple-choice questions.
- Submit exam answers.
- View exam scores and results.
- Review previous examination history.

### 🛡️ Admin Features
- Manage student and teacher accounts.
- Manage courses and examinations.
- Monitor platform activities.
- View user activity logs.

## 🗄️ Database Design

The project uses Microsoft SQL Server.

### Main Database Tables

| Table | Description |
|---|---|
| `userProfile` | Stores user information and profiles. |
| `courses` | Stores course information and course creators. |
| `exams` | Stores examinations associated with courses. |
| `questions` | Stores exam questions. |
| `choices` | Stores possible answers for each question. |
| `UserActivityLog` | Tracks user activities. |

### Database Relationships

- A teacher can create multiple courses.
- A course can contain multiple exams.
- An exam can contain multiple questions.
- A question can have multiple answer choices.
- A user can perform multiple activities recorded in the activity log.

### Database Structure

```text
userProfile
    |
    |---- courses
              |
              |---- exams
                       |
                       |---- questions
                                  |
                                  |---- choices

userProfile
    |
    |---- UserActivityLog
```

## 🛠️ Technologies

**Database**
- Microsoft SQL Server

**Backend**
- [Your backend technology]

**Frontend**
- [Your frontend technology]

**Tools**
- Visual Studio / Visual Studio Code
- SQL Server Management Studio (SSMS)
- Git and GitHub

## 📂 Project Modules

```text
OnlineExaminationSystem/
│
├── Backend/
│   ├── Authentication/
│   ├── Users/
│   ├── Courses/
│   ├── Exams/
│   ├── Questions/
│   ├── Choices/
│   └── Results/
│
├── Frontend/
│   ├── Authentication/
│   ├── Student/
│   ├── Teacher/
│   └── Admin/
│
├── Database/
│   ├── Tables/
│   ├── StoredProcedures/
│   └── Scripts/
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd OnlineExaminationSystem
```

### 2. Database Setup

1. Open SQL Server Management Studio.
2. Create a database named `schoolManagement`.
3. Execute the database creation scripts.
4. Make sure all relationships and foreign keys are configured correctly.

### 3. Backend Setup

Configure your