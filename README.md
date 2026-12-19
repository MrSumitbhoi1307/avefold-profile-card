# Sumit Bhoi — Personal Profile Card

A responsive, single-page profile card for a MERN stack software engineer.

## Features

- Responsive profile card with a circular photo and monogram fallback
- Light and dark modes with a saved preference
- Copy Email button with confirmation
- GitHub, Portfolio and LinkedIn links that open in new tabs
- Availability badge and profile statistics
- Desktop mouse-following tilt, entrance animations and reduced-motion support

## Technologies

HTML, CSS and JavaScript, with no build step or dependencies.

## Open the project

Keep `profile.jpg` next to `index.html`, then double-click `index.html` to open it in your browser.

## How the controls work

The theme toggle switches the page's theme attribute and updates the button label and icon. On the first visit, the page uses the system color preference.

The selected theme is saved in `localStorage` and restored on refresh when browser storage is available.

Copy Email uses the Clipboard API to copy the email address. If that API is unavailable, it tries a browser copy fallback. The button shows **Copied!** for two seconds after a successful copy.
