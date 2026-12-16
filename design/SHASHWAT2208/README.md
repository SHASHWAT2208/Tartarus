# TARTARUS UI/UX — SHASHWAT2208

Submission for [Issue #6](https://github.com/opencodeiiita/Tartarus/issues/6).

## Included

- Landing/upload
- Analysis in progress
- Results with tool cards, bit-plane grid, hex view, and downloads
- History
- Wiki article
- Cheatsheet
- 404/error
- Rate-limited state
- Desktop frames at `1440 × 900`
- Mobile frames at `390 × 844`
- Components, light mode, and night mode
- Tool states: running, found, nothing, error, timeout

Open `index.html` for the complete interactive design reference.

Individual export URLs use `index.html?screen=<name>&size=<desktop|mobile>`.

| Screen name | Screen |
|---|---|
| `landing` | Landing/upload |
| `progress` | Analysis in progress |
| `results` | Results |
| `history` | History |
| `wiki` | Wiki article |
| `cheatsheet` | Cheatsheet |
| `error` | 404/error |
| `limited` | Rate-limited |
| `components` | Components |

## Design rationale

The paper-and-ink system makes the interface feel archival and forensic rather than playful. Crimson is reserved for primary actions and findings; amber communicates active or delayed work; muted gray communicates no result. The brush-circle loader gives the analysis state a distinctive identity. Dense forensic information collapses into cards on mobile, while desktop layouts expose comparison views and downloads.

## Figma

A public view-only Figma source link is not available through this environment. The `index.html` prototype and exported PNG/SVG files provide the repository-ready design source. Replace or add the Figma link here once the contributor publishes the Figma file.

## Files

- `index.html` — interactive screen reference
- `tokens.md` — design tokens
- `exports/` — PNG exports
- `components.svg` — components page vector export
