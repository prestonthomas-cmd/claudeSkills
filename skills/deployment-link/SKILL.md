---
name: deployment-link
description: Keeps a repository's README linked to its live deployment. Use whenever a project gets a deployment URL or its URL changes, e.g. after setting up or first deploying to GitHub Pages, Vercel, Netlify, Cloudflare, Render, Fly or a custom domain, and before reporting that a site or app is live.
---

# Deployment link in the README

Whenever a repository gets a deployment link, its README must show it. Do this without being asked, as part of the deployment work.

## 1. Get the real URL

- Take it from the deploy output, the hosting provider, or the user. For a GitHub Pages project site it is normally `https://<owner>.github.io/<repo>/`, unless a custom domain is set.
- Use the stable production URL. Skip `localhost`, per-commit or per-branch preview URLs, and dashboard or admin pages.
- Never add a URL that contains a token, password or other secret. If the deployment is meant to be private and the repo is public, ask the user first.
- Check that the URL loads. If it can't be checked, say so. If the deployment failed, don't add the link yet.

When the URL is known before the first deploy (as with GitHub Pages), put the link in the README in the same change that sets up the deployment, so it doesn't need a second merge. Check it once the deploy finishes, and correct it if it is wrong.

## 2. Update the README

Put this line directly below the title and one-line description, above the first section:

```markdown
**Live app: https://example.com/**
```

- Say "Live site", "Live docs" or "Live API" if that fits better.
- If the README already has a deployment link, update it in place. Never add a second one for the same deployment.
- If the link is already correct, change nothing.
- If there are several production deployments (e.g. app and API), give each its own labelled line.
- If there is no README, create one with the project name, a one-line description and the link.
- Leave the rest of the README as it is.

## 3. Commit

Follow the `repo-protocol` skill: commit to `dev`, push, and ask before merging into `main`. Include the link when telling the user the deployment is live.
