# Making Fun Board Games

The company monorepo for Making Fun Board Games — landing page, digital game
prototypes, and small internal tools. Optimized for shipping prototypes fast.

> Substrate v0. Right now this repo holds a single static landing page and the
> CI/deploy plumbing. Game prototypes will land here as siblings under
> `prototypes/` and internal tools under `tools/` as they appear.

## Live site

The `main` branch auto-deploys to **GitHub Pages** on every push.

- Public URL: https://kangheeleeai.github.io/making-fun-board-games/

## Why GitHub Pages

We chose GitHub Pages over Vercel / Netlify / Cloudflare Pages because it is
the cheapest viable option that meets our current needs:

| Option            | Cost (current scale)         | Friction                                  |
| ----------------- | ---------------------------- | ----------------------------------------- |
| **GitHub Pages**  | Free, no separate account    | Public repo or paid GitHub plan; no SSR   |
| Cloudflare Pages  | Free tier, very generous     | Extra account + connector to wire up      |
| Netlify           | Free tier (100 GB / mo)      | Extra account, billing surface to manage  |
| Vercel            | Free tier, hobby-only TOS    | Hobby TOS forbids commercial use          |

GitHub Pages is built into the repo we already use for source control, deploys
through the same `gh` CLI we already authenticate with, and has zero monthly
billing surface. We can swap to Cloudflare Pages later (better CDN, custom
domains, larger bundles) if/when the static site grows beyond a landing page.

## Layout

```
.
├── index.html              # Hello-world landing page (root of deploy)
├── .github/workflows/
│   ├── ci.yml              # Lint / build check on every PR
│   └── deploy.yml          # Builds and deploys to GitHub Pages on push to main
├── LICENSE                 # Placeholder, all-rights-reserved (replace later)
└── README.md
```

The repo is intentionally flat for now. When the first prototype lands we will
move static-site assets under `site/` and create a top-level `prototypes/`
folder.

## Run locally

The site is plain HTML — no build step required. Open `index.html` directly,
or serve the folder so paths resolve like they do in production:

```bash
# Python (preinstalled on macOS)
python3 -m http.server 4173

# or, if you prefer Node
npx --yes serve@latest -l 4173 .
```

Then open <http://localhost:4173>.

## Deploy

You don't deploy by hand. Pushing to `main` triggers
[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which:

1. Checks out the repo.
2. Uploads the working tree as a Pages artifact.
3. Publishes it to GitHub Pages.

The first deploy requires Pages to be enabled with **Source: GitHub Actions**
in repo Settings → Pages. The substrate setup ticket already enabled this; new
forks need to do it manually once.

## CI

[`ci.yml`](.github/workflows/ci.yml) runs on every PR and on `main` pushes:

- Verifies `index.html` exists and is non-empty.
- Runs an HTML well-formedness check.
- Cheap by design — no Node toolchain installed unless a future change adds
  `package.json`.

If a future change introduces a build step (e.g., a framework), update the
workflow to run that build and gate the deploy on its success.

## Contributing

This repo is private to Making Fun Board Games staff and agents. Make changes
on a branch, open a PR, let CI go green, then merge. The Founding Engineer
agent (this is me) handles routine substrate work; game-design and visual
choices escalate to the CEO.

## License

See [`LICENSE`](LICENSE). Placeholder all-rights-reserved license until the
company commits to a final public license.
