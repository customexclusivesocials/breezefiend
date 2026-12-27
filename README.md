# Breeze Fiend — Official Website + Artist HQ

Static HTML/CSS/vanilla JavaScript project for GitHub Pages. No build step, Node.js, server, or paid hosting is required.

## Files
- `index.html` — public artist website
- `hq.html` — Artist HQ local prototype
- `style.css` — shared styling
- `script.js` — website and dashboard functionality
- `assets/hero.webp` — current hero photograph

## Publish with GitHub Pages
1. Download and unzip this project.
2. Open the GitHub repository for the Breeze Fiend website.
3. Upload the **contents** of the `breeze-fiend` folder to the repository root (so `index.html` is at the root, not inside an extra nested folder).
4. Commit the upload to your publishing branch.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and `/(root)`, then save.
7. The public site will be at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`; Artist HQ is at `/hq.html`.

## Artist HQ privacy and backups
Artist HQ is a **local browser prototype**, not a secure private account. Dashboard entries are stored in the browser on the device where they are entered. They do not sync between devices or users. Anyone who can open the HQ page can see the interface and built-in plan; do not enter passwords, payment details, confidential contracts, or other sensitive information.

Use **Back up** regularly to export dashboard data as JSON. Restore replaces current dashboard data after confirmation. Uploaded audio is stored separately in browser IndexedDB and is not included in the JSON backup; keep original audio files elsewhere. Clearing browser site data can erase locally stored entries and audio. Supabase (Auth, database with row-level security, and private Storage) would be needed for secure accounts and cloud storage later.

## Contact form
The public contact form is not connected to an email service. It displays a notice directing visitors to the artist's Instagram instead of pretending to send a message. Configure a real form service or confirmed public booking email before relying on it.

## Before launch
- Confirm the Instagram handle and all social/profile links with the artist.
- Confirm release dates and discography metadata.
- Add a confirmed contact method or connect a form service.
- Test the deployed public page and `/hq.html` on desktop and mobile.
