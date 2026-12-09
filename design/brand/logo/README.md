# Yolo Labz mark: canonical files

| File | Role | SHA-256 |
| --- | --- | --- |
| `gremlin-typing.svg` | canonical common SVG, 804 x 770, no `<title>` | `bb94717462fdf75a7bf7d172e42982439c5739a6f09eebae299bd4e43e39c330` |
| served copies | the same bytes with one `<title>` inserted after the `<svg>` open tag | `c2b03a98965eee0353cf47e8c0d1648e716847597cc38037d396822a4dc96760` |

The served portfolio hero is the title-derived copy. The derivation is pinned in the portfolio's
`qa/brand-candidate/scripts/preflight.mjs` (`schema: yl-svg-title-derivation/v1`,
`transform: insert-title-after-svg-open/v1`, `originalPath: qa/brand-candidate/fixtures/approved-common-svg.bytes`).

Use the common file as the source for every new consumer and derive the served copy; do not edit paths.

## Superseded

`gremlin-typing-v6.svg` (SHA-256 `a53011e8754692653294a7476db7363ba43c3f4f6524e70a5989d3c359bf77db`) is the
23/11 v6 mark. The portfolio QA fixtures carry it as `obsolete_org_pr73_svg.bytes`. It is removed from this
branch in favour of the canonical common SVG.

The 23/11 `usage-backgrounds.png` sheet rendered the v6 mark and is removed with it. A new sheet must be
rendered from `gremlin-typing.svg` before any consumer relies on it.
