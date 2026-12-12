# Package sources

*Last updated: 2026-12-12*

> Where wod packages and images are published and restored: GitHub Actions publishes, GitHub Packages serves.

## Ranking

| Rank | Source | Role |
|---|---|---|
| 1 | GitHub Packages — `nuget.pkg.github.com/{owner}` · `npm.pkg.github.com` · `ghcr.io` | the only registry for wod packages and images |
| 2 | nuget.org · npmjs | third-party packages only; no wod package is mirrored there yet |

- must build and publish every package and image only from a GitHub Actions workflow, never from a workstation.
- must not mirror wod packages to nuget.org or npmjs while they are prototypes; the mirror is built later
  (developer, 2026-12-12).

---

## Publish

- must push each version to GitHub Packages with the workflow's `GITHUB_TOKEN` (`packages: write`); the repo
  stores no token.
- must push images to `ghcr.io/{owner}/{repo}/{image}` only.
- must give an npm package its owner's scope — GitHub Packages accepts `@{owner}/{name}` only.

---

## Restore

| Consumer | wod packages from | third-party packages from |
|---|---|---|
| wod repo — SDK, domain, product, venture | GitHub Packages, one source per owner | nuget.org · npmjs |

- must map each owner's package prefix to that owner's feed by NuGet package source mapping; `*` maps to nuget.org.
- may map a prefix to both its feed and nuget.org during a registry move, until every consumer re-pins.
- must route each npm scope by one `@{owner}:registry=https://npm.pkg.github.com` line in `.npmrc`.

---

## Auth

- GitHub Packages needs a token to restore, public packages included: a token with `read:packages`, or
  `GITHUB_TOKEN` in Actions; the `gh` OAuth token works (registry eval, 2026-12-11).
- must read the token from the env var `WOD_PACKAGES_TOKEN`: the repo `NuGet.config` credential holds
  `%WOD_PACKAGES_TOKEN%`, the repo `.npmrc` holds `//npm.pkg.github.com/:_authToken=${WOD_PACKAGES_TOKEN}`.
- must keep the token value out of every repo file; a repo holds the reference only.
- local: the shell exports `WOD_PACKAGES_TOKEN` from the keychain.
- CI: the org secret `WOD_PACKAGES_TOKEN`; a caller in another org passes it to `wod-platform.pipelines` by name.
- Docker: `RUN --mount=type=secret,id=wod_packages_token,env=WOD_PACKAGES_TOKEN`, never a build arg or a layer.
