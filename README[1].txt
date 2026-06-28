FINGERPRINT — Competency Instrument
Created by SinglePoint Analytics, LLC. (c) 2026.

WHAT'S HERE
  index.html ................ the app (open directly, or host it)
  manifest.webmanifest ...... makes it installable as an app
  sw.js ..................... offline / installable support
  icon-*.png, favicon.svg ... app icons
  fingerprint-logo.svg ...... the mark, for reuse
  fingerprint-lockup.svg .... full logo lockup

USE IT NOW (no install)
  Double-click index.html. Works fully offline as a single page.

MAKE IT A REAL, INSTALLABLE APP (3 options)
  1) GitHub Pages: create a repo, upload ALL these files to the root,
     enable Pages on the main branch. Visit the URL on phone or desktop ->
     browser shows "Install" / "Add to Home Screen". Icon = the Fingerprint mark.
  2) Netlify: drag this whole folder onto app.netlify.com/drop. Instant URL.
  3) Any web host: upload the folder; serve over HTTPS.

  Keep all files together in one folder — the manifest and icons are
  referenced by relative path.
