# AEIOU-Sensor-Data-Archive

A dated, immutable record of playing the two compositions. AEIOU (2026), a solo piece for my self-made musical instrument, the Brushing Interface. Setting up, Playing, and Drawing AEIOU (2026), a solo performance for the Brushing Interface, a self-made novel musical instrument, webcam, chalk, soldering iron, and plastic bag.
 
This repository holds the session files produced by a chalk-on-sensor-grid instrument. Each file is one sitting. Nothing here is edited after it is written.

---

## What the files are

The instrument is a 14×16 grid of force-sensitive resistors, played with a writing or drawing tool. While playing, the system measures position, pressure, contact area, and their rates of change, and retains only those gestures sufficiently unlike anything already recorded. At the end of a session, whatever was retained is written to `session/` as a dated JSON file.
 
Filenames are `YYYY-MM-DD_HHMMSS.json`. The date is the record; the time is only there so two sessions in one day cannot collide. In special occasions, such as a performance or a archive recording, it may have additional info to the text file name. 

## What a file contains
FluCoMa `DataSet` format — a `cols` count and a `data` object mapping point IDs to arrays of ten numbers.

| Column | Meaning |
|---|---|
| 0 | x position on the grid |
| 1 | y position |
| 2 | speed, smoothed |
| 3 | active sensor count |
| 4 | total pressure |
| 5 | pressure per active cell |
| 6 | rate of pressure change |
| 7 | rate of contact-area change |
| 8 | days since the Unix epoch |
| 9 | a fixed random draw, 0–1 |

Columns 0–7 are what the instrument listens to. Columns 8 and 9 are archival.

**Column 9 deserves an explanation.** Each point receives one random number when it is first stored, and that number never changes. Sessions decay with age when they are drawn back into the working model — a session contributes half its points after five years — and the decay is applied by keeping every point whose draw falls below the current keep probability. Because the draw is fixed, the same session always yields the same subset. The model is reproducible given a date rather than different on every rebuild.
 
**Values are scaled.** Every number in columns 0–7 has passed through a robust scaler fitted once, early, and frozen. `scaler.json` in this repository is that fit. Without it the session files are not interpretable in physical units, which is why it lives here alongside them rather than anywhere else.

## How the archive is used
 
The archive is never edited, deleted from, or deduplicated. It is only ever sampled.

At the start of each session, the instrument reads every file here, keeps a proportion of each according to its age, and builds a k-d tree from the result. While playing, each gesture retrieves its nearest precedent from that tree — a specific past moment, not a category — and what I hear depends on whether I am repeating myself or departing from myself.

```
session/     one JSON file per sitting, named by date
scaler.json   the frozen scaler; without it the numbers have no units
calibration/  the material the scaler was fitted on, kept for provenance
log.md        additional info when needed 
```


`log.md` exists because the JSON will tell you what I did and nothing about why. Instrument changes, tool changes, hardforks, maintenance, etc will be recorded to `log.md`.

## Notes for anyone reading this later
- Files are append-only by convention, not by enforcement. Please do not rewrite history here, including to fix something that looks like an error.
  A session that went badly is still a session.
- The feature vector is fixed at eight columns. Adding a ninth would fork the archive, since points of different widths cannot share a tree.
- Growth is expected to slow. As the archive saturates the range of what I actually do, fewer gestures qualify as new. Points added per session, plotted over years, is a measurement of my own repetition, and is arguably the more interesting document.

---
 
The instrument does not learn to play better. It accumulates evidence of
having been played.

--- 

The Liscene of this data is CC BY-NC-SA 4.0
