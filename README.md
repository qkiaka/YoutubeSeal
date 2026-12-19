# YoutubeSeal

**Turn time away from YouTube into a world that grows with you.**

YoutubeSeal is a Chrome extension and web dashboard built around a simple idea: when you choose to seal YouTube, you make time for something else. Your sealing sessions are recorded in your account, and your planet represents the progress you build over time.

The project is evolving from a simple YouTube-blocking extension into a planet-growth experience with personal progress tracking and, later, social features.

## How it works

1. **Create an account** in the YoutubeSeal extension.
2. **Start a sealing session** from the extension when you want to take a break from YouTube.
3. **Your session is synced** to the Planetube database when you are signed in.
4. **Open the web dashboard** to view your planet and sealing history. A new account unlocks the dashboard after its first real sealing session has been recorded.

The extension and dashboard use the same account, so they can work with the same profile, planet, and session data.

## What's in the project

### Chrome extension

- Starts and manages YouTube sealing sessions.
- Applies the extension's YouTube access restriction while a seal is active.
- Supports account sign-in and session synchronization with Planetube.
- Includes a developer-only Cheat Mode for authorized testing. Test sessions are marked separately and do not count as a user's first real session for dashboard unlocking.

### Web dashboard

- Account sign-in using the same credentials as the extension.
- A first-session welcome screen for users who have not started a real seal yet.
- A planet overview with level and growth-point fields.
- Sealing-session history, including clearly marked test records.
- A planet-themed interface that changes its visual atmosphere by planet stage.

### Database

The project uses Supabase (the **Planetube** project, hosted in Tokyo) for account-related application data.

Current tables include:

- `ys_profiles` — user profile information.
- `ys_seal_sessions` — real and test sealing-session records.
- `ys_planets` — each user's planet level and growth points.
- `ys_test_admins` — accounts authorized to use developer testing features.

Row Level Security (RLS) is used to restrict account data to the signed-in user. The browser-facing app uses the Supabase publishable key; never put a service-role or secret key in extension or website code.

## Project structure

```
.
├── background.js       # Extension background logic and session handling
├── popup.html          # Extension popup interface
├── popup.js
├── options.html        # Extension settings, account access, and developer tools
├── options.js
├── blocked.html        # YouTube restriction page
├── blocked.js
├── style.css           # Extension styles
├── planet-theme.js     # Shared planet-stage theme logic
├── manifest.json       # Chrome Extension Manifest V3 configuration
└── dashboard/
    ├── index.html      # Web dashboard structure
    ├── app.js          # Dashboard authentication and data loading
    ├── style.css       # Dashboard styles
    └── README.txt      # Local dashboard setup notes
```

## Run the Chrome extension locally

1. Clone or download this repository.
2. Open Chrome and visit `chrome://extensions`.
3. Turn on **Developer mode**.
4. Select **Load unpacked**.
5. Choose the repository folder containing `manifest.json`.
6. Open the YoutubeSeal extension and sign in or create an account.

Keep the extension folder in a location where it will not be moved or deleted. After pulling new changes, use the Reload button on the extension's card in `chrome://extensions`.

## Run the dashboard locally

The dashboard is a static web app.

1. Open the `dashboard/` folder in a code editor.
2. Serve that folder with a local development server (for example, VS Code Live Server).
3. Open the local URL provided by the server.
4. Sign in with the same account used in the extension.
5. After starting a real sealing session in the extension, return to the dashboard and refresh its data.

Avoid opening `dashboard/index.html` directly with a `file://` URL; use a local web server instead. See [dashboard/README.txt](dashboard/README.txt) for the short local setup guide.

## Current development status

This repository is an active prototype, not a finished public product.

- **Implemented:** extension-based sealing sessions, Supabase account/session sync, personal dashboard, planet level/growth-point display, and first-real-session dashboard unlocking.
- **Testing support:** an account allowlist controls access to Developer Cheat Mode. Test records are labelled and kept distinct from real sessions.
- **Still in development:** automatic growth-point rewards and the complete progression rules, the full set of planet evolutions and effects, and the friends/social system.

At present, the dashboard can display planet growth points and level, but normal completed sealing sessions do **not yet automatically award growth points**. Do not assume that the full progression or friends system is finished.

## Important limitations

YoutubeSeal is intended to help users make intentional choices about their YouTube use. A Chrome extension is not an unbreakable restriction: someone with access to the browser can disable or remove it. The project should not be treated as a security or parental-control system.

## Contributing

The project is under active development. Before changing database behavior, check the Supabase schema and Row Level Security policies as well as the extension and dashboard code, so both parts continue to use the same data model.
