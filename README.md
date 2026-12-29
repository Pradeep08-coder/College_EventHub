# MIT EventHub V2 – College Event Management System

A responsive browser-based college event management demo built with HTML, CSS and vanilla JavaScript.

## Project files
- `index.html` – page structure and forms
- `style.css` – layout, colors, responsive styling
- `script.js` – application logic and browser-side data handling

## Run the project
1. Keep all three files in the same folder.
2. Open `index.html` in a modern browser, or use VS Code Live Server.
3. Use the demo admin credentials shown on the Admin Login page (`admin` / `admin123`).

## Database and persistence
- Events, registrations, and gallery photos are stored in the browser's IndexedDB database (`mit_eventhub_db`).
- Sample events automatically receive upcoming dates when their previous sample dates have passed.
- Students can search and filter events by category, register with seat and duplicate-registration checks, and print a digital registration pass.
- The registration pass displays a unique registration ID; this frontend demo does not implement a scannable QR code.
- Changes are committed to IndexedDB before the interface reports a successful save.
- Data remains available after refreshing or reopening the site in the same browser profile.
- This is client-side storage, not a hosted/server database. Data is not automatically shared between devices or different browsers. A real multi-user deployment needs a backend database and server-side authentication.
- Existing legacy `localStorage` data is migrated into IndexedDB when the database is first initialized.

## Demo security note
Student login is a frontend demonstration and accepts any valid email with a password of at least four characters. The admin credentials are hard-coded for demonstration only. These checks are not secure authentication. Do not use this authentication approach for a public production website; use server-side authentication, authorization and a hosted database before public deployment.
