# NTL Studios

- `index.html` is the DAW. Opening it in a browser runs the website version.
- `desktop/` is the Windows app. It shows the same DAW in its own window and updates itself.
- `.github/workflows/release.yml` runs on every push to `main`. It publishes `index.html` to GitHub Pages and builds a new Windows installer as a GitHub Release. Installed copies of the app download that release automatically.

## One-time setup
1. Create a GitHub repository (for example `ntl-studios`) and push this folder to its `main` branch.
2. In the repository, go to **Settings > Pages** and set **Source** to **GitHub Actions**.
3. Go to **Settings > Actions > General** and set **Workflow permissions** to **Read and write permissions**.
4. Push any change. The Actions tab shows the two jobs. When they finish, the website is at `https://YOUR-USERNAME.github.io/ntl-studios/` and the installer is under **Releases**.

## Versions
The version is set in `index.html` (`const NL_VERSION`). Each release needs a new version number, because a release with the same number cannot be published twice. The installer's version is taken from it automatically.
