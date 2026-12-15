# Eric Doss personal website

This site is one file: `index.html`. It has no build step and no database.

It is hosted free on GitHub Pages from this repository (`skapino/ericsdoss-site`, branch `main`).

Live site: https://skapino.github.io/ericsdoss-site/

## How publishing works

Any change pushed to the `main` branch goes live automatically, usually within a minute or two. You can check progress on the repository's **Actions** tab.

GitHub Pages settings: Settings > Pages > Deploy from a branch > `main` / `(root)`.

## Update it

The easiest way: ask Claude for the change (for example, "add my spring panel at OU to Speaking"). Claude edits `index.html` and pushes it, and the site updates on its own.

To edit it yourself on GitHub: open `index.html`, click the pencil icon, make your change, and click **Commit changes**.

Each section in `index.html` has a comment that marks where to add new items:

- **Now:** edit the blue box and change the "Last updated" date.
- **Timeline:** copy a `<div class="year">` block and paste it at the top for the new year.
- **Speaking and events:** copy an `<li>` block and paste it at the top of the list.
- **Photo:** to change the headshot, upload a new square image named `photo.jpg` to replace the current one.

## Use your own domain

1. In the repository, go to Settings > Pages > **Custom domain**, enter the domain (for example ericdoss.com), and click **Save**.
2. At your domain registrar, add the DNS records GitHub lists in its "Managing a custom domain" guide (four A records for the root domain, or a CNAME record pointing `www` to `skapino.github.io`).
3. Once the domain is working, check **Enforce HTTPS** on the same Pages settings screen.
