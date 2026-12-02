# SwimRank: setup (about 15 minutes, free)

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com and sign in with your Google account.
2. Click **Create a project**, name it (e.g. `swimrank`). You can turn Google Analytics off.

## 2. Turn on Google sign-in
1. In the left menu: **Build → Authentication → Get started**.
2. **Sign-in method** tab → **Google** → Enable → choose your support email → Save.

## 3. Create the database
1. **Build → Firestore Database → Create database**.
2. Pick a location close to you (e.g. `europe-west6` Zurich), start in **production mode**.
3. Open the **Rules** tab, delete everything, paste the whole content of `firestore.rules`, click **Publish**.

## 4. Connect the website
1. Click the gear icon → **Project settings** → scroll to **Your apps** → click the **</>** (Web) icon.
2. Give it a name, register (no need for Firebase Hosting here).
3. Copy the values in `firebaseConfig` into `config.js` (replace the placeholder values). These keys are meant to be public; the rules protect the data.

## 5. Put the site online (pick one)
**Easiest: Netlify Drop**
1. Go to https://app.netlify.com/drop and drag the whole `swimrank` folder onto the page.
2. You get an address like `https://something.netlify.app`.
3. Back in Firebase: **Authentication → Settings → Authorized domains → Add domain** and add `something.netlify.app` (without https://). Google sign-in only works on authorized domains.

**Or Firebase Hosting** (needs Node.js installed)
```
npm install -g firebase-tools
firebase login
firebase use --add      (choose your project)
firebase deploy
```
Your site is at `https://your-project.web.app` (already authorized). This also uploads the rules.

## 6. Make yourself site admin
1. Open your site, sign in with Google, create your coach profile.
2. In Firebase: **Authentication → Users**, copy your **User UID**.
3. **Firestore Database → Start collection** → ID `admins` → Document ID = your UID → add any field (e.g. `role` = `admin`) → Save.
4. Reload the site: your account shows "Site admin".

## Testing on your computer
Opening `index.html` by double-click won't let Google sign-in work. Run a small local server in the folder instead, e.g. `python3 -m http.server 8000`, then open http://localhost:8000 (localhost is authorized by default).

## Free limits (Spark plan)
50,000 reads and 20,000 writes per day and 1 GB of storage, which is plenty for many clubs. Each visit loads all data once, so when you have thousands of swims, ask for the version that loads data per page.
