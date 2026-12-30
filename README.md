# SPF Domain Explorer

A single-file browser tool (`index.html`) for working with SPF domain/IP mapping data during email infrastructure setup. Everything runs client-side — no backend and no build step.

## What it does

- Loads an SPF output file (`.xls` / semicolon-separated text) containing domain rows with `IP001` / `IP002`-style placeholders.
- Takes a server mapping — pasted data, or built from the in-page template using a provider list and a server-name template — that maps those placeholders to real server names/IPs.
- Processes the two inputs together so the SPF domains can be reviewed against the servers they belong to.

## Run

Open `index.html` in a browser, or use the GitHub Pages deployment for this repository, then load your SPF output and server mapping files.

## Notes

Internal operations utility for SPF/DNS setup work across large sending infrastructures.
