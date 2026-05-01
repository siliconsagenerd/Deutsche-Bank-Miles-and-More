# Firebase Test Setup Guide 🔥

Complete step-by-step guide to verify live sync works on your GitHub Pages deployment.

---

## 📋 Prerequisites

- ✅ GitHub account
- ✅ Firebase account (free tier)
- ✅ 2 browser windows/tabs for testing
- ✅ Project URL on GitHub Pages

---

## 🚀 Step 1: Create Firebase Project

### 1.1 Go to Firebase Console
- Visit: **https://console.firebase.google.com/**
- Click **"Create a New Project"**

### 1.2 Project Configuration
```
Project Name: db-scheduler-test (or your preferred name)
Analytics: You can disable it (not needed for this test)
```

### 1.3 Create project and wait for it to initialize
- Takes ~1 minute
- Click "Continue" when ready

---

## 🗄️ Step 2: Enable Realtime Database

### 2.1 Navigate to Realtime Database
1. In Firebase Console, go to **Build** → **Realtime Database**
2. Click **"Create Database"**

### 2.2 Database Configuration
```
Database Location: United States (default)
Security Rules: Start in Test Mode (for now)
```
⚠️ **Important:** We'll use Test Mode for testing ONLY. Set proper rules before production!

### 2.3 Copy Your Database URL
Once created, you'll see:
```
https://YOUR-PROJECT-ID.firebaseio.com
```
**Save this URL** - you'll need it next.

---

## 🔑 Step 3: Get Firebase Configuration

### 3.1 Go to Project Settings
1. Click the **⚙️ Settings icon** (top right)
2. Select **"Project settings"**

### 3.2 Copy Web App Configuration
Scroll down to **"Your apps"** section:
- If no apps yet, click **"</>"** to create a Web app
- App nickname: `db-scheduler`

### 3.3 You'll get JSON that looks like:
```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "your-project.firebaseapp.com",
  databaseURL: "https://your-project.firebaseio.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

**Save this entire config** - you'll paste it into your HTML file next.

---

## ⚙️ Step 4: Update Your HTML File

### 4.1 Open `db-scheduler.html` in your editor

### 4.2 Find the SYNC Configuration Block
Look for this section (usually near the top of the `<script>` section):
```javascript
const SYNC = {
  enabled: false,  // ← Change this to true
  firebaseConfig: {
    apiKey: "REPLACE_ME",
    authDomain: "REPLACE_ME",
    // ... other fields
  },
  roomId: "room-001"  // ← Users share this ID to collaborate
};
```

### 4.3 Replace with Your Firebase Config
Paste your Firebase config you saved from Step 3.3:
```javascript
const SYNC = {
  enabled: true,  // ← Enable sync
  firebaseConfig: {
    apiKey: "AIzaSyDx...",
    authDomain: "db-scheduler-test.firebaseapp.com",
    databaseURL: "https://db-scheduler-test.firebaseio.com",
    projectId: "db-scheduler-test",
    storageBucket: "db-scheduler-test.appspot.com",
    messagingSenderId: "123456789",
    appId: "1:123456789:web:abc123def456"
  },
  roomId: "test-room-001"
};
```

### 4.4 Save the file
```bash
Ctrl+S (or Cmd+S on Mac)
```

---

## 🧪 Step 5: Test Locally First

### 5.1 Run HTTP Server Locally
```bash
cd /path/to/Scheduling\ and\ all\ other\ bullshit\ code\ which\ required\ to\ run
python3 -m http.server 8001
```

### 5.2 Open Two Browser Windows
- **Window 1:** `http://localhost:8001/db-scheduler.html`
- **Window 2:** `http://localhost:8001/db-scheduler.html` (same tab in different window)

### 5.3 Test Live Sync
1. In **Window 1**: Add an appointment
   - Click an empty time slot
   - Fill in details
   - Click "Save"

2. **Window 2** should automatically update within 1-2 seconds

3. ✅ If you see the update appear → **Firebase is working!**
4. ❌ If nothing appears → Check browser console for errors (F12)

---

## 🌐 Step 6: Deploy to GitHub Pages

### 6.1 Create/Update GitHub Repository
```bash
git init
git add .
git commit -m "Add Firebase config and enable sync"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### 6.2 Enable GitHub Pages
1. Go to your repo on GitHub
2. **Settings** → **Pages**
3. Under "Source", select: **Branch: main, Folder: / (root)**
4. Click **Save**

### 6.3 Your Site Will Be Live At
```
https://YOUR_USERNAME.github.io/YOUR_REPO/
```

Wait 2-3 minutes for GitHub Pages to deploy.

---

## ✅ Step 7: Test Live Sync on GitHub Pages

### 7.1 Test with Same Room ID
1. Open your GitHub Pages URL in **Browser 1**
   ```
   https://YOUR_USERNAME.github.io/YOUR_REPO/db-scheduler.html
   ```

2. Open the **same URL** in **Browser 2** (or different device)
   - Both must have the same `roomId` in the config

3. **Add an appointment** in Browser 1
   - Within 1-2 seconds, you should see it appear in Browser 2

### 7.2 Test with Different Room IDs  (Optional)
To verify isolation:
- Change `roomId` to `"room-002"` in one browser
- Changes in `"room-001"` won't sync to `"room-002"`
- This ensures rooms don't interfere

---

## 🔍 Troubleshooting

### Issue: "Firebase is not defined"
**Solution:** Check that Firebase SDK is loaded correctly
```javascript
// Add this to your script tag if missing:
<script src="https://www.gstatic.com/firebasejs/10.7.0/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.0/firebase-database.js"></script>
```

### Issue: CORS or Permission Errors
**Solution:** Update Firebase Realtime Database Rules
1. Go to **Realtime Database** → **Rules**
2. Replace with:
```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```
⚠️ **Note:** This is for testing only! Before production, set proper authentication rules.

### Issue: Changes Don't Sync
**Checklist:**
- [ ] `SYNC.enabled` is set to `true`
- [ ] Firebase config values are correct (no typos)
- [ ] Both browsers have the same `roomId`
- [ ] Browser console shows no errors (F12)
- [ ] Database URL is correct (check Firebase console)

### Issue: Network Requests Blocked
**Solution:** Check browser security
1. Open **Browser DevTools** (F12)
2. Go to **Network** tab
3. Look for requests to `firebaseio.com`
4. If blocked, check firewall/proxy settings

---

## 📊 Firebase Realtime Database Structure

After you add appointments, your Firebase database will look like:
```
db-scheduler-test/
├── test-room-001/
│   ├── appointments/
│   │   ├── id-1/
│   │   │   ├── customer: "John Doe"
│   │   │   ├── day: "2024-05-08"
│   │   │   ├── startTime: "09:00"
│   │   │   └── endTime: "10:30"
│   │   └── id-2/
│   │       └── ...
│   └── timestamp: 1234567890
└── test-room-002/ (if you tested with another room)
```

You can view this in **Firebase Console** → **Realtime Database** → **Data** tab.

---

## 🔐 Security Checklist Before Production

- [ ] Set proper authentication rules (not Test Mode)
- [ ] Restrict write access by user ID
- [ ] Add rate limiting to prevent abuse
- [ ] Use `.read` and `.write` rules to control access
- [ ] Example secure rules:
```json
{
  "rules": {
    "$roomId": {
      ".read": "auth.uid !== null",
      ".write": "auth.uid !== null",
      "appointments": {
        ".indexOn": ["day"]
      }
    }
  }
}
```

---

## 📱 Sharing with Colleague

### To Have Live Sync with a Colleague:
1. Send them the GitHub Pages URL
2. Make sure you're both using the **same `roomId`**
3. Both open the page in your browser
4. Any changes one person makes will appear instantly for the other

**Example:**
- You: `https://YOUR_USERNAME.github.io/scheduler/db-scheduler.html`
- Colleague opens same URL
- You have `roomId: "team-db-freiburg"`
- Colleague also has `roomId: "team-db-freiburg"`
- ✅ Changes sync in real-time!

---

## 📈 Performance Notes

- ✅ Firebase free tier: **100 simultaneous connections**
- ✅ **No database size limit** on free tier (but limited operations)
- ✅ Real-time sync: **< 100ms latency** typically
- ⚠️ Each appointment save = 1 database write operation

---

## 🆘 Still Not Working?

1. **Check Browser Console** (F12 → Console tab)
   - Look for red error messages
   - Copy the exact error

2. **Check Firebase Logs**
   - Go to **Firebase Console** → **Realtime Database** → **Rules**
   - Look for any validation errors

3. **Verify Config**
   - Print config to console:
   ```javascript
   console.log(SYNC.firebaseConfig);
   ```
   - Compare with Firebase Project Settings

4. **Test Network Connection**
   - Make sure you can reach: `https://YOUR-PROJECT.firebaseio.com`
   - Try in browser address bar

---

## ✨ Next Steps

- ✅ Your live sync is now working!
- 📖 Read Firebase [Security Rules Documentation](https://firebase.google.com/docs/rules)
- 🔐 Implement proper authentication
- 📊 Track usage in Firebase Analytics
- 🚀 Scale to production

---

**Happy Scheduling! 📅**

Need help? Check Firebase documentation: https://firebase.google.com/docs/database

