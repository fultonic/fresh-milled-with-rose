# Fresh-milled with Rose: test website

A one-page website for a home bakery. It's plain HTML and CSS, so there's nothing to install.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | All the words and the layout of the page |
| `style.css` | Colours, fonts and spacing |
| `images/` | Every photo on the page (the pink placeholders say "SWAP THIS PHOTO") |

## Swap in real photos

Replace any file in `images/` with your own photo, **using the exact same file name** (for example `hero.jpg`). The page picks it up automatically. Landscape works best for `hero.jpg`; portrait works best for `story.jpg` and `life-1.jpg` to `life-4.jpg`. Keep photos under about 500 KB each so the page loads fast.

## Change the words or prices

Open `index.html` in any text editor and change the text between the tags. Prices appear twice: once in the menu and once in the order form.

## Change the colours

The colours are listed at the top of `style.css` (`--rose`, `--rye` and so on). Change a colour code there and it changes everywhere.

## Make the order form send real emails (Formspree)

1. Sign up free at formspree.io and create a new form.
2. Copy the form address it gives you, which looks like `https://formspree.io/f/abcdwxyz`.
3. In `index.html`, find `https://formspree.io/f/YOUR_FORM_ID` and paste yours in its place.

Orders then arrive in your email inbox. The free plan covers 50 submissions a month.

## Preview on your computer

Double-click `index.html` and it opens in your browser.

## Publishing (Cloudflare)

The site is published by Cloudflare Workers, connected to this GitHub repository. Every change merged into the `main` branch goes live automatically within a minute or two. Pull requests get their own preview link, so you can check a change before merging it.

`wrangler.jsonc` tells Cloudflare how to publish the site, and `.assetsignore` lists files that stay in GitHub but aren't put on the website. The `name` in `wrangler.jsonc` must match the project name in Cloudflare.
