# hellonoam.co

My personal site. It's a single static page: a starling murmuration over a sunset skyline, with the family hanging out at the playground below.

## Editing

Everything is in `index.html`. The content sits at the top of the `<script>`:

- `LINKS`: the links list (name, URL, tooltip text)
- `WORK`: one line per job
- `PARK`: who's in the park (adult, kid or dog, height, hair) and who holds Ginger's leash
- `AVATAR`: the round portrait, embedded as a JPEG

Fonts (Schibsted Grotesk and DM Mono) load from Google Fonts. Everything else is inline.

## Running it locally

Open `index.html` in a browser. There's no build step.

## Hosting

Served by GitHub Pages from the `main` branch (root folder). The `CNAME` file sets the custom domain to `hellonoam.co`, and `.nojekyll` tells Pages to serve the files as they are, without a Jekyll build.

DNS for `hellonoam.co` (at the registrar):

- `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `AAAA` records for `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
- `CNAME` for `www`: `hellonoam.github.io`

The `gate.` and `kids.` subdomains have their own records and aren't affected.
