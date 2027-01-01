![Betaflight](https://raw.githubusercontent.com/betaflight/.github/main/profile/images/bf_logo.svg#gh-light-mode-only)
![Betaflight](https://raw.githubusercontent.com/betaflight/.github/main/profile/images/bf_logo_dark.svg#gh-dark-mode-only)

[![License: All rights reserved](https://img.shields.io/badge/License-All%20rights%20reserved-lightgrey.svg)](./LICENSE.md) [![Join us on Discord!](https://img.shields.io/discord/868013470023548938)](https://discord.gg/n4E6ak4u3c)

# Betaflight documentation

This repository holds the wiki and developer documentation published at [betaflight.com/docs](https://betaflight.com/docs).

- `docs/wiki`: user guides, board pages, tuning and release notes
- `docs/development`: developer documentation
- `docs/manufacturer`: hardware policy, design guidelines, connector standard and board config submission
- `docs/static`: images and files that the docs link to, served from the site root (for example `/img/...`)

Pages are Markdown or [MDX](https://docusaurus.io/docs/markdown-features/react). Some MDX pages use components from the website, such as `SpecGrid` on board pages. Copy an existing page as a starting point.

## Checks

Install Node.js 20.10 or later, then run:

```bash
npm ci
npm run check
```

This checks file names, heading title case, internal links and the signal flow diagram. Pull requests run the same checks.

## Previews

Each pull request can get a link to a preview of the site with its changes. Pull requests from maintainers get one on every push. For other pull requests, a maintainer adds the `Preview` label after reviewing the changes, and adds it again for later pushes.

## Generated pages

- `docs/development/Parameter-Group-Reference.md` and `docs/development/MSP-Protocol-Reference-Dev.md`: run `npm run pg-msp -- --firmware-path <path-to-betaflight-repo>`
- Signal flow diagram SVGs: edit `tools/signal-flow/model.mjs`, then run `npm run signal-flow`

## Contributing

Fork the repository, make your change on a feature branch and open a pull request against `master`. See [CONTRIBUTION.md](./CONTRIBUTION.md).

Contributors agree to the [Contributor Licence Agreement](./CLA.md) when they open a pull request. See [LICENSE.md](./LICENSE.md) for the licence of the content.
