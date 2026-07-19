# GCash & Cash Ledger — Android App

The easiest way to get a real, installable `.apk` — no Android Studio,
no SDK download, nothing installed on your computer. A free automated
build service (GitHub Actions) compiles it for you in the cloud, and you
download the finished file when it's done. Takes about 10 minutes,
almost all of it waiting for the build.


## Get your APK (no local install needed)

### 1. Create a free GitHub account
Skip this if you already have one: https://github.com/signup

### 2. Create a new repository
Click the **+** in the top right of github.com → **New repository**.
Give it any name (e.g. `gcash-ledger`), leave everything else default,
click **Create repository**.

### 3. Upload this project
On your new repo's page, click **"uploading an existing file"** (or
**Add file → Upload files**). Open the folder you unzipped from me on
your computer, select everything inside it (including the hidden
`.github` folder — see note below), and drag it all into the browser
window. Click **Commit changes** at the bottom.

> **Important:** your file explorer may hide the `.github` folder since
> it starts with a dot. On Windows, in File Explorer, go to **View** →
> check **"Hidden items"** so you can see and select it before uploading.
> If you're comfortable with git instead, that avoids this entirely:
> ```
> git init
> git add .
> git commit -m "Initial commit"
> git branch -M main
> git remote add origin <your-repo-url>
> git push -u origin main
> ```

### 4. Let it build
Click the **Actions** tab at the top of your repo. You should see a
build already running (or about to start) called "Build Android APK."
Click on it and watch it work — it takes around 5–8 minutes.

### 5. Download your APK
Once it finishes (green checkmark), stay on that run's page and scroll
down to **Artifacts**. Click **GCashLedger-apk** to download a zip file.
Unzip it — inside is `app-debug.apk`.

### 6. Install it on your phone
Transfer `app-debug.apk` to your phone any way you like (email it to
yourself, Google Drive, USB cable). Tap the file on your phone to
install it. Android will warn you about installing from outside the
Play Store the first time — tap through to allow it, since this isn't a
Play Store app.

That's it — from here on, every time you want an updated build, just
upload changed files to the same repo and a new APK builds automatically.


## About your data

Every entry writes immediately to a file inside the app's own private
storage on your phone — no permission prompts needed. This means:

- Your data survives closing the app, restarting your phone, and app
  updates.
- If you **uninstall** the app, Android removes that storage along with
  it — this is standard behavior for any Android app, not a bug.

Because of that, use the **Export backup** button inside the app now and
then — it saves a `.json` file you can send to Google Drive, email, or
anywhere else, and restore later with **Import backup**, even on a
different phone.


## Alternative: build it yourself locally

If you'd rather not use GitHub, or you want to test on a plugged-in
phone directly through Android Studio, you can still build it entirely
on your own computer instead. This needs Android Studio and the Android
SDK installed locally (a bigger one-time setup, a few GB download):

1. Install Node.js: https://nodejs.org
2. Install Android Studio: https://developer.android.com/studio
   (run through its Standard setup wizard once, which installs the SDK)
3. In this project folder, run:
   ```
   npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor/filesystem
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
4. In Android Studio: `Build → Build Bundle(s) / APK(s) → Build APK(s)`
5. Find the result at `android/app/build/outputs/apk/debug/app-debug.apk`


## Troubleshooting

**The GitHub Actions build fails (red X)**
Click into the failed run to see which step failed and the error output.
The most common cause is a missing `.github` folder from the upload step
— double check it's actually in your repo (browse your repo's file list;
you should see a `.github` folder listed).

**The app installs but shows a blank white screen**
This means the web files weren't synced before the build. If building
locally, run `npx cap sync android` again after any change to `www/`.

**I want to change the app name or icon**
The app name is set in `capacitor.config.json` (`appName`). For a custom
icon, Android Studio has an "Image Asset" tool (right-click `res` folder
→ New → Image Asset) if you're using the local build path.
