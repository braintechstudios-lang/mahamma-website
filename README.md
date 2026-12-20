# Mahamma website

**Live now:** https://braintechstudios-lang.github.io/mahamma-website/ (GitHub Pages, repo `braintechstudios-lang/mahamma-website`, deploys on every push to `main`).
On GitHub Pages the waitlist form can't store emails (it is set up for Netlify Forms), so it shows a "not connected yet" message. To collect emails, either host on Netlify or point the form at a form service.


A static one-page site: `index.html` plus screenshots in `img/`. No build step.
English and Arabic (RTL), switched with the button at the top right. `?lang=ar` opens it in Arabic.

## Put it online for free (about 2 minutes): Netlify Drop

1. Open https://app.netlify.com/drop and sign up (free; email or GitHub).
2. Drag this whole `mahamma-website` folder onto the page.
3. You get a link like `https://random-name.netlify.app`. In **Site configuration → Change site name**, rename it to e.g. `mahamma` → `https://mahamma.netlify.app`.
4. Put that link in the QSTP form.

To make the waitlist form collect emails: in Netlify, open **Forms** and turn on form detection, then drag the folder again.
Sign-ups appear under Forms. On any other host the form says plainly that it isn't connected yet.

Later, a custom domain (e.g. mahamma.qa) can be added under **Domain management**.

## Alternative: GitHub Pages

New public repo → upload the contents of this folder → Settings → Pages → Deploy from branch `main` / root.
The link is `https://<username>.github.io/<repo>/`. The waitlist form doesn't collect emails there.

## Editing

All text is in `index.html`. English is in the HTML itself; Arabic is in the `AR` list in the script at the bottom (same keys as the `data-t` attributes).
