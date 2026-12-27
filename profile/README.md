<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://carma-pr-deployments.github.io/cismet-wordmark-dark.svg">
  <img alt="cismet" height="28" src="https://carma-pr-deployments.github.io/cismet-wordmark-light.svg">
</picture>

### carma PR previews

Running previews of open pull requests in [cismet/carma](https://github.com/cismet/carma). Each PR and app gets its own repository `pr-<number>-<app>`, created by the first deploy and deleted when the PR is closed.

**[Dashboard with deploy status, QR codes and all open PRs](https://carma-pr-deployments.github.io/)**

| PR | Title | Author | Preview | Deployed |
|---|---|---|---|---|
| [#905](https://github.com/cismet/carma/pull/905) | carma API: addons in apps without a store, stadtplan first | helllth | [geoportal](https://carma-pr-deployments.github.io/pr-905-geoportal/), [stadtplan](https://carma-pr-deployments.github.io/pr-905-stadtplan/) | 2026-12-27 16:36 |
| [#904](https://github.com/cismet/carma/pull/904) | Geoportal: map and controls show at once on a reload | helllth | [geoportal](https://carma-pr-deployments.github.io/pr-904-geoportal/) | 2026-12-27 13:07 |
| [#900](https://github.com/cismet/carma/pull/900) | Feature/00899 add filter in menu | PavelOlkhovoi | [tz-leerstandsmanagement](https://carma-pr-deployments.github.io/pr-900-tz-leerstandsmanagement/) | 2026-12-21 14:16 |
| [#792](https://github.com/cismet/carma/pull/792) | Feature/00790 bug fixing on the annotations addon | PavelOlkhovoi | [geoportal](https://carma-pr-deployments.github.io/pr-792-geoportal/) | 2026-12-25 23:14 |

<details>
<summary>4 PRs still on the old shared site (until their next commit)</summary>

| PR | Title | Author | Preview |
|---|---|---|---|
| [#865](https://github.com/cismet/carma/pull/865) | carma plan: built-before-shown scenarios, new car, rim floor at the cut | helllth | [geoportal](https://cismet.github.io/carma-pr-deployments/865/geoportal/) |
| [#815](https://github.com/cismet/carma/pull/815) | Feature/0814 additive sharing of workflows | d4v3000 | [geoportal](https://cismet.github.io/carma-pr-deployments/815/geoportal/) |
| [#787](https://github.com/cismet/carma/pull/787) | Feature/0785 add routing addon | d4v3000 | [geoportal](https://cismet.github.io/carma-pr-deployments/787/geoportal/) |
| [#752](https://github.com/cismet/carma/pull/752) | #749 add feature keyboard nav addon | PavelOlkhovoi | [geoportal](https://cismet.github.io/carma-pr-deployments/752/geoportal/) |

</details>

1 open PRs have no deploy line. To get a preview, put this line into the PR description:

```
deploy: ["geoportal"]
```
