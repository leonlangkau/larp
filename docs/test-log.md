# Test log (tuned fork)

Results of every change on the two target PCs. One change per run, same save, same route, same
`options.ini`. A change that was not run on both PCs is not done.

## The two PCs

| PC | CPU | GPU | RAM | Windows / driver |
|---|---|---|---|---|
| PC1 | i7-12700 | RTX 4070 12 GB | 32 GB DDR4-3200 | _fill in_ |
| PC2 | i5-12600KF | RTX 3060 Ti 8 GB | 16 GB DDR4-3200 | _fill in_ |

Both: `TdrDelay = 10` in the registry, ReBAR on, Windows 11 24H2 or later (GPU_UPLOAD).

Goal: frame times under 33 ms (30+ FPS) with no multi-second freezes, no device-removed exits
(`-2005270523`), minimal visual artifacts. Stretch: 60 FPS on PC1.

## Fixed conditions

Fill these in once and do not change them between runs. If one has to change, start a new
baseline run and say so in the log.

- **Save:** _name of the save, where it loads, time of day in game_
- **Route:** _5 minutes of driving: start, turns, end. The same car, the same camera._
- **Launcher:** _`series-s.cmd` on both, unless the run says otherwise_
- **`options.ini`:** _paste the whole file here, per PC if they differ_
- **F10 settings:** _everything not at default (upscaler, frame generation, texture detail, RT rows)_
- **Warm cache:** the measured run is never the first start after a new `larp.exe`. Start once,
  let the pipeline counter reach 100%, quit, then do the measured run.

## The method

1. Build, and note the hash: `git rev-parse --short HEAD`.
2. Copy `target\release\larp.exe` into `Larp\bin\` on both PCs (the same file: compare
   `Get-FileHash Larp\bin\larp.exe`).
3. One warm-up start, then the measured run: load the save, press F9, drive the route, stop the
   clock at 5 minutes.
4. Before quitting, read the F9 panel and write down the numbers below.
5. Quit, note the exit code, collect the log lines (the commands under "Collecting").
6. Add one row per PC to the results table. A crash is a result: log it the same way.

Device-removed exits (`-2005270523`): run again with `set LARP_D3D12_DRED=1` and record the
command the log names. That run is a diagnosis run, not a measurement.

## What to record

| Field | Where it comes from |
|---|---|
| Build | `git rev-parse --short HEAD`, plus `-dirty` if `git status` shows changes |
| 1% low | F9 panel, the row for the slowest hundredth of the last minute's frames (ms and fps). Read it at the end of the route. |
| Longest frame | F9 panel, the last minute's longest frame |
| Frames over 33 ms | Not on the F9 panel. A PresentMon capture of the route, counted with the command below. Frame generation off, or the count is of presented frames, not the game's. |
| VRAM | F9 panel `VRAM` row: use / kept-texture limit / budget, in GB, at the end of the route |
| Time to crash | Minutes from the start of the route; `-` if none |
| Exit code | `echo %ERRORLEVEL%` in the same Command Prompt, right after the launcher returns |
| Crash offset | The `+0x...` of frame `#0` at the end of `Larp\data\7952987A\crashes.log` |
| Memory budget | The last `the card's budget:` lines of `play.log`. **These are debug lines: a plain release build does not write them.** They need a build with `--features diagnostics`; until then the F9 `VRAM` row is the record. |
| Refused / dropped | Count of lines with `refused` and with `dropped` in `play.log` |
| Artifacts | What looked wrong and where on the route (a screenshot helps) |

### Collecting

In PowerShell, from the `Larp\` folder, after the run:

```powershell
$log = "logs\play.log"
Select-String -Path $log -Pattern "host ray tracing:" | Select-Object -First 6
"refused: " + (Select-String -Path $log -Pattern "refused").Count
"dropped: " + (Select-String -Path $log -Pattern "dropped").Count
Select-String -Path $log -Pattern "the card's budget|card memory:" | Select-Object -Last 4
Select-String -Path $log -Pattern "device removed|0x887A" | Select-Object -Last 5
if (Test-Path data\7952987A\crashes.log) { Get-Content data\7952987A\crashes.log -Tail 25 }
```

Frames over 33 ms from a PresentMon CSV of the route (the column is `FrameTime` in
PresentMon 2, `MsBetweenPresents` in PresentMon 1; check the header of the first capture):

```powershell
$f = Import-Csv .\route.csv | ForEach-Object { [double]$_.FrameTime }
"frames: $($f.Count), over 33.3 ms: $(($f | Where-Object { $_ -gt 33.3 }).Count), over 1 s: $(($f | Where-Object { $_ -gt 1000 }).Count)"
```

## Results

Newest at the bottom. `Change` is the one thing that differs from the run named in `Against`.

| Run | Date | Build | PC | Change | Against | Settings that matter | 1% low | Longest frame | Frames over 33 ms | VRAM use / budget | Time to crash | Exit code | Crash offset | Refused / dropped | Artifacts and notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| T001 | | | PC1 | Baseline: this fork with ray tracing on (`rt` not set) | - | | | | | | | | | | |
| T001 | | | PC2 | Baseline: this fork with ray tracing on (`rt` not set) | - | | | | | | | | | | |
| T002 | | | PC1 | `rt = off` in `options.ini` | T001 | | | | | | | | | | |
| T002 | | | PC2 | `rt = off` in `options.ini` | T001 | | | | | | | | | | |

## Notes on each change

### T002: ray tracing off (`LARP_RT=off`, or `rt = off` in `options.ini`)

Ported from Darner (`DARNER_RT`, commit 7a4331cdd2 of its `post-merge` branch). No ray-tracing
structure is built and every ray the game traces misses.

- **Confirm it took:** `play.log` has `settings       options.ini: LARP_RT=off` near the top and
  `host ray tracing: off (LARP_RT=off): no structure is built, every ray the title traces misses`
  once the game first asks for ray tracing. If neither line is there, the run was not a
  ray-tracing-off run.
- **Expected to look different:** ray-traced shadows go missing or flat (sun, local lights,
  distant lights, moving objects). Log these under Artifacts once, as expected, not as a fault.
- **Expected to improve:** GPU time per frame, and VRAM: no host structures (144 to 229 MB in
  the runs `rt.rs` cites) and a positions pool of 1 MiB that is never filled (by default it is
  512 MiB reserved, mapped as it fills).
- **Not changed:** the game's own ray-tracing settings (the F10 "Untested" rows) and the memory
  the game itself sets aside for structures.
