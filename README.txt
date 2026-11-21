CAPY MATH: install as an app on Android
=======================================

Android installs apps only from an https:// address, so put these files
on a free host once. GitHub Pages works well (best done on a computer):

1. Sign in at github.com (a free account is fine).
2. Click "+" (top right) > New repository. Name: capy-math. Public. Create.
3. On the new repo page click "uploading an existing file", drag in ALL the
   files from this folder (not the folder itself), click "Commit changes".
4. Settings > Pages > Source: "Deploy from a branch" > Branch: main, / (root) > Save.
5. After 1-2 minutes the app is at:  https://YOUR-GITHUB-NAME.github.io/capy-math/

On the phone: open that address in Chrome and tap the purple "Install" button
in the app (or Chrome menu > "Add to Home screen" / "Install app").
After that it opens from its own icon and works without internet.

Updating later: upload the new index.html to the same repo. The installed
app picks it up in the background and shows it on the next launch.

Files
  index.html              the app (also works on its own if opened as a file)
  manifest.webmanifest    app name, colours, icons
  sw.js                   offline support
  icon-*.png, apple-touch-icon.png   app icons
