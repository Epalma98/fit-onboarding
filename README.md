# Fit Team Onboarding (React + Vite)

## Run it
1. Install Node.js 18 or newer (https://nodejs.org).
2. In this folder run:
   ```
   npm install
   npm run dev
   ```
3. Open the address it prints (usually http://localhost:5173).

Build for hosting: `npm run build` (output goes in `dist/`).

## Try the views
A small "Demo user" switcher (bottom-right) lets you flip between the Manager and two employees.
- **Manager:** Employee Progress, Edit Onboarding, Preview Employee View.
- **Employees:** assign them a position under Employee Progress first, then switch to them.

## Where things are
- `src/api.js` – **the data layer**. This demo saves to the browser's localStorage, so data is NOT shared between people or computers.
- `src/data.js` – the 9 positions, default onboarding plan, helpers.
- `src/App.jsx` – state, routing, layout.
- `src/components/Sidebar.jsx`, `Video.jsx` – sidebar (search, progress, circles) and video player.
- `src/pages/Employee.jsx` – section, recap, quiz, notes pages.
- `src/pages/Manager.jsx` – employee progress table and the onboarding editor.
- `src/pages/Profile.jsx` – profile page.
- `src/styles.css` – all styling (colors: white, black, #2F4C5B).

## Going live for your team
Every function in `src/api.js` needs a real backend (Firebase, Supabase, or your own API), plus a real sign-in that returns `{ id, name, isManager }` from `getUser()`. Keep the function names and return shapes and nothing else has to change. Remove the "Demo user" box in `App.jsx` when you do. Then host `dist/` (Netlify, Vercel, etc.).

## Videos
In Edit Onboarding, paste a direct video file URL (.mp4/.webm) or a YouTube, Vimeo or Loom link.
This demo has no file uploads, so host your videos somewhere first.

## PDF / bookmarks
"Save as PDF" opens the browser's print dialog (choose Save as PDF); it prints every section plus the person's notes. Each section has its own address (e.g. `#d1s2`), so it can be bookmarked.
