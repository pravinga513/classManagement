# 📅 Scheduler – Class Timetable & Event Management System

A web-based class scheduling and event management platform designed to simplify academic coordination between students and teachers.

Scheduler provides students with a centralised interface to view their weekly class timetable, check upcoming academic events, and receive browser push notifications for important updates. Teachers can access a dedicated dashboard to manage timetable entries and publish academic events.

**Developed as an academic project at S. M. Joshi College, Hadapsar.**

<p align="center">
  <img src="assets/screenshots/timetable.png" width="85%" alt="Scheduler Timetable Dashboard">
</p>

<p align="center">
  <a href="https://smj.pg513.in/">Live Demo</a> •
  <a href="https://github.com/pravinga513/classManagement">Source Code</a>
</p>

---

## ✨ Features

### 🎓 Student Dashboard

- **Weekly Timetable:** View the complete weekly class schedule.
- **Day-wise Navigation:** Switch between individual days of the week.
- **Class Information:** View subject names, teacher details, timings and classroom numbers.
- **Events Dashboard:** Browse upcoming academic events and announcements.
- **Event Filtering:** Filter events by type, subject, title and date.
- **Responsive Interface:** Access the application from desktop and mobile devices.

### 👨‍🏫 Teacher Dashboard

- **Teacher Authentication:** Dedicated teacher login interface.
- **Add Timetable:** Create new timetable entries.
- **Manage Timetable:** Manage existing class schedules.
- **Add Events:** Publish assignments, examinations, notices and other academic events.
- **Manage Events:** Maintain and update event information.

### 🔔 Push Notifications

- Browser-based push notifications for important academic updates.
- Notifications for newly published timetable entries.
- Notifications for new academic events.
- Event information including subject, date, time and description.
- Helps students stay informed without constantly checking the website.

---

## 🖥️ Application Screenshots

### 1. Student Dashboard

The student interface provides access to the timetable, events and teacher information.

<p align="center">
  <img src="assets/screenshots/timetable.png" width="90%" alt="Weekly Class Timetable">
</p>

### 2. Events & Announcements

Students can view upcoming academic events and use available filters to find relevant information.

<p align="center">
  <img src="assets/screenshots/events.png" width="90%" alt="Events Dashboard">
</p>

### 3. Teacher Administration

The teacher dashboard provides tools to publish and manage academic information.

<p align="center">
  <img src="assets/screenshots/dashboard.png" width="90%" alt="Teacher Dashboard">
</p>

### 4. Teacher Authentication

A dedicated login interface protects access to teacher management features.

<p align="center">
  <img src="assets/screenshots/teacher-login.png" width="75%" alt="Teacher Login">
</p>

### 5. Browser Push Notifications

Students receive notifications about newly added timetable entries and academic events.

<p align="center">
  <img src="assets/screenshots/notifications.png" width="65%" alt="Browser Push Notifications">
</p>

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Frontend functionality and interactions |
| Google Apps Script | Backend logic and data operations |
| Google Sheets | Data storage and management |
| Browser Push Notifications | Academic updates and reminders |

---

## 🗄️ Database Structure

Google Sheets is used as the application's data storage layer.

The project organises academic information into separate worksheets.

| Worksheet | Purpose |
|---|---|
| `Admins` | Administrator information |
| `Teachers_BCOMCA` | Teacher records |
| `Timetable_BCOMCA` | Class timetable entries |
| `Events_BCOMCA` | Academic events and announcements |

### Data Flow

```text
       Student / Teacher
               |
               v
        Web Application
         HTML / CSS / JS
               |
               v
       Google Apps Script
          Backend Logic
               |
               v
         Google Sheets
          Data Storage
               |
               v
       Updated Application
               |
               v
       Browser Notifications
```

---

## ⚙️ How It Works

1. Students open the web application to access academic information.
2. The application retrieves timetable and event information through the backend.
3. Google Apps Script processes data requests and communicates with Google Sheets.
4. Teachers use the authenticated dashboard to add or manage academic information.
5. Browser notifications inform subscribed users about relevant updates.

---

## 🚀 Live Application

**Website:** https://smj.pg513.in/

The application is hosted as a publicly accessible web application.

---

## 👨‍💻 Development Team

This project was developed collaboratively by:

**Pravin Gaikwad**
- GitHub: [@pravinga513](https://github.com/pravinga513)
- Portfolio: [pg513.in](https://pg513.in)

**Abhay Mourya**

---

## 🎯 Project Purpose

The project was developed to simplify academic scheduling and communication within a college environment.

Instead of relying entirely on manually checking timetable updates and event announcements, students can access academic information through a single web application.

It also provides teachers with a centralised interface for maintaining schedules and communicating important updates.

---

## 🔮 Future Improvements

- Role-based access control.
- Improved authentication and account security.
- Individual student timetable personalisation.
- Automated event reminders.
- Improved notification preferences.
- Enhanced administrative analytics.
- Better data validation and error handling.

---

## 📌 Project Information

| Attribute | Details |
|---|---|
| Project | Class Timetable & Event Management System |
| Application Name | Scheduler |
| Category | Web Application |
| Development | Collaborative Academic Project |
| Institution | S. M. Joshi College, Hadapsar |
| Live Status | Deployed |
| Repository | [classManagement](https://github.com/pravinga513/classManagement) |

---

<p align="center">
  <b>Built to make academic scheduling and communication simpler.</b>
  <br>
  Developed by Pravin Gaikwad & Abhay Mourya.
</p>
