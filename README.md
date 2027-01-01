# go-net-dns.github.io

The landing page of the [go-net-dns](https://github.com/go-net-dns) organisation,
published at <https://go-net-dns.github.io/>.

## Layout

| Path | What it holds |
| --- | --- |
| `hugo.toml` | The repository cards (`[[params.repos]]`), the mantra strip and the brand colours |
| `layouts/index.html` | The page |
| `static/img/logo.svg` | The logo; `static/favicon.svg` is a copy of it |

The design comes from the Hugo module
[landingkit](https://github.com/go-fleettools/landingkit), at the version
`go.mod` pins. The `[params.brand]` block is generated, not edited:

```sh
landingkit brand static/img/logo.svg
```

## Build

Go and Hugo are needed.

```sh
hugo server
```

A push to `main` deploys the page with GitHub Pages.

## Keeping it true

A card states the newest tag of its repository, so a release changes `status` in
`hugo.toml`. No licence is stated for the organisation, and the "Digital Commons"
band is off, until every repository has a licence file.

The terminal block in the hero is the output of a program compiled against
`dnsname` v0.1.0, not text typed by hand.
