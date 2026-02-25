# AGENTS.md

## Cursor Cloud specific instructions

This is a simple wedding website (vanilla HTML/CSS/JS) served by an Express.js static file server. No build step, no database, no bundler.

### Running the app

- `npm start` starts the server on port 3000 (or `node server.js`)
- Open `http://localhost:3000/login.html`, password is `getbraude`
- After login, session is stored in `localStorage` — all pages check it client-side

### Testing

- `npx jest --passWithNoTests` — Jest is installed but no test files currently exist
- No linter is configured in the project

### Notes

- `node_modules/` may contain extra packages (`bcryptjs`, `jsonwebtoken`, `cors`, `dotenv`, `body-parser`) not declared in `package.json` — these are unused remnants and safe to ignore
- The OpenWeatherMap widget in `rsvp.html` uses a placeholder API key and won't render real data
- External RSVP link in `rsvp.html` is a placeholder URL
