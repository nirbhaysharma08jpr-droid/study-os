STUDY OS — Android home-screen install project

WHAT THIS IS
A small installable web app (PWA). It has a responsive dark glass-inspired interface, task list, subject progress, daily routine, focus timer, habit checklist, water log and notes. Data is stored in this browser on this device using localStorage.

IMPORTANT
This project is not hosted on the internet yet. To install it from Chrome as an app, it must be served from an HTTPS website (or localhost for development). Opening index.html as a local file is not enough for PWA installation.

EASIEST PUBLISHING ROUTE: GitHub Pages
1. On a computer, create/sign in to GitHub.
2. Create a new public repository named study-os.
3. Upload index.html, manifest.webmanifest, sw.js and icon.svg to the repository root.
4. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
5. Wait for GitHub Pages to publish the site. It will show a URL similar to https://YOUR-USERNAME.github.io/study-os/
6. Open that URL in Chrome on Android.
7. Tap the three-dot menu. Choose "Install app" or "Add to Home screen" (wording may vary).
8. Confirm. STUDY OS will appear on your home screen.

NOTES
- Keep all four files together in the same folder on the website.
- The app's task/progress data is saved in that browser's local storage. Clearing browser data can erase it.
- Browser notification support varies. This starter does not schedule background reminders.
- The exam date is a placeholder and should be checked against the official date sheet.
- This project is a starter app, not a Play Store-published APK.
