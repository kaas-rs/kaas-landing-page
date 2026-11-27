# kaas-landing-page

The landing page at **<https://kaas.rs/>** — the animated hero, the blurb, the
cards that lead into the kaas book, and a directory of every project in the
[kaas-rs](https://github.com/kaas-rs) organisation.

This repo owns that site: GitHub Pages and the `kaas.rs` custom domain are
configured here.

## What this repo is, and isn't

It is one file. `index.html` has inline CSS and JS and a `data:` URI favicon,
with no build step — open it in a browser to preview; what you see is what
deploys. `.github/workflows/publish.yml` copies it into `_site/` and hands
that to Pages.

It is not, however, request-free: the hero pulls **three.js r128** from cdnjs
and **Rapier 0.14** from jsdelivr at runtime. So the animation depends on two
third-party CDNs being up and on the visitor not blocking them, and the page
is pinned to whatever those URLs keep serving. Vendoring both would remove
that dependency at the cost of ~2.6 MB in-repo.

It is **not** the documentation. The kaas book is a separate Pages site, built
and deployed from [kaas-rs/kaas-broker](https://github.com/kaas-rs/kaas-broker) at
<https://kaas-rs.github.io/kaas-broker/>, and the cards here link to it by absolute
URL.

```
kaas-rs/kaas-broker       ──▶ kaas-rs.github.io/kaas-broker/  (the book)
kaas-rs/kaas-landing-page ──▶ kaas.rs                         (this page)  ──links──▶
```

The two sites share no build, no branch, and no credential. That is
deliberate, and it is worth knowing why, because the obvious "nicer" layout —
`kaas.rs/` for this page and `kaas.rs/book/` for the book — was built first and
then removed. GitHub Pages binds a domain to exactly one repo, so serving both
halves under `kaas.rs` means one repo must hand its output to the other: an
orphan branch carrying the render, a cross-repo checkout, a PAT to trigger the
redeploy, and a cron to cover that PAT expiring. All of that machinery bought
one URL shape. Two sites need none of it.

## The one thing that spans both repos

These cards deep-link to `index.html` and `getting-started.html` in the book.
Because those links are absolute and cross-origin, nothing here can detect a
rename on the kaas side — the link would simply start 404ing. So kaas's CI
asserts both pages keep building, and that check is the only guard on it. If
you add a card pointing at a new book page, add it to that check too
(the `docs` job in kaas's `.github/workflows/ci.yml`).

## The project directory

Below those cards, "The kaas-rs projects" has one card per repository in the
org: kaas-broker, kaas-lib, kaas-ui, and the two canaries sharing a card. It
links only to repo roots and docs-site roots, never deep pages, so nothing
there needs a guard like the one above.

It is written by hand, though, so it does not notice a new repository. When
one is added to the org, give it a card, or this page quietly stops being the
index of the project. `gh repo list kaas-rs` is the list to compare against.

## License

Apache-2.0, same as kaas.
