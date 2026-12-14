# Changelog

Each entry is a version users receive with `claude plugin update cruscotto`,
newest first.

## 0.1.19 (2026-12-14)

- Size setting: the strip's scale on VS Code and desktop, in percent.

## 0.1.18 (2026-12-14)

- VS Code: the lamps and the buttons sit beside the strip, on its bottom
  line, instead of on a row of their own under it; they wrap under it
  only when the panel is too narrow. The compact strip ends just under
  its bars.
- Context is measured against the window in force: the auto-compact
  window from settings when it is smaller than the model's, so the share,
  the "x of y" caption and the compaction tick agree.

## 0.1.17 (2026-12-14)

- VS Code: the strip keeps its size. The editor's new look draws a
  picture's unit as a twelfth of the font size, which made the text grow;
  the strip now pins one pixel per unit.

## 0.1.16 (2026-11-10)

- Range: a window projected to run out more than a day ahead no longer
  sets the verdict or lights the lamp; the 5-hour window answers instead.
  The weekly tile still shows what is left.

## 0.1.15 (2026-11-04)

- Layout setting: compact shows the four tiles alone, without meters and
  counters.
- A session that starts with readings older than the range window drops
  them: the quota tiles no longer show last week's shares with "resets
  now" until the first measure arrives.

## 0.1.14 (2026-10-26)

- A prompt button pressed while a turn runs reaches Claude inside that
  turn, as a message to the session, instead of waiting in the queue until
  the work is done. Idle, it is still a prompt of its own.

## 0.1.13 (2026-10-26)

- `/cruscotto` ends with a settings line: how many of `/config`'s rows the
  panel takes as its own, by key and owner, or every row when none is,
  so an empty panel can be explained. `scripts/smoke.sh` runs the command
  against the real engine.

## 0.1.12 (2026-10-26)

- The settings panel finds its rows again when the engine names them by
  the full plugin id, `cruscotto@cruscotto.<field>`, as it does when
  another plugin shares the name.

## 0.1.11 (2026-10-26)

- Range reasons on every quota window, the weekly ones included, and
  reports the first to run out: a weekly window at 1% empties long before
  a 5-hour one at 90% left, and the tile, the lamp and `/cruscotto` now
  say so, naming the window.

## 0.1.10 (2026-10-21)

- The band redraws every 2 seconds instead of 5: the spark steps more often
  while a turn runs.

## 0.1.9 (2026-10-20)

- The strip draws again in VS Code 2.1.304, whose webview refuses an
  animated picture as too heavy: the wave is now a spark that steps along
  the meter at each redraw, and the in-progress column no longer pulses.
- The four big values are smaller.

## 0.1.8 (2026-10-20)

- Heavy: loading the plugin with the context already in use clears the
  start reading, so a reload mid-conversation turns the lamp off.

## 0.1.7 (2026-10-20)

- With a wider drawing of another mod above, the lamps kept their share of
  that width and grew; they now take it from the strip's own box.

## 0.1.6 (2026-10-20)

- A ? button: one line per tile, meter and lamp, in place of the strip,
  Done to come back.
- Heavy no longer lights after a plugin reload mid-conversation: the start
  reading is taken only within the first exchange, and a reload no longer
  discards it.

## 0.1.5 (2026-10-20)

- Heavy lamp: lights amber, with the share, when a conversation's first
  context reading is at or above the Heavy start threshold (15% by
  default): the fixed load of instructions, skills and tools. Reset at
  `/clear` and on a resume.
- The buttons file field says Use file instead of Save.

## 0.1.4 (2026-10-20)

- The settings panel shows only Done, the prompt buttons return with the
  strip. Its rows are found by owner, not only by key, and an empty panel
  says what `/config` returned.

## 0.1.3 (2026-10-20)

- A blank row between another mod's drawing and the strip; none when the
  band is cruscotto's alone.

## 0.1.2 (2026-10-20)

- Another mod's drawing in the band no longer hides the strip: it sits
  above it, in the same column, and the strip stays. A survey still takes
  the band alone.

## 0.1.1 (2026-10-19)

- Range projects the pace as the median of the paces between every pair of
  readings of the last 90 minutes, needs 15 minutes of readings before a
  verdict, restarts after a window reset, and says what running out costs:
  "16 min, empty, then 3 h 25 min wait". Red only when empty within 30
  minutes and well before the reset.
- Tokens / min meter: fresh tokens per minute, cache reads excluded, full
  scale 60 k, one color, a wave of light while a turn runs.
- Last turns spectrum: one column per turn, the last eight, the turn in
  progress outlined.
- Counters TOKENS and COST for this session replace the cross-session total
  and the cost lamp; the turbo lamp is gone. Four lamps remain.
- The band is shared: cruscotto draws when nothing else in the band does.
- Buttons as one group on the right, the gear alone; the gear opens the
  settings panel in place of the strip.
- `/cruscotto` prints the range arithmetic with the readings it used.
- README cut to the essentials, install first.

## 0.1.0 (2026-10-18)

- First release: four tiles (Context, Session 5 h, Range, Weekly), lamps,
  three prompt buttons and your own from a Markdown file, four skins,
  settings through `/config`, installable as a marketplace.
