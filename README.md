# Airport (שדה תעופה): Arabic version — REVIEW

The Arabic build of the lomda for the Arabic reviewer's round in the QA system.

- **Voice and videos (2026-12-17).** The 12 recordings (screen narrations, Matan's readings on screen 3) are the Arabic voice. The four
  videos are the final Arabic videos `AIRPORT_ARAB_PARTn_V1.mp4` (animation + voice). The caption cues (`data-t` / `data-end`) and the
  screen 13 chart timing follow the position of each voice line inside each video's audio (chart: the cut to the close-up at 15.04 s).
- Hebrew source: `methodica-stem/MOE_Stem_Math_AIRPORT_he` at `87af7ce` (the approved Hebrew).
- `index.html`, `script.js` and `styles.css` come from the Hebrew lomda; `styles.css` is identical to the Hebrew. The Arabic
  is written into `index.html`, `script.js` and the bar-chart applet (`assets/app/graph.html`); `style-ar.css` and
  `fonts-ar.css` (Calibri) adapt the layout to Arabic.
- No Hebrew is painted into the pictures or the videos: `ASSET_LOCALIZATION.md`.
- This repo is **generated** by the Arabic workspace (`Documents/STEM/שדה תעופה/ערבית/rebuild-ar.sh`). Do not edit the files
  here: correct the translation or the style files in the workspace and rebuild.
