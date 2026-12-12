# 📅 Scheduler — Class Timetable & Event Management System

Scheduler is a web-based application developed to simplify class timetable and academic event management for students and faculty.

The application provides students with a centralized place to view their weekly class schedules, faculty information and upcoming academic events. It also includes a teacher dashboard for managing timetable entries and events.

Developed as an academic team project by **Pravin Gaikwad and Abhay Mourya** at S. M. Joshi College, Hadapsar.

> **Project status:** Academic demonstration project. The application is available as a live demo but is not currently used as an official college management system.

## Live Demo & Repository

- **Live Demo:** [smj.pg513.in](https://smj.pg513.in/)
- **GitHub Repository:** [classManagement](https://github.com/pravinga513/classManagement)
- **Portfolio:** [pg513.in](https://portfolio.pg513.in/)

## Application Preview

### Student Timetable

The timetable interface allows students to view their weekly class schedule and navigate between days.

![Class timetable](assets/screenshots/timetable.png)

### Events Management

Students can explore upcoming academic events and view relevant event information.

![Events management](assets/screenshots/events.png)

### Teacher Dashboard

The teacher dashboard provides an interface for managing timetable and academic event information.

![Teacher dashboard](assets/screenshots/dashboard.png)

### Teacher Login

Authentication interface for accessing the teacher management area.

![Teacher login](assets/screenshots/teacher-login.png)

### Notifications

Notification interface for keeping users informed about timetable and academic event updates.

![Notifications](assets/screenshots/notifications.png)

### Database Structure

The application uses Google Sheets as its data storage layer, with separate worksheets for administrators, teachers, timetables and events.

![Google Sheets database structure](assets/screenshots/database-structure.png)

*The database screenshot should contain demonstration data only. Do not publish real passwords, personal information or credentials.*

## Key Features

Based on the project presentation and application screens, Scheduler includes the following areas:

- **Interactive Timetable** — weekly class schedule with day-wise navigation.
- **Faculty Information** — access to teacher information associated with the academic schedule.
- **Academic Events** — view upcoming events and important academic activities.
- **Event Filtering** — explore events by relevant categories, subjects or dates.
- **Teacher Authentication** — login interface for authorized management access.
- **Timetable Management** — manage class timetable entries through the teacher interface.
- **Event Management** — add and manage academic event information.
- **Push Notifications** — notifications for relevant timetable and event updates using OneSignal.
- **Responsive Interface** — designed for use on desktop and mobile devices.
- **Installable Web Application** — designed to provide an app-like experience.

## Technology Stack

| Area | Technology |
|---|---|
| Frontend | HTML |
| Styling | CSS |
| Client-side functionality | JavaScript |
| Backend | Google Apps Script |
| Data storage | Google Sheets |
| Push notifications | OneSignal |
| Application type | Web Application |

## Data Structure

Google Sheets is used as the application's data storage layer.

The project uses separate worksheets to organise its information:

| Worksheet | Purpose |
|---|---|
| `Admins` | Administrator information |
| `Teachers_BCOMCA` | Teacher information |
| `Timetable_BCOMCA` | Class timetable records |
| `Events_BCOMCA` | Academic event records |

## How It Works

The application follows a web-based architecture:

```text
             Students / Teachers
                      |
                      v
              Scheduler Web App
              HTML / CSS / JS
                      |
                      v
             Google Apps Script
                 Backend
                      |
                      v
               Google Sheets
                Data Storage

                      |
                      v
              OneSignal Service
              Push Notifications
```

- Students access the web application to view timetable and event information.
- The frontend communicates with Google Apps Script to retrieve and manage application data.
- Google Sheets stores the application's records.
- OneSignal is used for push notification functionality.

## Project Objective

The objective of Scheduler was to explore how web technologies and cloud-based services can be combined to build a centralized academic scheduling and event management system.

The project provided practical experience in frontend development, backend integration, Google Apps Script, spreadsheet-based data management and notification services.

## Development Team

**Pravin Gaikwad** and **Abhay Mourya**

Developed as a collaborative academic project at **S. M. Joshi College, Hadapsar**.

## Project Information

| Detail | Information |
|---|---|
| Project Name | Scheduler |
| Project Type | Academic Team Project |
| Application | Class Timetable & Event Management System |
| Institution | S. M. Joshi College, Hadapsar |
| Development | Pravin Gaikwad & Abhay Mourya |
| Deployment | Demonstration |
| Current Usage | Not in production |

---

*Scheduler — Bringing class schedules and academic events together.*
