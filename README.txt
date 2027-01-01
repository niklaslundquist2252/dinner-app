DINNER 2.0 - HOSTING YOUR OWN COPY
==================================

Files
- index.html           the app
- manifest.webmanifest app name, colours and icons
- sw.js                lets the app open without a connection once visited
- icon-180/192/512.png the app icon

Easiest: Netlify Drop (free, about 2 minutes)
1. Unzip this folder on your computer.
2. Go to app.netlify.com/drop and drag the whole folder onto the page.
3. Netlify gives you a web address. Open it in Safari on your iPhone.

Alternative: GitHub Pages
1. Create a new public repository on github.com and upload all the files.
2. Settings > Pages > Deploy from branch (main, root).
3. Open the address GitHub shows you in Safari.

Add to your iPhone home screen
1. Open your address in Safari.
2. Tap the Share button, then "Add to Home Screen", then "Add".

Good to know
- Your stars, cooked marks, swaps and saved recipes stay in the browser on that
  device. They do not sync between phone and computer.
- Open it from the home-screen icon from now on. Safari and the home-screen app
  keep separate storage on iPhone.
- If you change anything later, upload the new files and raise the number in
  sw.js (V='dinner-2-v1' to 'dinner-2-v2') so phones pick up the update.
