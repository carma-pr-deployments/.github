<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://carma-pr-deployments.github.io/cismet-wordmark-dark.svg">
  <img alt="cismet" height="28" src="https://carma-pr-deployments.github.io/cismet-wordmark-light.svg">
</picture>

### carma PR previews

Running previews of open pull requests in [cismet/carma](https://github.com/cismet/carma). Each PR and app gets its own repository `pr-<number>-<app>`, created by the first deploy and deleted when the PR is closed.

**[Dashboard with deploy status, QR codes and all open PRs](https://carma-pr-deployments.github.io/)**

| PR | Title | Author | Preview | Deployed |
|---|---|---|---|---|
| [#871](https://github.com/cismet/carma/pull/871) | geoportal 1.5 | d4v3000 | [geoportal](https://carma-pr-deployments.github.io/pr-871-geoportal/) | 2026-12-01 20:12 |

<details>
<summary>9 PRs still on the old shared site (until their next commit)</summary>

| PR | Title | Author | Preview |
|---|---|---|---|
| [#865](https://github.com/cismet/carma/pull/865) | carma plan: built-before-shown scenarios, new car, rim floor at the cut | helllth | [geoportal](https://cismet.github.io/carma-pr-deployments/865/geoportal/) |
| [#822](https://github.com/cismet/carma/pull/822) | Add Classic and NG oblique imagery viewing to Geoportal | mxfh | [geoportal](https://cismet.github.io/carma-pr-deployments/822/geoportal/), [stories](https://cismet.github.io/carma-pr-deployments/822/stories/) |
| [#815](https://github.com/cismet/carma/pull/815) | Feature/0814 additive sharing of workflows | d4v3000 | [geoportal](https://cismet.github.io/carma-pr-deployments/815/geoportal/) |
| [#792](https://github.com/cismet/carma/pull/792) | Feature/00790 bug fixing on the annotations addon | PavelOlkhovoi | [geoportal](https://cismet.github.io/carma-pr-deployments/792/geoportal/) |
| [#787](https://github.com/cismet/carma/pull/787) | Feature/0785 add routing addon | d4v3000 | [geoportal](https://cismet.github.io/carma-pr-deployments/787/geoportal/) |
| [#752](https://github.com/cismet/carma/pull/752) | #749 add feature keyboard nav addon | PavelOlkhovoi | [geoportal](https://cismet.github.io/carma-pr-deployments/752/geoportal/) |
| [#672](https://github.com/cismet/carma/pull/672) | Feature/0671 add wms requests to implicit feature selection | d4v3000 | [geoportal](https://cismet.github.io/carma-pr-deployments/672/geoportal/) |
| [#541](https://github.com/cismet/carma/pull/541) | add clipping support for models | mxfh | [geoportal](https://cismet.github.io/carma-pr-deployments/541/geoportal/) |
| [#472](https://github.com/cismet/carma/pull/472) | Fix/00459 measurements touch bug snapping v2 | helllth | [geoportal](https://cismet.github.io/carma-pr-deployments/472/geoportal/), [lagis-desktop](https://cismet.github.io/carma-pr-deployments/472/lagis-desktop/) |

</details>

2 open PRs have no deploy line. To get a preview, put this line into the PR description:

```
deploy: ["geoportal"]
```
