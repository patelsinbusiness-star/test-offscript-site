# Off Script website

A responsive static website. Open `index.html` in a browser to view it. No build step is required.

## Before publishing

- Add a real email address, WhatsApp number or booking link to the contact section in `index.html`. The supplied material did not include contact details, so the site does not claim to accept enquiries yet.
- Confirm the services offered and add real project examples, founder information, regional languages and location when available. Do not invent client results.
- Add a privacy policy and terms if appropriate for the finished site, especially before introducing a form or analytics.
- The site uses Google Fonts (Playfair Display and DM Sans), with local fallback fonts if unavailable.

## Publish with GitHub Pages

1. Create a GitHub repository and upload `index.html`, `founders.html`, `404.html`, `style.css`, `script.js`, the `assets` folder, and this README to its root.
2. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select your default branch and `/ (root)`, then save.
3. GitHub will provide the site URL when the deployment completes. Relative paths work for both account and project Pages sites.

All site content and colours can be edited directly in the HTML and CSS files.

## Edit founder details

Open `founders.html` and find the two blocks marked `Founder 1` and `Founder 2`. Replace each bracketed name and description with the real text. Upload each photograph into the `assets` folder, then replace `assets/founder-placeholder.svg` in the corresponding card with its image path (for example, `assets/founder-1.jpg`). Update the image's `alt` text to describe that founder's photo.
