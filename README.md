# Junction Docs

Hugo site for [junction.georgeff.co](https://junction.georgeff.co), built with the [hugo-book](https://github.com/alex-shpak/hugo-book) theme and deployed to Cloudflare Pages.

## Local development

```
nix develop --command hugo server
```

## Vendored theme

The theme module is vendored under `_vendor/` and committed to the repo so Cloudflare Pages can build without network access to GitHub. After changing `go.mod`/`hugo.toml` module imports, re-vendor with:

```
nix develop --command hugo mod vendor
```
