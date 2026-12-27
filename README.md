# MIT EventHub V2 – College Event Management System

A browser-based college event management demo.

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
- Changes are committed to IndexedDB before the interface reports a successful save.
- Data remains available after refreshing or reopening the site in the same browser profile.
- This is client-side storage, not a hosted/server database. Data is not automatically shared between devices or different browsers. A real multi-user deployment needs a backend database and server-side authentication.
- Existing legacy `localStorage` data is migrated into IndexedDB when the database is first initialized.

## Demo security note
The admin credentials are hard-coded for demonstration only. Do not use this authentication approach for a public production website.
