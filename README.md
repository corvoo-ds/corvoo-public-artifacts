# Corvoo

Corvoo is a design system for React applications: design tokens, themes, framework-neutral styles and accessible React components, with a documentation package that coding agents can read.

## Packages

Every package is published on npm under the `@corvoo` scope with the same version.

| Package | Contents |
|---|---|
| `@corvoo/tokens` | Design tokens, themes and schemes |
| `@corvoo/core` | Framework-neutral behavior |
| `@corvoo/core-ui` | Component styles and icons |
| `@corvoo/react` | React components |
| `@corvoo/docs` | Component catalog, guidance and the records Corvoo Companion reads |

```sh
npm install @corvoo/react @corvoo/core-ui @corvoo/tokens
```

## Corvoo Companion

Corvoo Companion is a macOS app that gives coding agents the Corvoo documentation for the version each project uses, through a local MCP server. Download it from [Releases](https://github.com/corvoo-ds/corvoo-public-artifacts/releases) (tags `companion-v*`). Builds are signed with a Developer ID and notarized by Apple.

## Releases and verification

Each design-system release (tags `v*`) carries a ZIP with every package, a `manifest.json` that lists the exact name, size and SHA-512 digest of each archive, and its detached signature `manifest.json.minisig`. The npm tarballs are the same bytes as the archives in the ZIP.

Verify a manifest with [minisign](https://jedisct1.github.io/minisign/) and one of the public keys in [KEYS.md](KEYS.md):

```sh
minisign -Vm manifest.json -P <public key>
```

Corvoo Companion performs this check before it uses any release.

## Feedback

Bug reports, feature requests and component proposals live in [corvoo-ds/corvoo-public-kanban](https://github.com/corvoo-ds/corvoo-public-kanban/issues). Search there first. Corvoo Companion can prepare and submit an issue for you after you review it. Write issues in English.

## Source

The source repository is private for now. Pull requests are not accepted yet.

## License

See [LICENSE.md](LICENSE.md). The `@corvoo/*` packages are MIT licensed. Corvoo Companion is free to use and distributed under its own terms. The Corvoo name and logo are not licensed for other uses.
