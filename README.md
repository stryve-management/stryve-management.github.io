# Stryve Gym Management: admin panel and gym owners (Firebase)

Sign-in is Google (Gmail). Data lives in Firestore. Only the admin can approve a gym.

## How it works
- A gym owner signs in with Gmail and sends a request with the gym name. The gym starts as **pending**.
- The admin opens the **Gyms** page and approves, rejects, suspends or reactivates each gym.
- Only after approval can the owner use members, plans, reminders and bulk messages.
- Owners and the admin can back up and restore data (JSON file). The admin can also back up or restore all gyms, or one gym.
- Each gym is one document at `gyms/{ownerUid}` with a `members` subcollection. Security rules keep every owner inside their own gym.

## Version
The version shows on the sign-in screen and at the bottom of every page. To change it, edit `APP_VERSION` near the top of the script in `index.html`.

## Files
All files sit in one folder (no `public` folder): `index.html`, `firebase-config.js`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `logo.svg`, `firestore.rules`, `firebase.json`. `firebase.json` serves this folder and keeps `firestore.rules`, `README.md` and `firebase.json` itself off the website.

## Set up (about 10 minutes)
1. Go to https://console.firebase.google.com and create a project.
2. **Build > Authentication > Sign-in method**: enable **Google**.
3. **Build > Firestore Database**: create a database (production mode).
4. **Project settings > Your apps > Web app**: register an app and copy its settings into `firebase-config.js`. Also put the admin Gmail address in `JRJ_ADMINS`.
5. Open `firestore.rules` and replace `your-admin-email@gmail.com` with the same admin address (lower case).
6. Install the CLI and deploy:
   ```
   npm install -g firebase-tools
   firebase login
   firebase use --add        # pick your project
   firebase deploy --only firestore:rules,hosting
   ```
7. Open the hosting address shown after deploy. Sign in with the admin Gmail to see the admin panel.

Hosting domains are added to Authorized domains automatically. For a custom domain, add it under Authentication > Settings > Authorized domains.

## Notes
- While `firebase-config.js` still has the placeholder values, the page runs in demo mode (data stays in the browser) so you can try it.
- WhatsApp messages open WhatsApp with the text ready; each message is sent by pressing send there. Fully automatic sending needs the WhatsApp Business API and a server.
- Member photos are stored inside each member record (small, cropped images).
- To add more admins, add their addresses to both `JRJ_ADMINS` and `firestore.rules`, then redeploy.
- Firestore bills per read and write. Member writes check the gym status once per operation, which counts as one extra read.
- Deleting a gym in Firestore does not delete its members automatically.
