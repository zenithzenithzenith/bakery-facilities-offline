# Third-party notices

The MIT license in `LICENSE` covers the source written for this project: the
page layout, copy, component structure and the animation / interaction logic in
`index.html`.

It does **not** cover the components and assets listed below. Each keeps its own
license, which continues to apply on copy, modification or redistribution.

## Inlined code (bundled into `index.html`)

| Component | Version | License |
| --- | --- | --- |
| React, ReactDOM | 18.3.1 | MIT |
| GSAP | 3.15.1 | GSAP Standard License (https://gsap.com/standard-license) |
| GSAP ScrollTrigger, SplitText | 3.15.1 | GSAP Standard License |
| @gsap/react | 2.1.2 | MIT |
| Lucide icons | current | ISC |
| lottie-web (animation runtime) | current | MIT |
| Tailwind CSS (reset + utilities) | 4.x | MIT |

GSAP is free to use commercially but is **not** MIT-licensed. Keep the
`@license` headers intact and do not relicense those sections under MIT.

The Lottie animations (`__LOTTIE_DATA` in `index.html`) are authored for this
page; they are not third-party animation files.

## Fonts

All bundled fonts are Google Fonts families under the SIL Open Font License 1.1.
Full license text sits next to the font files in `fonts/`.

| Font | Files | License |
| --- | --- | --- |
| Instrument Serif | `fonts/instrument-serif-*.woff2` | OFL 1.1, see `OFL-InstrumentSerif.txt` |
| Luxurious Script | `fonts/luxurious-script-*.woff2` | OFL 1.1, see `OFL-LuxuriousScript.txt` |
| Manrope | `fonts/manrope-*.woff2` | OFL 1.1, see `OFL-Manrope.txt` |
| Open Sans | `fonts/open-sans-*.woff2` | OFL 1.1, see `OFL-OpenSans.txt` |

## Media

`media/gallery-1.jpg` … `gallery-7.jpg`, `media/partnering-bg.jpg` and
`media/hero-1.mp4` … `hero-3.mp4` were generated for this repository with AI
image and video models, from prompts written for the page, and are released under
the same MIT terms as the code. No supplied stock photography or footage is
bundled.

The stills were cropped to the sizes the layout expects (640×359 … 1280×948) and
the hero clips are 12 s, 24 fps, 1920×1080 — the first one is softer than a
purpose-shot 4K plate would be, because the model renders at 720p and the file is
its 1080p export.
