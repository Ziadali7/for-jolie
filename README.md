# For Jolie

A single-file animated canvas page — no dependencies, no build step. Deployed as a static site on Vercel.

## Deploy to Vercel

**Option A — Vercel CLI**

```bash
npm i -g vercel
vercel --prod
```

**Option B — Git**

Push this folder to a GitHub/GitLab/Bitbucket repo and import it at [vercel.com/new](https://vercel.com/new). Vercel will detect the static `index.html` automatically.

**Option C — Drag & drop**

Drag this folder onto the Vercel dashboard deploy area.

## Customize

Edit the first two constants in `index.html`:

```js
const NAME = "Jolie";
const LINES = ["In a world full of flowers,", "you are my favorite one."];
```

Tap/click anywhere on the page to replay the animation.
