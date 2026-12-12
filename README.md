# 📅 Scheduler – Class Timetable & Event Management System

A web-based class scheduling and event management platform designed to simplify academic coordination between students and teachers.

**Scheduler** provides students with a centralised interface to view weekly class timetables, check upcoming academic events and receive browser push notifications. Teachers can use a dedicated dashboard to manage timetable entries and publish academic announcements.

Developed as a collaborative academic project at **S. M. Joshi College, Hadapsar**.

\<p align="center">
&#x20; \<img src="assets/screenshots/timetable.png" width="90%" alt="Scheduler Student Dashboard">
\</p>

\<p align="center">
&#x20; \<a href="[https://smj.pg513.in/](https://smj.pg513.in/)">Live Demo\</a> •
&#x20; \<a href="[https://github.com/pravinga513/classManagement](https://github.com/pravinga513/classManagement)">GitHub Repository\</a> •
&#x20; \<a href="[https://portfolio.pg513.in/](https://portfolio.pg513.in/)">Developer Portfolio\</a>
\</p>

> **Project Status:** Academic demonstration project. The application is deployed for demonstration purposes and is not currently used as an operational college management system. Sample data may be displayed.

---

## ✨ Features

### 🎓 Student Dashboard

- **Weekly Timetable:** View the weekly class schedule.
- **Day-wise Navigation:** Switch between individual weekdays.
- **Class Information:** View subject names, teacher details, timings and classroom numbers.
- **Events Dashboard:** Browse upcoming academic events and announcements.
- **Event Filtering:** Filter events by type, subject, title and date.
- **Responsive Interface:** Access the application on desktop and mobile devices.

### 👨‍🏫 Teacher Dashboard

- **Teacher Authentication:** Dedicated teacher login interface.
- **Add Timetable:** Create new timetable entries.
- **Manage Timetable:** Manage existing class schedules.
- **Add Events:** Publish assignments, examinations, notices and other academic events.
- **Manage Events:** Maintain and update event information.

### 🔔 Push Notifications

- Browser push notifications for academic updates.
- Notifications for newly published timetable entries.
- Notifications for new academic events.
- Event information including subject, date, time and description.

---

## 🖥️ Application Screenshots

### 1. Student Dashboard

The student interface provides access to class schedules, events and teacher information.

\<p align="center">
&#x20; \<img src="assets/screenshots/timetable.png" width="95%" alt="Weekly Class Timetable">
\</p>

### 2. Events & Announcements

Students can browse upcoming academic events and filter information using available filters.

\<p align="center">
&#x20; \<img src="assets/screenshots/events.png" width="95%" alt="Events Dashboard">
\</p>

### 3. Teacher Administration

The teacher dashboard provides tools for publishing and managing academic information.

\<p align="center">
&#x20; \<img src="assets/screenshots/dashboard.png" width="95%" alt="Teacher Dashboard">
\</p>

### 4. Teacher Authentication

A dedicated login interface for accessing teacher management features.

\<p align="center">
&#x20; \<img src="assets/screenshots/teacher-login.png" width="80%" alt="Teacher Login">
\</p>

### 5. Browser Push Notifications

Examples of notifications for newly published timetable entries and academic events.

\<p align="center">
&#x20; \<img src="assets/screenshots/notifications.png" width="65%" alt="Browser Push Notifications">
\</p>

---

## 🛠️ Technology Stack

| Technology                | Purpose                           |
| ------------------------- | --------------------------------- |
| HTML5                     | Application structure             |
| CSS3                      | Styling and responsive layouts    |
| JavaScript                | Frontend functionality            |
| Google Apps Script        | Backend logic and data operations |
| Google Sheets             | Data storage and management       |
| Push Notification Service | Browser notifications             |

---

## 🗄️ Database Structure

Google Sheets is used as the application's data storage layer.

The project organises academic information into separate worksheets.

| Worksheet          | Purpose                           |
| ------------------ | --------------------------------- |
| `Admins`           | Administrator information         |
| `Teachers_BCOMCA`  | Teacher records                   |
| `Timetable_BCOMCA` | Class timetable entries           |
| `Events_BCOMCA`    | Academic events and announcements |

### Database Overview

\<p align="center">
&#x20; \<img src="assets/screenshots/database-structure.png" width="100%" alt="Google Sheets Database Structure">
\</p>

*The screenshot uses demonstration data with sensitive information removed.*

---

## 🔄 Application Architecture

The application uses Google Apps Script as its backend and Google Sheets for data storage.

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

1. Students access the web application to view academic information.
2. The application retrieves timetable and event information through the backend.
3. Google Apps Script processes data requests and communicates with Google Sheets.
4. Teachers use the management dashboard to add or update academic information.
5. Push notifications communicate relevant timetable and event updates to subscribed users.

---

## 🎯 Project Objective

The project was developed to simplify academic scheduling and communication within a college environment.

It demonstrates how a lightweight web application can combine frontend technologies, cloud-based backend services and spreadsheet-based data storage to manage academic information.

The project also provided practical experience in building a collaborative application with separate student and teacher interfaces.

---

## 🔮 Future Improvements

- Improved authentication and account security.
- Role-based access control.
- Individual student timetable personalisation.
- Automated event reminders.
- Improved notification preferences.
- Enhanced administrative analytics.
- Better data validation and error handling.

---

## 👨‍💻 Development Team

This project was developed collaboratively by:

### Pravin Gaikwad

- GitHub: [@pravinga513](https://github.com/pravinga513)
- Portfolio: [portfolio.pg513.in](https://portfolio.pg513.in/)

### Abhay Mourya

---

## 📌 Project Information

| Attribute        | Details                                                           |
| ---------------- | ----------------------------------------------------------------- |
| Project Name     | Class Timetable & Event Management System                         |
| Application Name | Scheduler                                                         |
| Category         | Web Application                                                   |
| Development Type | Collaborative Academic Project                                    |
| Institution      | S. M. Joshi College, Hadapsar                                     |
| Deployment       | Demonstration                                                     |
| Current Usage    | Not in production                                                 |
| Repository       | [classManagement](https://github.com/pravinga513/classManagement) |
| Live Demo        | [smj.pg513.in](https://smj.pg513.in/)                             |

---

\<p align="center">   \<b>Built to make academic scheduling and communication simpler.\</b>   \<br>\<br>   Developed by Pravin Gaikwad & Abhay Mourya.   \<br>   \<a href="[https://portfolio.pg513.in/](https://portfolio.pg513.in/)">PG513 Developer Portfolio\</a> \</p>
