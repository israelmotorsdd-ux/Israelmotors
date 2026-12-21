# ISRAEL-MOTORS

The production site is published by GitHub Pages from `main` at the repository root. `CNAME` connects the site to `israel-motors.com`; `_layouts/site.html` is the shared Jekyll layout.

## Routes

- `/` — Home
- `/shop/` — Shop and supply
- `/marketplace/` — Vehicle marketplace
- `/media/` — DeityDriver media
- `/partnerships/` — Business and collaborations
- `/garage/` — Member garage and account

Each route has its own `index.html` front matter and can be opened or refreshed directly. The shared layout keeps the header, footer, language selector, and application behavior consistent.

## Data and integrations

Member sign-in and profile/garage sync use the Firebase configuration in the site code and require Firebase Authentication and Firestore to be enabled with appropriate security rules. Guest data is stored in the browser. Vehicle listings and partnership applications are private drafts; GitHub Pages does not publish listings or deliver applications to a review team. Production submission workflows require a backend.

The media feed is sample editorial content. Verified DeityDriver video, social, and gallery URLs must be supplied before linking live channels.
