# co-creative.github.io

Landing page of the co-creative open-source .NET libraries, served by GitHub Pages at https://co-creative.github.io/.
A single static `index.html`. Jekyll only copies the files; `_config.yml` keeps this file and the backlog off the site, so
don't add `.nojekyll` again: it would publish them.

[BACKLOG.md](BACKLOG.md) has the ideas for new libraries.

Library sites: [netgraph](https://co-creative.github.io/netgraph/) (was graph), [netcsv](https://co-creative.github.io/netcsv/),
[netdata](https://co-creative.github.io/netdata/) (was yadal), [netdiff](https://co-creative.github.io/netdiff/) (was
diff-match-patch) and [netdocs](https://co-creative.github.io/netdocs/) (was netpdf). They moved here from
jhgbrt.github.io, which now redirects (its `404.html` maps every old library path to the same path here); this site's
`404.html` maps the old names to the new ones.

The section "For coding agents" points to the plugin marketplace, [co-creative/plugins](https://github.com/co-creative/plugins).
`kit announce` (co-creative/library-kit) gives a new library a card, a section, a link in the footer and its name in the list of
skills, each before a `<!-- kit:... -->` marker in `index.html`: keep those. It never changes them afterwards, so improve them by hand.

The library sites share their theme through `CoCreative.DocSite` (co-creative/library-kit). The `:root` design tokens
at the top of `index.html` are the same values as the theme's `site.css`: change a colour in both places. The mark is
the co-creative mark from co-creative-ui (`wwwroot/logos/co-creative-mark.svg`).

## Shared design system: external links

GitHub and NuGet links use 40 × 40 px icon-only links on the right of the header or action row. Use the shared
outlined icons, 8 px corners, the design-system border and accent hover colours, a visible keyboard focus indicator,
and an accessible name and tooltip identifying the destination. Keep the links available at narrow widths.
