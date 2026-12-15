# Teen Bible Academy — Brand & Website Style Guide

Use this for the TBA website (teenbibleacademy.org), TBA graphics, slides, social posts and printed pieces.
TBA has its own look, separate from the Bread of Life Church (BOL) brand. Colors come from the TBA logo.

## Logo
- File: `images/logo.png` (TBA crest: graduation cap, open book, laurel wreath). Original files are in Drive: TBA logo folder.
- Use on light backgrounds (cream or white). Don't recolor, stretch, or add effects.

## Colors

| Name | Hex | Use |
|---|---|---|
| TBA Gold | `#FDB813` | Highlights, main buttons, tags, step numbers. Text on gold is Ink Deep, never white. |
| Slate Blue | `#4B6691` | Big numbers, accent cards, the CTA panel, links on hover, borders (at 70%: `rgba(75,102,145,.7)`). White text OK. |
| Ink (logo gray) | `#58585A` | Body text and headings. Never pure black. |
| Ink Deep | `#434345` | Text on gold, strongest headings. |
| Gray | `#5E5E60` | Secondary text. |
| Muted | `#6B6B6E` | Small labels and notes. |
| Cream | `#F6F2E8` | Page background. |
| Sand | `#E9E2D1` | Soft cards, photo placeholders. |
| Sand Panel | `#EEE6D3` | Tinted section panel (Program). |
| Blue Mist | `#E4EAF3` | Tinted section panel (Photos). |
| Line | `#DCD3BE` | Dividers, input borders. |
| Charcoal Band | `#4A4A4C` | Dark sections (ticker band, "A day at TBA"). Cream or white text, gold eyebrows. |

Rules
- Cream page, white cards. Gold is for small, important things; slate blue is the cool counterweight.
- Never put white text on gold.
- Alternate sections: plain cream → tinted rounded panel (sand, blue mist, or charcoal) → plain cream.

## Type
- Headings: **Montserrat** 700–800 (fallbacks: Avenir Next, system-ui). Letter-spacing −0.01em (−0.02em on very large text), line-height 1.1.
- Body: **Inter** 400–600 (fallbacks: system-ui, Segoe UI). 17 px on the web, line-height 1.6.
- Eyebrows: Inter 700, 13 px, uppercase, letter-spacing 0.1em, Slate Blue (Gold on dark).
- Big statement text: Montserrat 800, up to 76 px.
- Avoid squeezed headline fonts. Earlier feedback: tight, heavy display type looked "smashed together."

## Shapes & components
- Corner radius: 28 px for cards, 40–48 px for section panels, full pill for buttons and tags.
- Buttons: Gold (primary), Ink (dark), or outline. 48 px tall minimum.
- Tags: Gold pill with Ink Deep text (for example "Local trip · Branson, MO").
- Price cards: white, thin Slate Blue border, price with "/ 3 weeks", plus an "only $X a week" pill.
- Photo cards: rounded 24 px, slightly tilted (±1.2°), frosted caption pill.
- Unconfirmed content: yellow dashed highlight (`.tbd`), to be removed before launch.

## Motion
- Fade-and-rise on scroll, words that light up in the statement, count-up numbers, panels that grow in. Easing `cubic-bezier(.2,.7,.2,1)`.
- Everything respects "reduce motion" on the visitor's device.
- Photo carousel: free swiping on phones, with no snap on touch screens (snap made swipes stick on iPhone).

## Voice
- Warm, direct, a little playful for teens; clear and specific for parents. Short sentences.
- Say "TBA" or "Teen Bible Academy". Students are "teens" or "students".

## Website files
- Repo: github.com/breadoflifemo/teenbibleacademy (GitHub Pages).
- Styles: `styles.css`. After changing it, bump `styles.css?v=N` in every page so phones load the new version.
- Gallery photos: `images/gallery/NN.jpg`, long edge 1600 px, JPEG quality about 80. Captions are in the `GALLERY` list near the bottom of `index.html`.
- Trip photos: `images/trip-daniel.jpg` (DANIEL media-kit art), `images/trip-chosen.jpg`.
