# vestal-site

Landing page for Vestal — agent cost intelligence. *Cut your agent bill: find the agent workloads that should just be code.*

Static single-page site (`index.html`), served via GitHub Pages. Built on the open-source [Vestal gateway](https://github.com/thomasgraham-1/vestal-gateway).

## Waitlist

The email form posts to the `WAITLIST_ENDPOINT` constant in `index.html`. It's `null` (demo mode — shows success, captures nothing) until pointed at a form endpoint (Formspree / Tally / Buttondown).

## Custom domain

Add a `CNAME` file with the domain and a DNS record per GitHub Pages docs.
