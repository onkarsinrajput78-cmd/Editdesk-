# Editdesk

Design posters, invites and passport photos, plus photo, PDF and video editing, in the browser.
Works as a website and can be installed as an app (PWA). No build step: it is plain HTML.

## Run locally
    npx serve .          # then open http://localhost:3000
The assistant is hidden until the server function and API key are set up (below).

## Put it on the internet (Netlify, free)
1. Create a free account at netlify.com and a GitHub repository with these files.
2. In Netlify: Add new site, Import from Git, pick the repository. Publish directory `.`; functions are read from `netlify.toml`.
3. Site settings, Environment variables: add `ANTHROPIC_API_KEY` (from console.anthropic.com).
   Optional: `ANTHROPIC_MODEL` to change the model (default `claude-haiku-5-5`).
4. Deploy. Open the link, try every tab, then add your own domain under Domain management.
Without the key the site still works; only the assistant is hidden.
Assistant calls cost you money per request. Set a spending limit in the Anthropic console and keep the per-visitor limit in `assistant.js`.

## Android (Google Play)
1. Host the site first (it needs https and a real domain).
2. Go to pwabuilder.com, enter your site URL, and package it for Android. It creates an app bundle (.aab) and signing key. Keep the key safe.
3. Create a Google Play developer account (one-time fee, check the current price).
4. Upload the .aab, fill in the listing, screenshots, content rating and data safety form, and add the privacy policy URL (`/privacy.html`; fill in the date and your email first).
5. Add the `assetlinks.json` file PWABuilder gives you at `/.well-known/assetlinks.json` on your site.
New personal accounts must usually run a closed test with real testers before going to production. Check Google's current rules.

## iPhone (App Store)
Needs a Mac with Xcode, a paid Apple Developer account, and a wrapper such as Capacitor. Apple may reject apps that are only a website, so add something that feels like an app first. Do Android first.

## Before you charge money
- Use Google Play Billing / Apple in-app purchases for subscriptions inside the apps. Stores take a fee.
- Update `privacy.html` for anything you add (ads, analytics, accounts, payments).
- Add terms of use and a refund policy.
