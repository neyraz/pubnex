# How to put Paper Radar on GitHub

This is a guide for you. You don't need to upload this file, but it does no harm if you do.

You'll end up with:
- a repository (project page) at `https://github.com/neyraz/paper-radar`
- a live app that anyone can open at `https://neyraz.github.io/paper-radar/`

If your GitHub username isn't `neyraz`, replace it everywhere below and in `README.md`.

---

## Option A: upload in the browser (easiest, nothing to install)

### 1. Create the repository
1. Go to <https://github.com/new> and sign in.
2. **Repository name:** `paper-radar`
3. **Description** (optional): `New preprints and journal articles on bacterial cell walls and antibiotic resistance`
4. Choose **Public**. The free GitHub Pages website needs a public repository.
5. Leave "Add a README", ".gitignore" and "license" **unticked**. You already have these files.
6. Click **Create repository**.

### 2. Upload the files
1. On the new, empty repository page, click the link **uploading an existing file**.
2. Unzip `paper-radar.zip` on your computer.
3. Open the unzipped `paper-radar` folder and select these files: `index.html`, `logo.svg`, `screenshot.png`, `README.md`, `LICENSE`.
4. Drag them all into the upload box on the GitHub page.
5. In "Commit changes" at the bottom, type a message such as `First version of Paper Radar`.
6. Click **Commit changes**.

### 3. Turn on the website (GitHub Pages)
1. In the repository, click **Settings** (top bar), then **Pages** (left menu).
2. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
3. Under **Branch**, choose **main** and **/ (root)**, then click **Save**.
4. Wait 1–2 minutes and refresh the page. A link appears: `https://neyraz.github.io/paper-radar/`.

### 4. Add the website link to the repository page (optional)
On the repository's main page, click the gear icon next to **About** (on the right). Tick **Use your GitHub Pages website** and click **Save changes**.

---

## Updating the app later

**In the browser:** open the repository, click **Add file** → **Upload files**, drag in the new `index.html` (same name), and click **Commit changes**. GitHub replaces the old file. The live website updates within a couple of minutes. If you still see the old version, press Ctrl+F5 to refresh without the cache.

---

## Option B: with Git on the command line

Use this only if Git is installed. To check, open **Command Prompt** and type `git --version`. On a university-managed PC you may need IT to install Git, so Option A is usually simpler.

Run these commands from inside the unzipped `paper-radar` folder. First create the empty repository on GitHub (step 1 of Option A).

```
git init
git add index.html logo.svg screenshot.png README.md LICENSE
git commit -m "First version of Paper Radar"
git branch -M main
git remote add origin https://github.com/neyraz/paper-radar.git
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
- The app works on GitHub Pages because bioRxiv and Europe PMC allow any website to read their public data.
- Your stars, read marks and settings are saved separately in each browser. They aren't stored on GitHub, and visitors never see them.
