MY LIFE TRACKER - WEB APP / PWA

This folder is ready to publish as a static website. Upload the CONTENTS of this folder
(index.html, manifest.webmanifest, sw.js, and icons/) to the ROOT of a GitHub repository.

After GitHub Pages publishes it over HTTPS, open the site in Chrome on Android and use
the browser menu > Install app (or Add to Home screen).

The tracker stores checkmarks in this browser's localStorage. Data is local to this browser
and device; it does not automatically sync between devices. The service worker caches the
app files so it can open offline after the first successful visit.
