# Vishwkiran Search

A lightweight, mobile-friendly independent web search portal.

## Features
- Web, image, news, and video search powered by DuckDuckGo.
- Recent search history stored locally in the browser.
- Quick links to useful websites.
- Open a website by entering its URL.
- Responsive layout for desktop and mobile.

## Run locally
Open `index.html` in a modern browser. No build step or API key is required.

## Deploy for free
This is a static site and can be hosted on GitHub Pages or Cloudflare Pages:
1. Connect this repository to your hosting provider.
2. Select the `main` branch.
3. Set the build command to empty / none.
4. Set the output directory to the repository root (`/`).

## Notes and limitations
- Search requests are sent directly to DuckDuckGo in a new browser tab.
- Search availability and provider policies are controlled by DuckDuckGo.
- The website opener launches the destination in a new tab; it does not proxy, scrape, or embed third-party websites.
- Search history remains in the user's browser via localStorage.
