# AV FITNESS HUB website

Website of AV FITNESS HUB, a gym in Chakan, Maharashtra. It is a static site: one `index.html` (all CSS and JavaScript inline) plus the images and video in `assets/`. There is no build step.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Deploy on Netlify

Connect this repository in Netlify. Leave the build command empty. `netlify.toml` already sets the publish folder (`.`), caching for `assets/` and the security headers.

## Before you go live

Once the final web address is known, add these three lines inside `<head>` of `index.html` (replace `YOUR-DOMAIN`):

```html
<link rel="canonical" href="https://YOUR-DOMAIN/">
<meta property="og:url" content="https://YOUR-DOMAIN/">
<meta property="og:image" content="https://YOUR-DOMAIN/assets/og-image.jpg">
```

`assets/og-image.jpg` (1200 x 630) is the picture WhatsApp, Facebook and similar apps show when the link is shared. It only works with the full web address, which is why it is not in the page yet.

## Keep these in sync

The address, phone numbers and opening hours appear in three places: the page itself, the `application/ld+json` block in `<head>` (what Google can read about the gym) and the policy pop-ups near the end of `index.html`. If one changes, change all three.

## Policies

The footer pop-ups show the Privacy Policy, Terms of Service and Cookie Policy. Their text is in three `<template id="pol-privacy">`, `pol-terms` and `pol-cookies` blocks near the end of `index.html`. They say the site uses no cookies, storage or analytics, so update them if you ever add such tools. They were drafted as a starting point and are not legal advice; have them checked before relying on them.

## Security settings

`netlify.toml` sends a Content-Security-Policy that allows only this site, Google Fonts and inline code. If you add analytics, a chat widget, a map embed or any other outside service, add its address to that policy, or the browser will block it.
