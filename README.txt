GIVEAWAY SCOUT — ANDROID PHONE SETUP

WHAT THIS APP DOES
- Ranks giveaways you manually add by the entrant count you enter (fewest first).
- Lets you open a Whatnot show from its link.
- Lets you update entrant counts as they change.
- Tracks whether you manually entered, and records wins/losses.
- Creates varied thank-you messages after a win.
- Lets you set a reminder and requests Android phone notifications.
- Saves your tracker in the browser on that phone.

IMPORTANT LIMITATIONS
- This is a companion tracker, not a Whatnot integration.
- It does not scan Whatnot, detect giveaways, read entrant counts, or join shows automatically.
- You add the show and entrant count yourself, open the live, and tap Enter Giveaway yourself in Whatnot.
- Reminders are browser timers, not server push notifications. Keep the app open for the most reliable timing. Android may pause the app in the background, so an alert can be late or missed if the app is suspended or closed.
- The app cannot alert you that a giveaway has started because it has no live Whatnot feed.

INSTALL IT ON ANDROID (FREE)
You only need to publish these static files once. The app itself runs on your phone.

1. Download and unzip giveaway-scout-phone-app.zip.
2. Sign in to GitHub and create a new PUBLIC repository named giveaway-scout.
3. Open the repository. Choose Add file → Upload files.
4. Open the unzipped whatnot_companion folder on your computer and upload all files INSIDE it directly into the repository's root. You should see index.html at the top level of the repository, alongside manifest.webmanifest and sw.js.
5. Commit the upload.
6. In the repository, open Settings → Pages.
7. Under Build and deployment, select “Deploy from a branch”. Choose branch “main” and folder “/(root)”, then Save.
8. Wait until GitHub Pages shows the published site address. It will look like:
   https://YOUR-GITHUB-USERNAME.github.io/giveaway-scout/
9. On your Android phone, open that address in Chrome.
10. In Chrome's three-dot menu, tap “Install app” or “Add to Home screen”, then confirm.
11. Open Giveaway Scout from the new home-screen icon and tap “Enable phone alerts”. Allow notifications.

GITHUB PAGES PRIVACY NOTE
The website files in a public GitHub repository are visible to anyone. Do not put private information in the repository. Your tracked giveaway data is stored locally in the browser on your phone and is not uploaded by this app.

USING IT
1. While viewing Whatnot yourself, enter the seller/show name, visible entrant count, and optional prize/link.
2. Tap “Add to rankings”. The fewest entrant counts appear first.
3. Tap “Open show” to open the Whatnot live, then enter manually in Whatnot.
4. Return to Giveaway Scout and tap “I entered manually” to track it.
5. Use “Remind me” to set a reminder. Keep the app open for the best chance of receiving it on time.
6. When the result is announced, tap “Record result”. If you won, the app offers a thank-you message you can copy.
7. Tap “Export backup” occasionally to save a JSON copy of your tracker.

TROUBLESHOOTING
- If the site does not load, confirm GitHub Pages is enabled for the main branch and /(root), and that index.html is in the repository root.
- If install is not offered, open the site in Chrome over its https:// address, not from a local file.
- If notifications are blocked, open Android Settings → Apps → Chrome → Notifications and allow them, then revisit the site and enable alerts again.
- If the page was updated but your phone shows an old version, close the app fully and reopen it. If needed, clear the site's cached data in Chrome and reload.

Giveaway Scout is an independent personal tracker and is not affiliated with Whatnot.
