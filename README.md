# Family Locator (pure JavaScript)

Static site for GitHub Pages. No server, no accounts.

How it works: the child's page encrypts its location (AES-256-GCM, key lives only in the link's
#fragment) and posts it to a free public relay topic on ntfy.sh. Your dashboard subscribes to that topic,
decrypts it and shows it on a map. Because the relay keeps messages for ~12 h, you also see the
last known location when you open the dashboard later.

## Deploy
1. Upload all files to a GitHub repo.
2. Settings → Pages → Deploy from branch → main / root.
3. Open `https://<you>.github.io/<repo>/` (HTTPS is required for location).

## Use
Create a link, send it. The child taps **Share my location** and allows the prompt.
Always send the *full* link (including the part after `#`).

## Notes
- Tracking only works while the child's page is open (browsers don't allow background location).
- Updates are sent on movement (>20 m) or every 45 s, to stay inside ntfy.sh's free limits.
- Links live in the browser where you created them; use the same browser for the dashboard.
- Re-create links after updating the site (older links used a different format).
