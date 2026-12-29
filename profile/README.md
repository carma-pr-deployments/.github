<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://carma-pr-deployments.github.io/cismet-wordmark-dark.svg">
  <img alt="cismet" height="28" src="https://carma-pr-deployments.github.io/cismet-wordmark-light.svg">
</picture>

### carma PR previews

Running previews of open pull requests in [cismet/carma](https://github.com/cismet/carma). Each PR and app gets its own repository `pr-<number>-<app>`, created by the first deploy and deleted when the PR is closed.

**[Dashboard with deploy status, QR codes and all open PRs](https://carma-pr-deployments.github.io/)**

No pull request has a preview right now.

<details>
<summary>1 PRs still on the old shared site (until their next commit)</summary>

| PR | Title | Author | Preview |
|---|---|---|---|
| [#910](https://github.com/cismet/carma/pull/910) | Stadtplan: Claude can steer the map | helllth | [stadtplan](https://cismet.github.io/carma-pr-deployments/910/stadtplan/), [geoportal](https://cismet.github.io/carma-pr-deployments/910/geoportal/) |

</details>

To get a preview, put this line into the PR description:

```
deploy: ["geoportal"]
```
