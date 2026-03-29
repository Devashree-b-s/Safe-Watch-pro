# SafeWatch Pro — Demo Setup Guide

## Folder Structure
```
safewatch-pro/
│
├── dashboard/
│   └── index.html        ← Open this on the JUDGE'S laptop (the main dashboard)
│
├── chip-simulator/
│   └── index.html        ← Open this on each TEAMMATE'S PHONE (fake chip)
│
└── README.md             ← This file
```

---

## Step 1 — Set Up Firebase (5 minutes, FREE)

1. Go to https://firebase.google.com
2. Click "Get Started" → "Create a Project" → name it "safewatch-pro"
3. Turn OFF Google Analytics → Click "Create Project"
4. On the left click "Realtime Database" → "Create Database"
5. Choose "Singapore" region → Select "Start in TEST mode" → Enable
6. Go to Project Settings (gear icon) → "Your apps" → click "</>  Web"
7. Register app → copy the firebaseConfig object shown

---

## Step 2 — Paste Firebase Config

Open BOTH files and replace this section with your config:

```javascript
const firebaseConfig = {
  apiKey: "PASTE_YOUR_API_KEY",
  authDomain: "PASTE_YOUR_AUTH_DOMAIN",
  databaseURL: "PASTE_YOUR_DATABASE_URL",
  projectId: "PASTE_YOUR_PROJECT_ID",
};
```

Paste the SAME config in:
- dashboard/index.html
- chip-simulator/index.html

---

## Step 3 — Run the Demo

### On Judge's Laptop:
- Open dashboard/index.html in Chrome
- You will see "Waiting for chips..." — that's correct!

### On Each Teammate's Phone:
- Open chip-simulator/index.html in phone browser
- OR host it free on https://netlify.com and open the link
- Enter your name, role, zone
- Pick a scenario (Safe / Warning / DANGER)
- Hit START CHIP

### What happens:
- Within 2 seconds, the worker appears on the dashboard
- Their dot shows up on the map
- Sensor cards update live every second
- If scenario is DANGER → red alert fires automatically
- Hit SOS button on phone → dashboard flashes 🚨

---

## How to Host for Free (so phones can open it)

### Option A — Netlify (easiest, 2 minutes)
1. Go to https://netlify.com → Sign up free
2. Drag the entire safewatch-pro folder onto the Netlify dashboard
3. You get a link like: https://safewatch-pro-abc123.netlify.app
4. Share dashboard link with judges
5. Share chip-simulator link with teammates on their phones

### Option B — VS Code Live Share
- Install VS Code + Live Server extension
- Right click index.html → Open with Live Server
- Share the local IP with teammates on same WiFi

---

## Demo Script for Judges

1. Show dashboard on big screen — "This is our supervisor dashboard"
2. Teammate opens chip-simulator on phone → worker appears live
3. Switch scenario to DANGER → red alert fires
4. Show GPS dot moving on map
5. Hit SOS button → 🚨 banner appears
6. Say: "The chip works even without internet — it falls back to
   Bluetooth mesh, then LoRa radio. The worker never has to do anything."

---

## Software Used

| Tool | Purpose | Cost |
|------|---------|------|
| HTML + CSS + JS | Dashboard & chip simulator | Free |
| Firebase Realtime DB | Live database (WebSocket) | Free |
| Netlify | Hosting both pages | Free |
| Google Fonts | Typography | Free |

Total cost: Rs. 0 for the demo!
