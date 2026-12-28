OPENING TRAINER: PHONE APP PACKAGE
==================================

This folder is a complete, self-contained web app. Put it on a web address
(a free one is fine), then install it on your phone's home screen. It works
offline, with its own icon and no browser bar.

WHAT'S IN THE FOLDER
  index.html            the whole app (chess library included)
  manifest.webmanifest  tells the phone it is an installable app
  sw.js                 makes it work offline
  icons/                the app icon in the sizes phones need
  .nojekyll             stops GitHub Pages from reprocessing the files

WILL USERS' PROGRESS BE SAVED?  Yes.
  Progress (levels, streak, solved puzzles, appearance choices) is saved by the
  app inside each person's own browser, on their own device. Nothing is stored
  on GitHub Pages or any server, and nobody can see anyone else's progress.
  That is why a plain GitHub Pages site is enough. You do not need a native
  app to save progress.

  A few honest limits, because saving happens on the device:
    - It is per device and per browser. Progress on a phone does not appear on a
      laptop automatically. Use "Back up or restore" (Train tab, near the
      bottom) to copy it across.
    - Clearing the browser's site data deletes it. Keep a backup code.
    - On iPhone, a site opened in Safari can have its data cleared after about
      a week of not being used. Installing it with "Add to Home Screen" avoids
      that, and the home-screen app keeps its own separate storage (so progress
      made in Safari does not carry over; use a backup code to move it).
    - If you host several projects on one github.io address, they share the same
      browser storage area. This app uses its own unique key, so it will not
      clash with them.

STEP 1: PUT IT ON A WEB ADDRESS (pick one, all are free)

  GitHub Pages
    1. Create a new public repository and upload every file in this folder
       (keep the icons folder and the file names exactly as they are).
    2. In the repository go to Settings, then Pages. Under "Build and deployment"
       choose "Deploy from a branch", pick the main branch and the / (root)
       folder, then Save.
    3. After a minute your site is live at
       https://YOUR-NAME.github.io/REPOSITORY-NAME/

  Or: Netlify Drop (quickest)
    Go to https://app.netlify.com/drop and drag this whole folder onto the page.

  Or: Cloudflare Pages
    Upload the folder and use the https address it gives you.

  Notes:
    - It must be an https address. Opening index.html straight from your phone's
      files works as a normal page, but it cannot be installed or work offline.

STEP 2: INSTALL IT ON A PHONE

  iPhone / iPad (use Safari)
    Open the address, tap Share, then "Add to Home Screen", then "Add".

  Android (use Chrome)
    Open the address, tap the menu (three dots), then "Install app" or
    "Add to Home screen".

OTHER THINGS TO KNOW
  - This app was vibe coded with Claude, an AI assistant. It may contain errors
    and is not the best quality. The app says so on its Train page.
  - The "Ask Claude" buttons only work when the app is opened inside Claude.
    Everywhere else the built-in notes are used instead.
  - Fonts load from Google Fonts when online. Offline, the phone's own fonts are
    used and everything else is unchanged.
  - To update the app later, replace the files and change CACHE="opening-trainer-v3"
    in sw.js to a new name (for example v4) so phones fetch the new version.
    People's saved progress is kept when you update.

WANT A REAL APP-STORE APP?
  You can wrap this folder with PWABuilder (pwabuilder.com) or Capacitor to make
  an Android or iOS package. The stores need a developer account (Apple about
  $99 a year, Google Play a one-off $25). It is not needed to save progress, so
  most people just use the home-screen install above.
