<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://carma-pr-deployments.github.io/cismet-wordmark-dark.svg">
  <img alt="cismet" height="28" src="https://carma-pr-deployments.github.io/cismet-wordmark-light.svg">
</picture>

### carma PR previews

Running previews of open pull requests in [cismet/carma](https://github.com/cismet/carma). Each PR and app gets its own repository `pr-<number>-<app>`, created by the first deploy and deleted when the PR is closed.

**[Dashboard with deploy status, QR codes and all open PRs](https://carma-pr-deployments.github.io/)**

| PR | Title | Author | Preview | Deployed |
|---|---|---|---|---|
| [#908](https://github.com/cismet/carma/pull/908) | carmaTwin, apps sorted by city, 13 playgrounds retired | helllth | [geoportal](https://carma-pr-deployments.github.io/pr-908-geoportal/) | 2026-12-29 12:48 |

To get a preview, put this line into the PR description:

```
deploy: ["geoportal"]
```
