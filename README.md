# Cleves Behaviour Tracker website

Static homepage for Cleves Behaviour Tracker, ready for GitHub Pages. The Windows and macOS download buttons are placeholders until installers and public release links are available.

## Publish with GitHub Desktop

1. In GitHub Desktop, choose **File → Add Local Repository** and select this `website` folder. If prompted, create a repository here.
2. Commit the files, then choose **Publish repository**.
3. On GitHub, open the repository's **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and save.
5. Once GitHub Pages finishes deploying, its URL will appear in the Pages settings.

The site uses `index.html` as its homepage and keeps its styles and app icon in this repository. No build step is required.

## Make the Windows download available

GitHub Pages cannot host the 110 MB installer as a normal repository file. The Windows button is set up to download `Cleves-Behaviour-Tracker-Setup-1.3.0.exe` from the latest GitHub Release in this website repository. After publishing the site, create a release in the same GitHub repository and upload the installer from `../artifacts/installer/`. The button will then resolve to that release automatically on the standard `github.io` Pages address. For a custom Pages domain, update the release URL logic in `index.html` with the repository owner and name.
