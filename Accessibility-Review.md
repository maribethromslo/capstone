# Badges of Honor accessibility review

Reviewed November 30, 2026. Scope: the updated home page and Bibliography page, using the latest delivered home-page code, existing site styles and script, and the three selected prototype images.

## Results

- All 34 home-page HTML images have nonempty alt descriptions. The bibliography has no HTML images. The two meaningful SVG wordmarks have accessible names; carousel arrow SVGs and color swatches are decorative and hidden from assistive technology.
- axe-core 4.10.3: zero detected WCAG A/AA violations on both pages at 1440px and 390px, including available WCAG 2.1 and 2.2 rules. Expandable content was opened during scanning.
- Browser interaction checks passed: skip-link focus destination, hero carousel buttons and arrow keys, field journal buttons and arrow keys, process step selection by focus/click, feedback accordion, and keyboard opening of the poem transcript.
- No JavaScript runtime errors during the interaction checks.
- No horizontal page overflow at 320, 390, 768, or 1440 CSS pixels on either page. The 320px test also checks narrow-width reflow; this was not a full browser-zoom or text-spacing audit.
- Static checks found no duplicate IDs or broken same-page anchor targets on either page.

## Changes made

- Added the embroidered breathing patch, holographic sticker, and leather-patch hat to Prototypes with descriptive alt text and captions.
- Improved the journal image descriptions.
- Added an expandable HTML transcript of Rainbow, transcribed from the existing poem graphic, so its text is available beyond the image.
- Corrected contrast for secondary text and research step numbers.
- Added supported group roles for labeled image-comparison and carousel-dot containers.
- Added a screen-reader heading for The Why and made skip links focus the main content.
- Added a label for dynamically populated dialogs and stronger visible focus styles.
- Disabled motion for reduced-motion preference and allowed headline wrapping when needed for reflow.
- Changed the mobile navigation to wrap horizontally and scroll with the document, preventing a tall sticky header from covering content.
- Explore the project now targets The Why, which is Section 01 after renumbering.

## Remaining manual checks

Automated checks are not a guarantee of accessibility or WCAG conformance. axe left contrast checks incomplete for the hero gradient and a few elements affected by clipped imagery or sticky positioning. The hero foreground colors were checked against both gradient endpoint colors; the selected dark green and secondary text colors exceed 4.5:1 at the darkest endpoint. Prototype layouts and the mobile identity section were visually inspected.

A complete assistive-technology review is still needed with VoiceOver or NVDA, including reading order, carousel announcements, image-description usefulness, text spacing and browser zoom. Detailed journal-page text remains within the artwork; the alt descriptions summarize those pages rather than reproducing every printed prompt. Verify any essential journal instructions are also available as HTML if the site will be used as a working journal rather than a portfolio display.

## Install

Replace index.html, style.css, script.js, and bibliography.html. Add the three included WebP files to the existing assets folder. Preserve all other existing assets and bibliography.css. No deployment was performed.
