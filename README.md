# KORSUN · Artist website design review

Source snapshot for Claude. Branch `redesign-onyx` is for design review only. Keep it separate from production. Do not merge the snapshot into main. The production tree, domain, hosting metadata and deployment workflows are intentionally omitted.

## Compare the five designs

Run `python3 -m http.server 8080 --bind 127.0.0.1 --directory designs` from this checkout, then open a local URL. No install or build is required.

| Concept | Local path | Files |
| --- | --- | --- |
| Ensemble | http://127.0.0.1:8080/ | [index.html](designs/index.html) |
| Solo | http://127.0.0.1:8080/?solo | Same file, body class solo |
| Onyx | http://127.0.0.1:8080/onyx.html | [onyx.html](designs/onyx.html), [night.css](designs/night.css), [matte.css](designs/matte.css) |
| Nocturne / Forest | Use the bottom switch in Onyx | Nocturne disables matte.css. Forest disables both external stylesheets. |

CSS and player JS are also embedded in the HTML files. [Images](designs/img) are bundled. The five audio samples stream from https://korsunmusic.com/audio/ and require internet access. The bottom switch is only for comparing prototypes.

## Design brief

Prioritize Ensemble and Solo. Compare with the current homepage on the main branch. Keep the classic serif lettering, matte black, deep green, walnut and warm brass. Give orchestration a clear place alongside film music and original releases. Keep the artist portrait secondary. The next exploration could feature a high-quality mandolin detail, restrained portrait treatment and subtle section transitions with reduced-motion support. These are ideas for review, not changes already applied.

Check narrow phone widths, keyboard navigation, audio controls, collapsible sections and the clarity of the contact path for film directors. Keep edits on a design branch. No deployment requested.

## Photo sources

- [String section](https://www.pexels.com/photo/women-playing-violin-in-sn-orchestra-7097454/)
- [Orchestral parts](https://www.pexels.com/photo/a-person-playing-violin-7095719/)
- [Violin detail](https://www.pexels.com/photo/close-up-of-a-violin-bridge-highlighting-strings-34613838/)

Other assets come from KORSUN's existing designs. No license to reuse the artist's recordings, branding or photographs is granted by this review snapshot.
