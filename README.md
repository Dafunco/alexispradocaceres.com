# alexispradocaceres.com

Personal portfolio site. Static HTML, deployed to Cloudflare Workers.

- Site files live in `public/` (index.html, privacy.html, img/).
- Every change committed to the `main` branch deploys automatically.
- Project repository links: edit the `repoUrl` fields in the `ENG` list inside `public/index.html`.
- For a project link, open public/index.html and search for repoUrl: "".
- To change images, open the public/img/ folder on GitHub, choose Add file, then Upload files.

If the build fails, open the failed build’s log under Deployments. The most common cause is a Worker name that doesn’t match wrangler.jsonc exactly. Send me a screenshot of the log and I’ll fix it.

The link step is based on Cloudflare’s Builds docs. Cloudflare’s dashboard labels change from time to time, so a button might be named slightly differently from what’s written here.
