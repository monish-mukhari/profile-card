# Monish Mukhari profile

A responsive static page with light/dark themes, public GitHub counts, and a résumé download. No build step or dependencies are required to run it.

## Files

- `index.html` contains the page, CSS, configuration, and JavaScript.
- `assets/profile.jpeg` is the profile image.
- `assets/Monish_Mukhari_Resume.pdf` is the original downloadable résumé.

## Open locally

Keep the `assets` folder beside `index.html`. GitHub stats require an internet connection and fall back to a retry message when unavailable.

For a local HTTP preview, run `python -m http.server 8000 --bind 127.0.0.1` from this folder and open `http://127.0.0.1:8000`.

You can also open `index.html` directly. With a `file://` URL, some browsers open the résumé in their PDF viewer instead of downloading it. Use the HTTP preview to test the same download behavior as the hosted website.

## Maintain the page

- Replace `assets/Monish_Mukhari_Resume.pdf` with the latest résumé using the same filename. The download link needs no changes.
- Replace `assets/profile.jpeg` to update the portrait.
- Edit the semantic HTML to change the profile, skills, or links.
- Edit CSS variables under `:root` and `:root.dark` to change the palettes.
- GitHub settings and the theme storage key are in `PROFILE_CONFIG`. Network requests, response validation, and UI updates have separate responsibilities.

The theme uses the system preference on first visit and saves a manual choice in localStorage when storage is available. GitHub requests time out after ten seconds. Only validated nonnegative integer counts are displayed.

## Hosted preview

The Sites deployment checkout is `sites/monish-profile-preview`. Its `dist` directory is a deployment copy. When publishing changes, copy `index.html` and the complete `assets` folder into that directory, then save and deploy a new version of the existing Site. Do not edit deployment copies independently.

## Check changes

Check both themes at narrow mobile and desktop widths, reload to verify the theme persists, confirm the portrait loads, and download the résumé. Disconnect from the internet and reload to check the GitHub fallback, then reconnect and use **Try again**.
