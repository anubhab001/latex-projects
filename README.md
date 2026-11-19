# latex-projects

LaTeX templates, one folder each.

## ticket

Printable tickets with a numbered counterfoil, two copies per ticket on A4: `river-side-walk.tex` and `botanical-garden-visit.tex`. Each file sets the event (title, date, time, place, price, serial numbers, organization) in a few `\def` lines at the top, and `ticket-common.tex` holds the shared layout. The icons are TikZ drawings in `icon-river.tex` and `icon-garden.tex`.

```
cd ticket
pdflatex river-side-walk.tex
```

It needs the `ticket`, `fontawesome` and `draftwatermark` packages.

![River side walk](ticket/river-side-walk-preview.png)

## Acknowledgement

The templates were written by hand; Claude (Anthropic) helped only with cosmetic changes.
