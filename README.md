# Join

Join ist ein Kanban-Board zur Aufgabenverwaltung. Aufgaben lassen sich anlegen, Personen zuweisen und per Drag-and-drop durch die Spalten **To do**, **In progress**, **Await feedback** und **Done** schieben.

Das Projekt ist eine Gruppenarbeit aus dem Web-Development-Bootcamp der Developer Akademie. Es ist als Lernprojekt gedacht und nicht für den produktiven Einsatz ausgelegt.

## Funktionen

- **Anmeldung:** Registrierung, Login und Gast-Login. Passwörter werden im Browser mit PBKDF2 gehasht, die Sitzung liegt im `localStorage`.
- **Summary:** Dashboard mit Kennzahlen (offene und erledigte Aufgaben, Aufgaben in Bearbeitung, Await feedback, nächste Deadline) und persönlicher Begrüßung.
- **Board:** Kanban-Board mit Suche, Task-Karten, Detailansicht, Bearbeitung und Drag-and-drop zwischen den Spalten.
- **Add Task:** Neue Aufgabe mit Titel, Beschreibung, Fälligkeitsdatum, Priorität, Kategorie, zugewiesenen Kontakten und Subtasks.
- **Contacts:** Kontakte anlegen, bearbeiten und löschen, alphabetisch gruppiert, mit Zuweisung zu Aufgaben.
- **Help:** Kurzanleitung zur Bedienung.
- **Layout:** Sidebar-Navigation, mobile Ansicht und Hinweis bei Querformat auf dem Smartphone.

## Technologien

- HTML, CSS und Vanilla JavaScript
- [Firebase Realtime Database](https://firebase.google.com/docs/database) für Aufgaben und Kontakte
- [Flatpickr](https://flatpickr.js.org/) für die Datumsauswahl
- JSDoc zur Code-Dokumentation (`jsdoc`, `clean-jsdoc-theme`)

## Projektstruktur

```text
index.html          Login und Registrierung
summary/            Dashboard
board/              Kanban-Board, Drag-and-drop, Task-Details
addTask/            Aufgabe anlegen
contacts/           Kontaktverwaltung
help/               Hilfe
scripts/            Auth, Templates, Firebase-Zugriff
styles/             gemeinsame Styles
assets/             Logos, Icons, Schrift
```

## Lokal starten

Es ist kein Build-Schritt nötig.

1. Repository klonen:

```bash
git clone https://github.com/t4nell/Join-455.git
cd Join-455
```

2. `index.html` im Browser öffnen.

Aufgaben und Kontakte werden über die Firebase Realtime Database geladen. Dafür braucht der Browser eine Internetverbindung. Ohne Konto geht der Einstieg über **Guest Log in**; der Gastmodus hat eingeschränkte Funktionen.

Optional lässt sich die JSDoc-Dokumentation erzeugen:

```bash
npm install
npx jsdoc -c jsdoc.json
```

## Team

- Michel Korfmacher ([t4nell](https://github.com/t4nell))
- Nawied Syed
- Filzteppich
- Vitali Banmann ([VitaliBanmann](https://github.com/VitaliBanmann))

Dieses Repository ist ein Fork von [VitaliBanmann/Join-Projektmanagment](https://github.com/VitaliBanmann/Join-Projektmanagment).
