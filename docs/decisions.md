# Design decisions

Chronological record of the reasoning behind the app, so future changes don't undo things by accident.

## Why not machine learning (yet)

The question at the start was whether a visual/ML classifier would beat an algorithm. Decision: start with a robust classical detector plus fast human validation, because:
- there was no labelled data (15 horses × 15–30 min, ~a few thousand breaths in total);
- "visual" ML (treating the plot as an image) only adds pixel resolution loss; a 1-D model on the signal would be the right ML approach;
- the corrections made in this app *are* labels. If ML is ever wanted, export the breaths CSV (`source = auto/manual`) from validated recordings and train on that.

## Single HTML file, no build

Researchers need to open it without installing anything, also offline. No framework, no CDN.

## Data never leaves the browser

Recordings are research data. The file is read with `File.arrayBuffer()` and processed locally; there are no network requests.

## Adaptive size threshold instead of fixed amplitude

Belt impedance amplitude varies between animals, belt positions and over time. A threshold relative to the local typical breath size (10–90 percentile range over 30 s) handles that without per-recording tuning.

## Two rates per phase

`Breaths /min` (count / time) is what people expect. `Median /min` (60 / median interval) is robust to a single missed or extra breath. If they differ a lot, the phase is irregular or contains errors: check it.

## Blind review

Added for a pain study (thermal stimulation, phases = baseline / stimuli / rest), so that whoever validates breaths can't be influenced by knowing which stretch is a stimulus. Kept as a general feature.

## Removed: phase types and stimulus windows (2026-11-19)

There was a phase type (baseline/stimulus/rest) and automatic extra rows for 60 s before stimulus onset and after the reaction. **Removed on purpose** to keep the tool general for other studies: researchers are responsible for deriving study-specific measures. Phases are just `name + start + end`. Don't reintroduce study-specific logic without asking.

## Removed: movement detection (2026-11-19)

A slope-based movement detector (flag where `|dz/dt|` > 8 × median, dilated by 1 s) flagged 0 % on a recording of a horse that moved a lot. Removed with its column, setting and graph markings. Don't add it back unless it is validated against video or an accelerometer.

## Skip start default 0 s

It was 30 s (the belt settles in the first ~20 s of the reference recording). Changed to 0 so no data is silently excluded. Researchers can exclude the start with their phase boundaries or the setting.

## Settings written into every results row

So results from different recordings can be compared and reviewers can see how they were produced, and per-recording CSVs can be stacked without losing that information.

## Subject ID instead of Horse ID

Generalised for other species. The internal variable is still `horseId`.

## Manual breath snapping

First: snap to the highest point within ±0.75 s (felt like an offset to the right). Then: exact click position. Final: snap to the **nearest** local maximum within ±0.25 s, otherwise exact; Alt/Option forces exact.

## Raw signal view (2026-11-19)

Researchers wanted to inspect the original data behind a doubtful breath. The detail plot has a Filtered/Raw **switch** (not an overlay: raw has an offset and drift, so one shared scale would squash the breaths, and two scales in one plot mislead). "Raw" means the **original samples at the file's sampling rate**, not the 20 Hz average, so nothing is hidden. Only the detail plot switches; the overview stays filtered so navigation looks the same. It is a view only and not saved with the session: results never depend on it. `VERSION` went to 1.1.0 as a feature release; results are identical to 1.0.0.

## v1.2.0: UI clean-up, R-safe exports, releases (2026-11-24)

Removed on purpose (don't reintroduce without asking):
- **Combined results** (multi-recording store in the browser). Never requested; per-recording results CSVs can be stacked.
- **Jump to next/previous unclear** (buttons, N/P keys). Orange marks and the *Unclear* column are enough.
- **On-screen help texts** and the export text box. The README is the help.
- **Y axis on the detail plot** (compared none / gridlines / numbers). Values are device units that vary with belt, animal and gain; the task is judging peaks, not values.

Changed:
- **Mark colours** blue / orange / green (Okabe–Ito, colour-blind safe). Red vs orange was hard to tell apart.
- **Channel stays visible** next to the file name, not in Settings: a wrong channel silently makes every result wrong.
- **Settings** hold the rarely used switches: raw signal, blind review, detection.
- **Detail height scale** stays steady while scrolling and re-fits on zoom/jumps. It only grows, never cuts off signal (a first version cut off a spike).
- **Window rate** small in the plot's top-right corner, in its own strip so it never covers marks. Hidden in blind review.
- **Phase rows navigate** (click = show in detail plot); bin icon deletes. Icons are inline SVG, no libraries.
- **Phase edges snap** to round times (1/5/10/30 s by zoom level), Alt/Option exact.
- **Window lengths** fixed to 10/30/60/120/300 s; other zoom levels show their number without growing the list.
- **Session controls** (Save / Load / Clear) together at the bottom of the results card. Clear asks inline, not via a pop-up (blocked in sandboxed frames).

Exports and releases:
- **CSV safe for R on Windows**: ASCII text (accents transliterated), `NA` for missing values, no BOM, CRLF. `read.csv()` needs no options, also on Windows R < 4.2 (Windows-1252). Based on *R Data Import/Export* §1.1.1, §1.2, §2.1. Trade-off: accents are lost in CSVs only.
- **Versioned releases**: tag `v<VERSION>`, GitHub Release with the HTML attached, permanent site copy under `v/<VERSION>/`, so a study can go back to the version it was analysed with.
- **Offline download link** in the footer (website only). It re-fetches the page itself on click: the one accepted network request (no data sent).

## GitHub flow, backlog in Issues (2026-12-14)

Considered git flow with a `develop` branch and decided against it. It is built for software with scheduled releases and several supported versions. Here:
- merging to `main` doesn't change the site (deploys are manual);
- tags and the `v/<VERSION>/` copies already keep every released version available;
- there is one maintainer, and AI agents work best on small, short-lived branches.

So: `main` + one short-lived branch and PR per issue, a required test check, and `main` protected for everyone. Details in `development.md`.

The backlog (bugs, features, ideas) moved from `development.md` to GitHub Issues, so there is one place to track it. The label `idea` keeps the old "not requested yet; ask before building" meaning.

## Name

Started as "Breath counter", renamed to **Breathanalyser**. Storage keys still use the `breathcounter:` prefix for compatibility.
