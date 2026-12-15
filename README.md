# Eric Doss personal website

This site is one file: `index.html`. It has no build step and no database.

## Put it online (Netlify, free)

1. Go to https://app.netlify.com/drop and sign up.
2. Drag the folder that holds `index.html` onto the page. The site goes live right away.
3. To use your own domain (for example ericdoss.com): in Netlify, open the site, go to **Domain management**, choose **Add a domain**, and follow the steps. Buy the domain there or at any registrar.

GitHub Pages also works if you prefer it.

## Update it

Each section in `index.html` has a comment that marks where to add new items:

- **Now:** edit the blue box and change the "Last updated" date.
- **Timeline:** copy a `<div class="year">` block and paste it at the top for the new year.
- **Speaking and events:** copy an `<li>` block and paste it at the top of the list.
- **Photo:** save a headshot as `photo.jpg` in the same folder and follow the note in the hero section.

After editing, drag the folder onto Netlify again (Deploys tab) to publish.

The easiest way: send Claude the new item ("add my January 2027 panel at the OK Legislature") and ask for an updated `index.html`.
