# Bakery Facilities — B2B landing page

**Live demo:** https://zenithzenithzenith.github.io/bakery-facilities-offline/

A one-page site for a fictional supplier of bakery equipment and ingredients.
Full-bleed hero footage, four capability cards with Lottie animations (sourcing,
food safety, efficiency, support), a gallery, and a partner section.

Everything is compiled into a single `index.html`: the CSS, the React runtime,
the animation code and the Lottie JSON all live inline, so the page runs with no
build step and no network requests.

## Run

Double-click `index.html`, or serve the folder with any static server.

## Structure

| Path | Contents |
| --- | --- |
| `index.html` | markup, inlined CSS/JS, Lottie data, the page's own animation logic |
| `fonts/` | Instrument Serif, Luxurious Script, Manrope, Open Sans + OFL texts |
| `media/` | hero video, gallery photography, partner-section background |

## Tech

React 18.3.1 · GSAP 3.15.1 with ScrollTrigger, SplitText and `@gsap/react` · Lucide
icons · lottie-web · Tailwind-style utility CSS.

## Fonts

Four Google Fonts families, all SIL OFL 1.1. License texts sit next to the font
files (`fonts/OFL-*.txt`).

## License

Code is MIT — see [LICENSE](LICENSE).

Bundled libraries, fonts and photography are covered separately in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). GSAP is *not* MIT-licensed;
the media and Lottie-authored visuals are not MIT-licensed either — supply your
own photography and video if you reuse this page.
