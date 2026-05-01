# Deutsche Bank Scheduler

Single-file weekly scheduler for the browser.

## Run locally

From this folder:

```bash
python3 -m http.server 8001
```

Open:

```text
http://localhost:8001/db-scheduler.html
```

## Free live sharing with a colleague

The app is local by default. To make edits appear live for both of you, host the page on a free static site first (for example Netlify or GitHub Pages), then use a free Firebase Realtime Database project:

1. Create a Firebase project on the free tier.
2. Enable **Realtime Database**.
3. Copy the Firebase config values into `db-scheduler.html` inside the `SYNC.firebaseConfig` block.
4. Set `SYNC.enabled = true`.
5. Share the same `roomId` with your colleague so both browsers connect to the same live room.

When sync is enabled, every save is written to the shared Firebase room and the other browser updates automatically.

## Features

- Mon–Fri week view
- Create / edit / delete customer appointments
- LocalStorage persistence
- Optional realtime sync for live collaboration
- Freiburg KW19 seed schedule and top summary
- Week navigation

## Reset saved data

In the browser console:

```js
localStorage.removeItem('db_appts_v4'); location.reload();
```
