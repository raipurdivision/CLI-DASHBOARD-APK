# Setup (one time, ~5 min)
1. Create a GitHub repo, upload your `index.html` to the repo ROOT, plus all files from this folder (keep the folder structure, including `.github`).
2. Repo > Settings > Pages > Source: "Deploy from a branch" > main / (root). Wait for the site to go live at https://USERNAME.github.io/REPO/
3. Repo > Actions > "Build APK" > Run workflow (it also runs on every push).
4. Repo > Releases > "Latest APK" > download `app-release.apk` and install on your phone (allow "install unknown apps").

# Updating
Just edit/upload a new index.html to GitHub. The installed app loads your Pages URL, so it shows the new version next time it opens. No new APK needed.
