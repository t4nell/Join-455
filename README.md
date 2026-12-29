# Join

Join is a Kanban board for task management. Tasks can be created, assigned to contacts, and moved via drag and drop through the **To do**, **In progress**, **Await feedback**, and **Done** columns.

The project was created as a group assignment during the Developer Akademie web development bootcamp. It is intended as a learning project and is not designed for production use.

## Features

- **Authentication:** Registration, login, and guest login. Passwords are hashed in the browser with PBKDF2, while the session is stored in `localStorage`.
- **Summary:** Dashboard with key figures for open and completed tasks, tasks in progress, tasks awaiting feedback, and the next deadline, as well as a personal greeting.
- **Board:** Kanban board with search, task cards, a detailed view, editing, and drag and drop between columns.
- **Add Task:** Create tasks with a title, description, due date, priority, category, assigned contacts, and subtasks.
- **Contacts:** Create, edit, and delete contacts, group them alphabetically, and assign them to tasks.
- **Help:** A short guide explaining how to use the application.
- **Layout:** Sidebar navigation, a mobile view, and a landscape-orientation notice on smartphones.

## Technologies

- HTML, CSS, and vanilla JavaScript
- [Firebase Realtime Database](https://firebase.google.com/docs/database) for tasks and contacts
- [Flatpickr](https://flatpickr.js.org/) for date selection
- JSDoc for code documentation (`jsdoc`, `clean-jsdoc-theme`)

## Project Structure

```text
index.html          Login and registration
summary/            Dashboard
board/              Kanban board, drag and drop, task details
addTask/            Task creation
contacts/           Contact management
help/               Help
scripts/            Authentication, templates, Firebase access
styles/             Shared styles
assets/             Logos, icons, and fonts
```

## Run Locally

No build step is required.

1. Clone the repository:

```bash
git clone https://github.com/t4nell/Join-455.git
cd Join-455
```

2. Open `index.html` in a browser.

Tasks and contacts are loaded from the Firebase Realtime Database, so an internet connection is required. You can use **Guest Log in** without an account; guest mode provides limited functionality.

Optionally, generate the JSDoc documentation:

```bash
npm install
npx jsdoc -c jsdoc.json
```

## Team

- Michel Korfmacher ([t4nell](https://github.com/t4nell))
- Nawied Syed
- Filzteppich
- Vitali Banmann ([VitaliBanmann](https://github.com/VitaliBanmann))

This repository is a fork of [VitaliBanmann/Join-Projektmanagment](https://github.com/VitaliBanmann/Join-Projektmanagment).
