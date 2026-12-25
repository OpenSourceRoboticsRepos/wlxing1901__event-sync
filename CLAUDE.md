# CLAUDE.md

EventSync (IROS 2025): time offset and relative pose of two event cameras from one moving
object. For each candidate offset, the object centres of both event streams are matched, a
fundamental matrix is fitted (LMedS), and the mean point-to-epipolar-line distance is
computed; the offset with the smallest distance wins, and F is decomposed into R and t.

## Layout
- `src/esim_ssac.py`: the method (one script). `fx_load.py` text/aedat4 readers,
  `fx_utilities.py` object centre and distances, `fx_vis.py`, `fx_lineset.py` drawing.
- `config/test/test.yaml`: the only configuration (90 deg, 5 m, 50 ms, 41 steps of 10 ms).
  The script opens it by the absolute path `/home/wlxing/Codes/ssac_github/config/test/test.yaml`.
- `output/test`: results recorded by the authors (curves, pictures, `matched_points.mat`).
- The event files (`data/test/left.txt`, `right.txt`) are on the authors' OneDrive.

## Conventions
- Event text: `t x y polarity`, seconds, one header line. `t_factor` turns seconds into ms.
- `right(t)` matches `left(t + t_d)`. In this script the offset is made by starting the right
  window `real_time_diff` later; both windows are then shifted to their FIRST EVENT.
- `right^T F left = 0`, `X_right = R X_left + t`.

## Docker (replication, CPU only)
- `docker build -t eventsync:demo .` then `docker run --rm eventsync:demo` (own files: `-v <data>:/data:ro`).
- `docker/standin/matlab`: NumPy STAND-IN for `matlab.engine` (`estimateFundamentalMatrix`).
- `docker/simulate.py`: own event simulator, STAND-IN for the ESIM recordings.
- `docker/run_authors_script.py`: runs the script unchanged, no windows. `EVENTSYNC_CONFIG`
  selects another YAML; `EVENTSYNC_FAST=1` skips the repeated sorting check (same output).
- `docker/check_recorded.py`: checks on `output/test`. `docker/demo.py`: default command.
- `docker/experiment.py`, `docker/sweep.py`: single case; angles x offsets x trajectories.
- `docker/patches`, `docker/test_remarks.py`: small suggested changes and their tests; the demo does not apply them.
