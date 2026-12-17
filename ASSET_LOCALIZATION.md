# Airport (שדה תעופה) — media and artwork for the Arabic version

Checked 2026-11-29 against the Hebrew at `87af7ce` (`image_text.py usage/sheet`, contact sheets in `qa/sheets/`; video frame scan every 2.5 s in `qa/video-frames/`).

## Hebrew painted into pictures

None. The 28 pictures (backgrounds, posters, city cards, flags, plane, suitcase, UI buttons) carry no readable Hebrew; the suitcase tag has only a plane icon and a barcode. Nothing for the review layer.

## Hebrew in the videos

No on-screen Hebrew text in the four videos. The screen 13 bar chart is drawn live over the video by the lomda (its labels are in the XLIFF).

## Voice to produce in Arabic (from the translated text)

| Screen | File(s) | Source of the Arabic text |
|---|---|---|
| 1 | `AIRPORT_ARAB_PART1_V1.mp4` (video) | captions AIRPORT-01-001…022 |
| 2, 6, 10, 12, 16 | `screen2/6/10/12/16_narration.mp3` | the screen text (AIRPORT-02, -06, -10, -12, -16) |
| 3 | `Matan_<City>_Question.mp3` (4) | the card readings AIRPORT-03-007/010/013/016 (three deliberately wrong) |
| 3 | `Matan_<City>_Feedback.mp3` (3; Tokyo reuses Question) | the right readings AIRPORT-03-022/026/028 |
| 4 | `AIRPORT_ARAB_PART2_V1.mp4` | captions AIRPORT-04 |
| 13 | `AIRPORT_ARAB_PART3_V1.mp4` | captions AIRPORT-13 (the chart starts at the cut to the close-up, 15.04 s in the Arabic video) |
| 19 | `AIRPORT_ARAB_PART4_V1.mp4` | captions AIRPORT-19 |

The caption lines follow the Hebrew line order (track elementary-math, 2026-11-30: its reviewer puts a condition, time or purpose clause first). The Arabic videos are produced from the Arabic lines.

The loop clips (`screen2/6/10/16_animated.mp4`) are muted pictures: they stay.
