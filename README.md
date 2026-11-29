# Screen Share Diagnostic PWA

A tiny installable PWA that tests `getDisplayMedia()` in a browser tab and as an installed app.

Files: `index.html`, `manifest.json`, `sw.js`, `icon-*.png`. No build step.

## Host it (pick one)

It must be served over **HTTPS** or from **localhost**, at the top level (not in an iframe).

1. **GitHub Pages**: push these files to a repo → Settings → Pages → deploy from the `main` branch, root folder. Open `https://<user>.github.io/<repo>/` on the phone.
2. **Netlify Drop**: drag the folder onto https://app.netlify.com/drop and open the URL it gives you.
3. **Local + USB (no public hosting)**:
   ```bash
   npx serve -l 8080 .
   adb reverse tcp:8080 tcp:8080
   ```
   Then open `http://localhost:8080` in Chrome on the phone. Chrome treats `localhost` as a secure context, so the service worker, install, and capture APIs all behave as they would on HTTPS.

## Test procedure

1. Open the URL in a normal Chrome tab. Note the verdict, then tap **Share screen** and **Camera (control)**.
2. Install it (**Install as app** button, or Chrome menu → Install app / Add to Home screen).
3. Launch it from the home screen icon. "Display mode" should now read `standalone`. Run the same tests.
4. Tap **Copy report** in both modes and compare.
5. Optional: connect via USB and use `chrome://inspect` on a desktop to watch the console.

Run the same steps in Chrome Canary and Samsung Internet if they matter to you.

## What the results mean

| Result | Meaning |
|---|---|
| `getDisplayMedia exposed: no` | The browser doesn't offer web screen capture at all. This is the expected result on Chrome for Android. |
| Exposed, but fails with `NotAllowedError` and no prompt appears | The method exists, but the platform or policy blocks it. |
| Prompt appears and the preview shows your screen | Works. Use **Record 5 s** to confirm frames are flowing. |
| Camera control fails too | Capture is broken more generally (permissions, insecure origin, or the page is in an iframe). |
