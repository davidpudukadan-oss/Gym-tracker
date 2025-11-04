# Gym Tracker PWA

A Progressive Web App (PWA) for tracking gym workouts, progress, and fitness journey.

## Features

- **Installable**: Install on your phone like a native app
- **Offline Support**: Works without internet connection
- **Track Workouts**: Log weights, reps, and sets for each exercise
- **Progress Charts**: Visualize your progress over time
- **Export Data**: Download your workout history as CSV
- **Daily Workout Plans**: Pre-configured workout routines for each day

## Installation Instructions

### On Android (Chrome/Edge)

1. Open Chrome or Edge browser on your Android phone
2. Navigate to the hosted URL where you've uploaded these files
3. Tap the menu button (three dots) in the top right
4. Select **"Add to Home screen"** or **"Install app"**
5. Confirm the installation
6. The app icon will appear on your home screen

### On iPhone/iPad (Safari)

1. Open Safari browser on your iPhone or iPad
2. Navigate to the hosted URL where you've uploaded these files
3. Tap the Share button (square with arrow pointing up)
4. Scroll down and tap **"Add to Home Screen"**
5. Name the app and tap **"Add"**
6. The app icon will appear on your home screen

### On Desktop (Chrome/Edge)

1. Open Chrome or Edge browser
2. Navigate to the hosted URL
3. Click the install icon in the address bar (computer with arrow)
4. Click **"Install"** in the popup
5. The app will open in its own window

## How to Deploy

To use this PWA, you need to host it on a web server with HTTPS. Here are some free options:

### Option 1: GitHub Pages

1. Create a new GitHub repository
2. Upload all files from the `GymTracker-PWA` folder
3. Go to Settings → Pages
4. Select the main branch as source
5. Your app will be available at `https://yourusername.github.io/repository-name/`

### Option 2: Netlify

1. Sign up at [netlify.com](https://www.netlify.com)
2. Drag and drop the `GymTracker-PWA` folder
3. Your app will be deployed instantly with a custom URL

### Option 3: Vercel

1. Sign up at [vercel.com](https://vercel.com)
2. Import the project or drag and drop the folder
3. Deploy with one click

## Files Included

- `index.html` - Main application file with PWA support
- `manifest.json` - PWA manifest for installation
- `sw.js` - Service worker for offline functionality
- `icons/icon-192.png` - App icon (192x192)
- `icons/icon-512.png` - App icon (512x512)
- `README.md` - This file

## Usage

1. Open the app
2. The current day's workout will be displayed automatically
3. Enter weight, reps, and sets for each exercise
4. Tap **"Save Progress"** to store your data
5. Use the menu (☰) to access other features:
   - View Progress: See all saved sessions
   - Show Chart: Visualize progress for specific exercises
   - Export CSV: Download your workout data
   - Help: View quick help guide

## Technical Details

- Works offline after first visit
- Data stored locally in browser (localStorage)
- No server or database required
- Responsive design for all screen sizes
- Haptic feedback on supported devices

## Browser Support

- Chrome/Edge (Android, Desktop)
- Safari (iOS, macOS)
- Firefox (limited PWA support)
- Samsung Internet

---

**Created for David** | "Consistency Builds Strength"
