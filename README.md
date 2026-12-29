# Kendra Holloway portfolio

One-page portfolio site for Kendra Holloway (Premiere design). Plain HTML and CSS, no JavaScript, served by GitHub Pages.

- `index.html`: the site
- `thanks.html`: page shown after the callback form is sent
- `assets/`: photos, book covers, logos and reel stills

The callback form posts to FormSubmit, which emails each request to Kendra. If the repository or its address changes, update the `_next` value in the form to the new address of `thanks.html`.

After the repository is transferred to Kendra, the site moves to `https://kendraholloway.github.io/<repo-name>/`. Change `_next` in `index.html` to `https://kendraholloway.github.io/<repo-name>/thanks.html` (a full address; FormSubmit ignores relative paths). The form also sends `_captcha=false`, so visitors go straight to the thank-you page with no extra check step; the hidden `_honey` field still filters bots.


## Callback form

A small script at the bottom of `index.html` sends the form in the background (FormSubmit's AJAX endpoint), shows "Sending to Kendra…" on the button, then opens `thanks.html` on this site. If sending fails, visitors see a message with Kendra's phone and email instead, never FormSubmit's own page. With JavaScript turned off, the form falls back to a normal post that uses `_next`.
