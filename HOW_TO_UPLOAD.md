# How to put PubNEX on GitHub

This is a guide for you. You don't need to upload this file, but it does no harm if you do.

You'll end up with:
- a repository (project page) at `https://github.com/neyraz/pubnex`
- a live app that anyone can open at `https://neyraz.github.io/pubnex/`

If your GitHub username isn't `neyraz`, replace it everywhere below and in `README.md`.

---

## Option A: upload in the browser (easiest, nothing to install)

### 1. Create the repository
1. Go to <https://github.com/new> and sign in.
2. **Repository name:** `pubnex`
3. **Description** (optional): `New preprints and journal articles on bacterial cell walls and antibiotic resistance`
4. Choose **Public**. The free GitHub Pages website needs a public repository.
5. Leave "Add a README", ".gitignore" and "license" **unticked**. You already have these files.
6. Click **Create repository**.

### 2. Upload the files
1. On the new, empty repository page, click the link **uploading an existing file**.
2. Unzip `pubnex.zip` on your computer.
3. Open the unzipped `pubnex` folder and select everything in it **except `HOW_TO_UPLOAD.md`**:
   `index.html`, `manifest.webmanifest`, `sw.js`, `logo.svg`, `screenshot.png`, `README.md`, `LICENSE` and the **`icons` folder**.
4. Drag them all into the upload box on the GitHub page. Chrome and Edge upload a dragged folder with its contents, keeping the `icons/` folder name.
5. In "Commit changes" at the bottom, type a message such as `First version of PubNEX`.
6. Click **Commit changes**.

### 3. Turn on the website (GitHub Pages)
1. In the repository, click **Settings** (top bar), then **Pages** (left menu).
2. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
3. Under **Branch**, choose **main** and **/ (root)**, then click **Save**.
4. Wait 1–2 minutes and refresh the page. A link appears: `https://neyraz.github.io/pubnex/`.

### 4. Add the website link to the repository page (optional)
On the repository's main page, click the gear icon next to **About** (on the right). Tick **Use your GitHub Pages website** and click **Save changes**.

---

## Updating the app later

**In the browser:** open the repository, click **Add file** → **Upload files**, drag in the new `index.html` (same name), and click **Commit changes**. GitHub replaces the old file. The live website updates within a couple of minutes. If you still see the old version, press Ctrl+F5 to refresh without the cache.

---

## Option B: with Git on the command line

Use this only if Git is installed. To check, open **Command Prompt** and type `git --version`. On a university-managed PC you may need IT to install Git, so Option A is usually simpler.

Run these commands from inside the unzipped `pubnex` folder. First create the empty repository on GitHub (step 1 of Option A).

```
git init
git add index.html manifest.webmanifest sw.js logo.svg screenshot.png README.md LICENSE icons
git commit -m "First version of PubNEX"
git branch -M main
git remote add origin https://github.com/neyraz/pubnex.git
git push -u origin main
```

The first time you push, Git asks you to sign in to GitHub in a browser window. Then turn on GitHub Pages (step 3 of Option A).

To publish a later update:

```
git add index.html
git commit -m "Describe what changed"
git push
```

---

## Good to know
- **`index.html` is the app.** GitHub Pages opens the file with this name automatically. Keep the name.
- **Installing as an app only works from the website** (`https://neyraz.github.io/pubnex/`), not from a file opened on your computer. Browsers allow installing only from secure web addresses.
- **After updating `index.html`**, an installed app picks up the new version the next time it's opened with an internet connection.
- The app works on GitHub Pages because bioRxiv and Europe PMC allow any website to read their public data.
- Your stars, read marks and settings are saved separately in each browser. They aren't stored on GitHub, and visitors never see them.
