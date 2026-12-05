# Mom That Reads — PWA package

## Upload to GitHub
Upload all files in this folder to the root of the repository. Keep these names:
- `index.html`
- `manifest.json`
- `service-worker.js`
- `icon-192.png`
- `icon-512.png`

## Deploy
Deploy the repository with Cloudflare Pages, or copy the files into the static assets folder used by your existing Cloudflare Worker. The site must be served over HTTPS.

## Access password
The shared access password is set in `index.html` in the `ACCESS_PASSWORD` constant. Change it there if needed.

**Security note:** This is a client-side convenience gate. Because the password is included in browser-delivered code, it can be discovered by a technically skilled visitor. Do not use it as secure purchaser verification or to protect sensitive data.

## Install
- Android: open the website in Chrome, then use the browser menu → Install app / Add to Home screen.
- iPhone/iPad: open in Safari → Share → Add to Home Screen.

The app's existing local data remains stored in the browser on each device. Google sign-in and cross-device cloud sync still need their separate frontend/backend integration and end-to-end testing; this PWA package does not claim to complete that sync.
