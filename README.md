# kaas-landing-page

The landing page at **<https://kaas.rs/>** — the kaas logo and blurb, the
cards that lead into the kaas book, and a directory of every project in the
[kaas-rs](https://github.com/kaas-rs) organisation.

This repo owns that site: GitHub Pages and the `kaas.rs` custom domain are
configured here. It also holds the canonical copy of the **kaas-rs bar** the
two books carry (`mdbook/`, below).

## What this repo is, and isn't

It is one page. `index.html` has inline CSS and a few lines of inline JS,
with no build step and no third-party requests — open it in a browser to
preview; what you see is what deploys. `assets/kaas-logo.svg` is the logo, the
same file kaas-ui ships as `web/src/assets/kaas-logo.svg`, byte for byte; it is
the favicon too. `.github/workflows/publish.yml` copies `index.html` and
`assets/` into `_site/` and hands that to Pages.

The page used to open on an animated 3D farm (three.js and Rapier from two
CDNs). That was removed; git history has it.

It is **not** the documentation. The kaas book is a separate Pages site, built
and deployed from [kaas-rs/kaas-broker](https://github.com/kaas-rs/kaas-broker) at
<https://kaas-rs.github.io/kaas-broker/>, and the kaas-lib book likewise from
[kaas-rs/kaas-lib](https://github.com/kaas-rs/kaas-lib) at
<https://kaas-rs.github.io/kaas-lib/>. This page links to both by absolute URL.

```
kaas-rs/kaas-landing-page ──▶ kaas.rs                         (this page)
kaas-rs/kaas-broker       ──▶ kaas-rs.github.io/kaas-broker/  (the kaas book)
kaas-rs/kaas-lib          ──▶ kaas-rs.github.io/kaas-lib/     (the kaas-lib book)
```

The sites share no build, no branch, and no credential. That is deliberate,
and it is worth knowing why, because the obvious "nicer" layout — `kaas.rs/`
for this page and `kaas.rs/book/` for the book — was built first and then
removed. GitHub Pages binds a domain to exactly one repo, so serving both
halves under `kaas.rs` means one repo must hand its output to the other: an
orphan branch carrying the render, a cross-repo checkout, a PAT to trigger the
redeploy, and a cron to cover that PAT expiring. All of that machinery bought
one URL shape. Separate sites need none of it.

## The kaas-rs bar

What makes the three sites read as one is a shared bar: the kaas logo linking
home to kaas.rs, then **Broker docs**, **kaas-lib docs**, **Projects**
(`kaas.rs/#projects`) and **GitHub**, in that order, on every one of them.

- **On kaas.rs** it is the `<nav class="siteNav">` at the top of `index.html`.
- **In the books** it is `mdbook/kaas-rs-nav.js` and `mdbook/kaas-rs-nav.css`,
  which pin the same links to the top of the mdBook sidebar and add the logo
  to the menu bar. Each book carries a byte-for-byte copy as
  `docs/kaas-rs-nav.js` and `docs/kaas-rs-nav.css`, loaded through its
  `book.toml` (`additional-js`, `additional-css`), plus the logo as
  `docs/theme/favicon.svg`. The script works out which book it is in from
  the book's own repository link, so the two copies stay identical.

These are copies, not a shared dependency: nothing fetches them at runtime,
so each site still deploys on its own. The cost is that a change is three
edits. Change the links here first, in both files, then copy `mdbook/*` into
`kaas-broker/docs/` and `kaas-lib/docs/`.

Links between the kaas-rs sites open in the same tab, because each has the
bar to get back. Links to GitHub open in a new tab, because GitHub has no way
back.

## What spans the repos

The cards here deep-link to `index.html` and `getting-started.html` in the
kaas book. Because those links are absolute and cross-origin, nothing here can
detect a rename on the kaas side — the link would simply start 404ing. So
kaas's CI asserts both pages keep building, and that check is the only guard
on it. If you add a card pointing at a new book page, add it to that check too
(the `docs` job in kaas's `.github/workflows/ci.yml`).

The other way, the books' bar links to `https://kaas.rs/#projects`. Rename
that `id` and the link lands at the top of the page instead.

## The project directory

Below those cards, "The kaas-rs projects" has one card per repository in the
org: kaas-broker, kaas-lib, kaas-ui, and the two canaries sharing a card. It
links only to repo roots and docs-site roots, never deep pages, so nothing
there needs a guard like the one above.

It is written by hand, though, so it does not notice a new repository. When
one is added to the org, give it a card, or this page quietly stops being the
index of the project. `gh repo list kaas-rs` is the list to compare against.
A new repo with its own docs site belongs in the kaas-rs bar too.

## License

Apache-2.0, same as kaas.
