# Website

This website is built using [Docusaurus 2](https://docusaurus.io/), a modern static website generator.

### Installation

```
$ yarn
```

### Local Development

```
$ yarn start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

### Build

```
$ yarn build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

### Deployment

The `production` branch is deployed to GitHub Pages by GitHub Actions. To publish
a release, push or merge changes to `production`; the workflow builds the site
and publishes the `build` directory. You can also start the workflow manually
from the Actions tab by selecting the `production` branch.

The site uses the custom domain `bedwars.pulsar.ltd`. In Cloudflare, create a
`CNAME` record for `bedwars` pointing to `ashlynorsomethin.github.io`. Once the
Pages deployment is enabled, confirm the custom domain in the repository's
Pages settings and wait for its HTTPS certificate to be issued.
