# Latency-Aware Mobile Video UI

**Adaptive Stream Lab**: a research prototype for CSE 518 (Human-Computer Interaction) by Nohin Sabu.

When a mobile video stalls, most players show only a spinner. It says something is wrong, but not why, how long it will last, or what to do. This project compares that **Baseline** interface with an **Adaptive** interface that turns network conditions into clear, human-readable feedback and gives the user control.

- Demo video: https://drive.google.com/file/d/1R--BAfbgtESzJeuXOfmJPmsSPZie8OdB/view?usp=sharing
- Proposal: `docs/Nohin_Sabu_CSE_518_Project_Proposal.pdf`

## Running it

No build step, dependencies, or server. Open `index.html` in any modern browser (Chrome, Safari, Firefox, Edge). It is a single self-contained file; the only external resource is a Google Font, with a system-font fallback if it is unavailable.

If you host it with GitHub Pages, it works as-is.

## What is on screen

- **Left: the phone.** A simulated mobile video player. The video is a placeholder animation, since the study is about the interface, not the content.
- **Right: the researcher panel.** Controls for the experiment: interface mode, network conditions, trial start/stop, live stats, results table and CSV export.

The network is **simulated**, so every participant sees identical conditions and the human factors are isolated from the networking backend.

## The two interfaces

| | Baseline | Adaptive |
|---|---|---|
| Stall feedback | Spinner only | "Paused: slow connection" with a resume estimate ("Resumes in about 4 s"), or "No signal right now" |
| Early warning | None | Toast before the pause, with a live countdown and a shrinking bar |
| Scrubber | Played + buffered | Adds a hatched **risk zone** where the buffered video ends |
| Fallback options | Hidden in the Settings menu | **Audio only** and **Lower quality** shown when the connection is slow, and a one-tap audio-only button in the stall overlay |
| Touch targets | 44 px | Grow to 68 px while the connection is slow or stalled (Fitts's Law) |
| Recovery | Nothing | After 5 s of good signal, asks "Connection restored. Switch back to full video?" |

## Network and playback model

The simulation advances every 100 ms. The network sets a download-speed multiplier, relative to playback speed, so a value below 1 drains the buffer:

| Network | Speed | With Lower quality (x3) | With Audio only (x6) |
|---|---|---|---|
| Good | 2.5x | 7.5x | 15x |
| Degraded | 0.8x | 2.4x | 4.8x |
| Poor | 0.25x | 0.75x | 1.5x |
| Dropout | 0x | 0x | 0x |

- The buffer starts at 8 s and is capped at 30 s.
- Playback stalls when the buffer reaches 0 and resumes at 2 s.
- The pre-stall toast shows when the connection is slow, audio-only is off, and the predicted time to stall is under 12 s.
- Audio only rescues a Poor network (1.5x is above real time) but cannot help during a Dropout, and the interface says so.

## Trial protocol

Pressing **Start trial** runs a scripted scenario:

1. 6 s on a Good network.
2. The network drops to Poor.
3. The participant's task: keep listening without more stalls.
4. The trial ends at the participant's **first fallback action** (Audio only or Lower quality), or at **50 s**.

### Logged metrics (CSV columns)

| Column | Meaning |
|---|---|
| `trial` | Trial number |
| `ui` | `adaptive` or `baseline` |
| `end` | `fallback`, `timeout` or `manual` |
| `time_to_action_s` | Seconds from the network drop to the first fallback action. **Blank** if the participant never acted |
| `taps` | Taps on the phone after the drop and before the first action |
| `missed_taps` | Taps on the bare video, spinner or overlay, which indicate confusion |
| `stalls` | Number of stalls during the trial |
| `stall_time_s` | Total time spent stalled |

Results appear in a table and in a CSV box that can be pasted into a spreadsheet. **Data lives only in the page, so copy it after each trial; a refresh clears it.**

## Code structure

Everything is in `index.html`, in three sections.

**1. HTML**: the `#ph` phone (video area, scrubber, fallback buttons, control bar, settings menu) and the `.lab` researcher panel.

**2. CSS**: colour tokens on `:root` with automatic dark mode, then phone styles, the adaptive components (`#toast`, `#rec`, `#stall`, `#fb`, `#risk`) and reduced-motion handling.

**3. JavaScript**: state `S` and rate table `R`, plus these functions:

| Function | Role |
|---|---|
| `rate()` | Effective download speed from network, quality and audio mode |
| `tick()` | Simulation step every 100 ms: buffer, stalls, scripted network drop, trial timeout, recovery timer |
| `render()` | Updates the UI from state: scrubber, toast, stall overlay, recovery prompt, target sizes, live stats |
| `fallback(kind)` | Handles Audio only or Lower quality; ends the trial if it is the first action after the drop |
| `startTrial()` / `endTrial(why)` | Begin a trial; log a row, update the table and CSV |
| `setNet(n)` / `setMode(m)` | Switch network condition or interface |
| `pointerdown` listener | Counts taps and missed taps during a trial |

## Repository layout

```
index.html        the prototype (HTML, CSS and JS in one file)
README.md         this file
docs/             project proposal (PDF)
```

## Limitations

- The network is simulated, not measured from a real device.
- Results are held in memory only (copy the CSV after each trial).
- The video is a placeholder, not real streamed media.

## Author

Nohin Sabu, CSE 518, Stony Brook University
