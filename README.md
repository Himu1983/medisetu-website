# MediSetu website

A standalone static product site for MediSetu India and MediSetu Global. This folder contains no application source, license keys, databases or installers.

## Preview locally

Open `index.html` in a browser. The edition pages work without a build step.

## Publish on GitHub Pages

1. Create a new GitHub repository, for example `medisetu-website`.
2. Copy the **contents** of this folder into the repository root, including the hidden `.github` folder.
3. Commit and push to the `main` branch.
4. In the repository, open **Settings → Pages → Build and deployment** and select **GitHub Actions**.
5. Run the **Deploy GitHub Pages** workflow from Actions if it has not already run. The deployment job displays the site URL.

The typical address is `https://YOUR-USERNAME.github.io/medisetu-website/`. The workflow requires GitHub Pages and Actions to be enabled for the repository.

## Edit

Edit `index.html`, `india.html`, `global.html` and `style.css` directly. Add a real contact address or demo link when available. Review all product claims before publishing. Keep private keys, customer records and source code outside this repository.
