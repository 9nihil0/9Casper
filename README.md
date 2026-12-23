# Casper — standalone web app

This package contains your Casper interface and a Netlify serverless function that connects it to the Anthropic API without exposing your API key in browser code.

## Deploy from your phone

1. Sign in or create a Netlify account at https://app.netlify.com/.
2. Use Netlify's manual deploy / drag-and-drop deploy page to upload the ZIP package. If the upload area is hidden on mobile, enable Desktop site in your browser.
3. After deployment, open the site's **Site configuration → Environment variables**.
4. Add `ANTHROPIC_API_KEY` with an API key from https://console.anthropic.com/.
5. Trigger a new deploy so the function receives the environment variable.
6. Open the Netlify URL on your phone and test a message.

## Important

- Put the API key only in Netlify environment variables. Never paste it into `index.html` or share it.
- Anthropic API usage is billed separately from a Claude chat subscription.
- The original artifact depended on `window.claude.use(...)`, which only works inside Claude's artifact environment. This package replaces it with a server-side API call.
- Private finance details embedded in the original map have been removed from this public version. Tasks and notes are still stored locally in each visitor's browser.
- The interface and spoken replies are preserved. Microphone speech-to-text was not present in the supplied file, so it has not been added.
