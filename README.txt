BOOP! PWA - Getting Started

1. Unzip this package.
2. For a public installable app, upload ALL files inside this folder to a HTTPS web host (for example GitHub Pages). Keep index.html and the other files together.
3. Open the published HTTPS URL in Edge or Chrome and select Install app from the browser menu.
4. After your first online visit, the service worker caches the game for offline play.

Local testing (optional): Open a terminal inside this folder and run: python -m http.server 8000
Then visit http://localhost:8000 in a browser. Double-clicking index.html will play the game, but PWA installation and service worker caching need localhost or HTTPS.

Note: Existing boop progress from an older file:// HTML game will not automatically transfer to the hosted PWA, because browser storage is separate per origin.
