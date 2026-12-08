# TheatreHub

**TheatreHub** is an information system for managing theatre processes.  
The project was developed as an educational system for automating a theatre's work: from creating a production and casting roles to rehearsals, tasks, props, finances, notifications, an activity log and backups.

## Project Goal

The goal of TheatreHub is to create a single system in which theatre management, directors, actors, the production team and the finance manager can work with up-to-date information about productions, rehearsals, tasks, performances and production preparation.

The system helps to:

- structure the process of preparing productions;
- manage actors, roles, scenes and rehearsals;
- track tasks and deadlines;
- monitor the readiness of props, costumes, makeup, sets and equipment;
- keep track of financial transactions;
- view the event calendar;
- receive notifications about important changes;
- keep a log of user actions;
- create database backups.

## Technologies

The project is built with the following technologies:

- **ASP.NET Core MVC**
- **C#**
- **Entity Framework Core**
- **SQLite**
- **ASP.NET Core Identity**
- **Bootstrap**
- **ClosedXML** for exporting Excel reports
- **Razor Views**

## Main System Modules

### 1. Productions

The productions module lets you create and edit theatre productions and store their description, premiere date, duration, status and planned budget.

A production can have:

- acts;
- scenes;
- characters;
- roles;
- tasks;
- production elements;
- rehearsals;
- performances;
- financial transactions.

### 2. Acts and Scenes

The system supports structuring a production into acts and scenes.  
Each scene can have its own description, number, order within the production and linked roles.

### 3. Actors and Roles

The system lets you maintain a list of actors, create the characters of a production and cast actors in roles.

Supported features:

- main cast;
- understudy cast;
- casting statuses;
- role history through actor assignments.

### 4. Rehearsals

The rehearsals module lets you schedule rehearsals for the whole production, a single act or a specific scene.

For each rehearsal the following is stored:

- production;
- act or scene;
- hall;
- start date and time;
- end date and time;
- status;
- participants;
- attendance.

The system also checks rehearsals for overlaps in time and location.

### 5. Calendar

The calendar shows scheduled rehearsals and lets you filter events by:

- date;
- production;
- actor;
- hall.

This makes it easy to see the theatre's schedule at a glance.

### 6. Tasks

The tasks module is used to organise work on productions.

Tasks can be linked to:

- a production;
- an act;
- a scene;
- a responsible user;
- a deadline;
- a priority;
- a completion status.

Task comments are also supported.

### 7. Production Elements

The system lets you track the preparation of:

- props;
- costumes;
- makeup;
- sets;
- equipment;
- other production elements.

For each element you can set a status, a responsible person, a deadline and a link to a production, act or scene.

### 8. Production Readiness Check

For each production you can view the overall state of preparation:

- whether all roles have actors;
- whether there are open tasks;
- whether there are problematic production elements;
- whether rehearsals are scheduled;
- which elements still need attention.

This module helps quickly assess how ready a production is for its premiere or a performance.

### 9. Performances

The performances module lets you schedule specific shows.

For a performance you can specify:

- the production;
- date and time;
- hall;
- performance type;
- status;
- expected audience size;
- notes.

### 10. Finances

The finance module lets you keep track of income and expenses.

Supported features:

- planned amounts;
- actual amounts;
- transaction categories;
- transaction statuses;
- linking to a production, performance or production element;
- automatic income calculation based on audience size and ticket price.

A financial summary is also shown on the Dashboard.

### 11. Excel Export

The system supports exporting data to Excel:

- export of the user activity log;
- export of financial transactions.

The export respects the active filters on each page.

### 12. Notifications

The system generates notifications about important events and issues:

- upcoming rehearsals;
- overdue tasks;
- problematic production elements;
- financial events;
- production readiness status.

Users can view notifications and mark them as read.

### 13. User Activity Log

TheatreHub keeps a log of important user actions.

The log can record:

- record creation;
- editing;
- deletion;
- status changes;
- backup creation.

This makes the system's work more transparent and helps track changes.

### 14. Backups

The system supports creating backups of the SQLite database.

An administrator or the general director can download a `.zip` archive with the current copy of the database.

### 15. Dashboard

The system's home page works as a control panel.

The Dashboard shows:

- the total number of productions;
- the number of productions in preparation;
- the number of actors;
- upcoming rehearsals;
- open, overdue and critical tasks;
- problematic production elements;
- a financial summary;
- productions that need attention;
- recent user actions;
- quick links to the main sections.

## User Roles

The system implements role-based access control.

Main roles:

- **SystemAdmin** — full system administration;
- **GeneralDirector** — management of the theatre's main processes;
- **StageDirector** — work with productions, rehearsals and preparation;
- **AssistantDirector** — help with organising rehearsals and tasks;
- **Playwright** — work on the script and dramaturgy;
- **Actor** — viewing information related to their participation in productions;
- **ProductionStaff** — work with props, costumes, makeup and sets;
- **FinanceManager** — work with finances.

Access to features depends on the user's role.

## Test Accounts

The following test accounts are created to try out the role model:

| User | Email | Position | Role | Password |
|---|---|---|---|---|
| Actor | `actor@theatrehub.local` | actor | `Actor` | `123456` |
| Director | `general_director@theatrehub.local` | artistic director / theatre director | `GeneralDirector` | `123456` |
| Playwright | `playwright@theatrehub.local` | playwright | `Playwright` | `123456` |
| Assistant Director | `assistant_director@theatrehub.local` | assistant director | `AssistantDirector` | `123456` |
| Production Team | `production_staff@theatrehub.local` | costume designer | `ProductionStaff` | `123456` |
| Stage Director | `stage_director@theatrehub.local` | stage director | `StageDirector` | `123456` |
| System Administrator | `admin@theatrehub.local` | system administrator | `SystemAdmin` | `Admin123` |
| Finance Manager | `finance_manager@theatrehub.local` | finance manager | `FinanceManager` | `123456` |

> These accounts are intended for running locally and demonstrating the educational project. Change the passwords before any public deployment.

## Terms of Use

The system has a separate Terms of Use page.  
It describes:

- the purpose of TheatreHub;
- user roles;
- the types of data stored;
- the activity log;
- backups;
- user responsibilities;
- the educational nature of the project.

## Audience Section

At this stage TheatreHub is focused primarily on the internal management of the theatre.

A separate audience-facing section is planned for the future, allowing visitors to view public information about the theatre and its productions.

Planned audience features:

- a public list of productions;
- a page for each production;
- a production description;
- the premiere date;
- the duration;
- the cast;
- upcoming performances;
- information about the hall or venue;
- the ability to view role history;
- potentially, booking or buying tickets in the future.

The audience section will be separated from the internal administrative part of the system.  
Internal data, finances, tasks, the activity log and staff information will not be available to public users.

## Project Structure

Main parts of the project:

```text
Controllers/        MVC controllers
Models/             Main database models
ViewModels/         Models for presenting data in Views
Views/              Razor pages
Data/               ApplicationDbContext and database configuration
Services/           Notification, activity log and other logic services
Constants/          Roles, access policies and system constants
wwwroot/            CSS, JS and static files
```
