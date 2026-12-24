# Self Attendance (Frontend)

A free, period-wise attendance tracker for college students, with a planner that tells you how many classes you can miss before falling below your target (75% by default).

**Live site:** https://prajwal250.github.io/Self_Track_Attendance/
**Backend:** `Self_Attendance_Backend` (Node.js, Express, Firebase)

## Features

- **Guest mode:** works without an account. Data is saved automatically in the browser.
- **Google sign-in:** syncs timetables across devices, and offers to copy guest timetables into the account.
- **Themes:** up to 12 separate timetables (for example, one per semester). Add, switch, rename and delete them.
- **Weekly timetable:** up to 24 periods a day, with a reusable "latest timetable" that can be copied and pasted.
- **Marking:** Present, Absent or Class Cancelled, plus filling many periods with one subject.
- **Attendance statistics:** per-subject figures, date-range filtering and a custom target.
- **Standalone 75% calculator:** enter classes attended, classes held and the required percentage.
- **Deleted dates:** view and restore them.
- **Period timings and notes:** store class hours and date-wise notes for each theme.
- **Backup:** download a theme as JSON and load it again later.
- **Sample week:** try the app with demo data.

## How attendance is calculated

`Attendance % = Present / (Present + Absent) × 100`

Cancelled and unmarked classes are not counted. With `p` classes present, `t` classes counted and target `r`:

- If at or above target, classes you can miss = `floor(100p / r) - t`
- If below target (and `r < 100`), classes to attend in a row = `ceil((r·t - 100p) / (100 - r))`

## Tech stack

HTML, CSS and vanilla JavaScript with no build step. Firebase Authentication (compat SDK 10.11.0, loaded from Google's CDN), `localStorage` for guests, and GitHub Pages for hosting.

## Project structure

| File | Purpose |
|---|---|
| `index.html` | Page layout, FAQ, privacy notice and SEO metadata |
| `Self_Attendance_Design.css` | Styling |
| `Self_Attendance_Working.js` | Configuration, storage layer, timetable logic, statistics and sign-in |
| `Self_Attendance_Logo_Icon.png` | App icon |
| `Self_Attendance_Share.png` | Social sharing image |
| `Creator_Photo.jpg` | Creator photo |
| `sitemap.xml` | Search engine sitemap |

## Architecture

The same app logic talks to one of two stores with matching methods:

- **Local store:** reads and writes the `sa_guest_v1` key in `localStorage`.
- **Cloud store:** calls the backend with the user's Firebase ID token.

Guest changes are auto-saved. Signed-in users see "Unsaved changes" and save with **Save Data**.

## Run locally

```bash
git clone https://github.com/prajwal250/Self_Track_Attendance.git
cd Self_Track_Attendance
npx serve -l 5500
```

Open http://localhost:5500. Guest mode needs no backend. On `localhost` or `127.0.0.1` the app calls the API at `http://localhost:3000`, so start the backend to test sync.

To use your own services, edit `window.SA_CONFIG` at the top of `Self_Attendance_Working.js` (`API_URL` and the Firebase web config), and add your domain to Firebase Authentication's authorised domains.

## Privacy

Guest data stays in the browser, so clearing browser data removes it. Signing in stores your name, email, profile picture, account ID, timetable data and last visit time in Cloud Firestore. See the Privacy section in the app.

## Limitations

- Google sign-in does not work inside in-app browsers. Use Chrome or Safari.
- The first request to a sleeping server can take up to a minute.
- Not affiliated with any college, and not an official attendance record.

## Author and license

**Prajwal Das**, B.Tech CSE · [LinkedIn](https://www.linkedin.com/in/prajwal250/)

Released under the [MIT License](LICENSE).
