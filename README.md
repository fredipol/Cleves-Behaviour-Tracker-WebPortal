# Cleves Behaviour Tracker website

Static website for Cleves Behaviour Tracker, ready for GitHub Pages. The homepage gets the latest stable Windows release and version directly from the GitHub Releases API. The site also includes user guide and privacy pages.

## Publish with GitHub Desktop

1. In GitHub Desktop, choose **File → Add Local Repository** and select this `website` folder. If prompted, create a repository here.
2. Commit the files, then choose **Publish repository**.
3. On GitHub, open the repository's **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and save.
5. Once GitHub Pages finishes deploying, its URL will appear in the Pages settings.

The site uses `index.html` as its homepage and keeps its styles and app icon in this repository. No build step is required.

## Make the Windows download available

The Windows button queries this repository's GitHub Releases API and links to the installer asset in the latest stable release. It prefers `Cleves-Behaviour-Tracker-Setup.exe` and accepts the older versioned filename as a fallback. There is no need to edit the website when publishing another release.

Build the installer using `../installer/build-windows.ps1`, then attach `../artifacts/installer/Cleves-Behaviour-Tracker-Setup.exe` to a stable release in this repository. Set the release tag to match the app version, such as `v1.3.1`, and publish only after the installer is attached. Creating a code commit or pushing the website does not build an installer or publish a release. GitHub Pages does not host the installer file itself; it points users to the release asset.
