# Samriddhi Vindhyawasini Beauty Parlour — Admin package

## What is included
- `index.html`: existing parlour site, with the saved logo added in the top-left header and a dynamic content loader.
- `content.json`: editable service list, prices, academy text, offers, gallery and reviews.
- `admin/index.html`: mobile-friendly admin editor. It writes updates to your GitHub repository using the GitHub Contents API.
- `assets/logo.png`: the saved parlour logo.

## Important: one-time setup is required
This is a static-site admin workflow. For live edits to appear on the public website, put these files in a GitHub repository and connect that repository to Cloudflare Pages. The admin editor commits `content.json` and uploaded media to GitHub; Cloudflare then redeploys the site.

### 1. Create/connect the GitHub repository
1. Sign in to GitHub and create a **private** repository for the website.
2. Upload the contents of this ZIP to the repository root (not the ZIP file itself). Keep `index.html`, `content.json`, `assets/`, and `admin/` together.
3. In Cloudflare Dashboard, open **Workers & Pages → Create application → Pages → Connect to Git** and connect this repository. Use the production branch you chose (normally `main`). For a plain HTML site, leave build command blank and set output directory to `/` if the UI accepts it; otherwise use the root directory setting shown by Cloudflare.
4. Complete the first deployment and open the provided `*.pages.dev` address.

### 2. Create a restricted GitHub token
1. GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
2. Choose only this website repository.
3. Repository permissions: **Contents: Read and write**. No other permissions are needed for this editor.
4. Set an expiry. Do not share the token. Avoid using a public/shared device.

### 3. Use the Admin Panel
1. Open `https://YOUR-SITE.pages.dev/admin/`.
2. Enter GitHub owner, repository name, branch (`main`) and the token.
3. Tap **Connect & load content**.
4. Edit prices and details. Services format: `Category | Service name | Price` (one per line). Reviews format: `Customer name | Review text` (one per line; use genuine reviews with permission).
5. Upload gallery photos/videos and tap **Save & publish changes**.
6. Wait for Cloudflare deployment to finish, then refresh the public website.

## Security notes
- The GitHub token is held in browser `sessionStorage` for the current tab/session and is not written into this ZIP or website files. Disconnect when finished, especially on a shared phone.
- Use a fine-grained token limited to this single repository, Contents read/write, with an expiry. Revoke it if exposed.
- Anyone who obtains this token can change the repository content. Do not share it or place it in screenshots.
- This ZIP does not create a payment gateway or store customer booking submissions. Appointment requests still open WhatsApp for the customer to send.

## Media note
The Library contained the saved HTML file and logo at package creation. Other previously shared photo/video assets were not present as accessible files in this build, so this package preserves the site source and logo; upload your gallery media from the Admin Panel after deployment. Do not delete the old live Netlify site until the Cloudflare version is tested.
