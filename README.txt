PIXELS V21 — CLOSED-APP REMINDERS (single Pixel)

1. Back up Pixels. Upload index.html and sw.js from github-pages/ to the same GitHub Pages repository, replacing the old files. Existing manifest and icons stay in place.
2. Deploy reminder-server/ to an always-running Node.js 22+ host with HTTPS and a persistent writable disk. Run npm install, then npm start. Use one instance; sleeping hosts cannot send on time. Do not put secrets in your GitHub Pages files.
3. Set these server environment variables before starting:
   APP_ORIGIN: Your Pages origin only, e.g. https://username.github.io (no repository path or trailing slash).
   SETUP_CODE: A strong randomly generated password of 20 or more characters. This protects your one-device schedule; do not share it.
   VAPID_PUBLIC and VAPID_PRIVATE: Run npx web-push generate-vapid-keys after npm install and copy the matching generated keys. Keep the private key secret and retain the same pair between updates.
   VAPID_CONTACT: A contact URI, e.g. mailto:you@example.com (use your own address).
   STATE_FILE: A JSON file path on your persistent disk, e.g. /data/pixels.json. The containing folder must already exist and be writable.
   PORT: Use the port provided by your host; defaults to 3000.
4. Open Pixels after the Pages update. Go to Save > Phone notifications, enter the HTTPS server URL, setup code and time, tap Enable or update and allow notifications. Tap Send test, then test a scheduled reminder with the app closed.
5. To change the time, enter the server and setup code again and tap Enable or update. Turn off deletes the schedule from the server. If you change server keys, remove the old push subscription in Chrome site settings only after backing up your tracker data.

The server stores one push subscription, time, time zone and last delivery date. It does not get tracker names, completion, ratings or notes. Enabling on another device replaces the previous schedule. The setup code is stored locally so Test and Turn off can work without retyping it. Delivery needs internet and can be delayed. No host is provisioned by this package.
