# Figure provenance

Generated figures are copied in by `scripts/refresh-figures.sh` from the roots listed in that
script. This file records what the figures mean and where they came from, because that context
lives next to the data on the NAS and would otherwise be lost to anyone building from git alone.

Only the figures currently cited by the manuscript are kept here. Figures removed from the
manifest stay recoverable in git history.

Every data figure is one graph per file with no title; `main.tex` groups related graphs as (a),
(b), ... subfigures and the caption carries what the title used to. Each data PNG has a sidecar
`<name>.yaml` beside it, copied in by the refresh script, recording the former title, source
dataset, producing script and commit, axes and notes. The same record is embedded in the PNG
itself (read it with `exiftool`, or `read_figure_info` from `MicroscopeMinFlux.jl`
`dev/plot_style.jl`). Every figure was produced on `MicroscopeMinFlux.jl` branch
`worktree-galvo-delay-analysis`, and its sidecar names the exact commit; the commits named in this
file are the same ones. The EOD figures come from `1598356`, the donut from `331cd95`, the EOD step
response from `4655371`, and the galvanometer from `a4acb2e`; the polarization figures were
regenerated for the review of 2026-11-16 (see the last section). The combined multi-panel
originals are still on the NAS, unused.

## Naming the two deflectors

The manuscript names the deflectors by serial number only, everywhere. Confirmed by the user on
2026-10-26:

| Serial | Position in path | Scan axis | Amplifier | Legend in the MAR_3 stage-sweep plots |
|---|---|---|---|---|
| EOD34 | first after the fibre | x | HVA1 | EOD P |
| EOD35 | second | y | HVA2 | EOD G |

Datasets label them in other ways (EOD G/P, ODE1/ODE2, HVA1/HVA2 file prefixes, "first/second
deflector"); translate through this table rather than carrying those labels into the text.

## Experiment 1 — beam degradation along the path

Setup drawing: `optics_svg/EOD/EOD_exp_1.png`, exported from the Photoshop source beside it.
642 nm, 80 mW source folded by two mirrors onto the deflector, which rides on a micrometer stage;
the transmitted beam is recorded directly on the camera sensor.

Measured results: NAS `EOD Driver test/beam characterizatiom/movig EDO1/MAR_3`, acquired
2026-03-04, with the deflector translated across the beam on the stage. Both figures are referred
to a control measurement, drawn as a dashed reference line, and both sweep stage position in
millimetres across the two deflector modes recorded in the dataset. The axes were in
thirty-seconds of an inch until the figures were regenerated on 2026-10-19; any earlier reading
of these plots is in those units.

| Figure | Shows |
|---|---|
| `eod-setup-beam-degradation` | bench layout for the measurement |
| `eod-beam-xcorr-ncc` | peak normalised cross-correlation against the control (`beam_quality_xcorr_ncc.png`) |
| `eod-beam-xcorr-fwhm` | width of the cross-correlation peak (`beam_quality_xcorr_fwhm.png`) |
| `eod-beam-xcorr-dx`, `-dy` | beam displacement in x and in y from the correlation peak (`beam_quality_xcorr_dx/dy.png`) |

The manuscript groups the four cross-correlation graphs as `fig:eod-beam-xcorr`. Legends name
the deflectors by serial, EOD34 (blue circles) and EOD35 (red squares), since the relabel of
2026-10-26; earlier versions said EOD P and EOD G.

**Not used: the width and ellipticity graphs from this sweep** (`beam_quality_fwhm_x/y.png`,
`beam_quality_ellipticity.png`). The user flagged that data as wrong on 2026-10-26, so the
figure and the text built on it were removed from the manuscript; they remain in git history
only as a record, not for reuse. Their sweep also read exactly zero at both ends of travel, where
the width search failed.

Produced by `MicroscopeMinFlux.jl` `dev/beam_char_analysis.jl` at `1598356`, which fits
two-dimensional Gaussian profiles per frame and computes the cross-correlation metrics through its
`xcorr2d` and `xcorr_metrics` routines. The millimetre scale rests on the code comment "raw 0.100 =
4/32 inch" (same file, lines 20-29); the HDF5 position attribute carries no unit, and the user
confirmed the comment on 2026-11-18.

### Station definitions for the along-the-path measurement

Distinct from the stage sweep above: here the camera is moved to fixed stations along the beam
path and the Gaussian profile is fitted at each, so that the change between consecutive stations
isolates the element added between them. The fibre output is the reference.

| Station | Position in the path | Measurable |
|---|---|---|
| P1 (control) | immediately after the fibre optic output | yes |
| P2 | after EOD34, before the first relay system | yes |
| P3 | after the first relay system | **no** — no room to place the camera |
| P4 | after EOD35, before the second relay system | yes |
| P5 | after the second relay system | yes |
| P6 | after the beam amplification system | yes |

Five of six stations yield data. Because P3 cannot be reached, the first relay cannot be
isolated: the P2-to-P4 comparison spans the first relay *and* EOD35 together, and
any degradation found there cannot be attributed to one or the other from this dataset alone.

Measured results: NAS `EOD Driver test/beam characterizatiom/gausian/may 26`, acquired
2026-05-26, one frame per station; the station key is also in `specs.txt` there. Produced by
`MicroscopeMinFlux.jl` `dev/analysis/beam_quality_positions.jl` (commit `1598356`). These three
replace the combined `beam_quality_3panel.png`, which stays on the NAS unused.

| Figure | Source | Shows |
|---|---|---|
| `eod-path-fwhm` | `beam_quality_positions_fwhm.png` | FWHM in x and y at each station, log axis |
| `eod-path-ellipticity` | `beam_quality_positions_ellipticity.png` | ellipticity (max/min FWHM) at each station |
| `eod-path-r2` | `beam_quality_positions_r2.png` | Gaussian fit R² at each station |

The manuscript groups them as `fig:eod-path`, (a) to (c). P6 is ringed in every panel: its peak
is 9 counts, below the 15-count level at which the half-maximum search clears the noise, so its
width and fit are soft. Its FWHM is roughly six to seven times the others, hence the log axis.

An earlier legend for a seven-position `gausian/jun2` dataset described the stations differently,
by which optics were present rather than by where the camera sat. That dataset is not the one
cited by the manuscript; the table above supersedes it.

## Beam quality against deflection voltage

Measured results: NAS `EOD Driver test/beam characterizatiom/angle/mar_25`. Both deflectors are
swept across the drive range while the beam is recorded on the camera, and a two-dimensional
Gaussian is fitted per frame.

The x axis throughout is the **command voltage**, ±10 V, not the crystal drive. The HVA200
multiplies it by twenty, so the full sweep corresponds to ±200 V across the electrodes.

| Figure | Source | Shows |
|---|---|---|
| `eod-quality-voltage-fwhm` | `1_fwhm.png` | FWHM in x and y against sweep voltage, both units, with the undeflected control as a dashed line |
| `eod-quality-voltage-ellipticity` | `2_ellipticity.png` | ellipticity (max/min FWHM) against sweep voltage, both units |
| `eod-quality-voltage-r2` | `3_r2.png` | Gaussian fit R² against sweep voltage, both units |
| `eod-quality-voltage-omega` | `4_omega.png` | 1/e² radius against sweep voltage, fit-derived and FWHM-derived, both units |

The manuscript groups all four as one 2×2 figure, `fig:eod-quality-voltage`, (a) to (d) in the
order above.

What the set shows, in brief. The widths along the two axes move in opposite senses as the drive
advances, so the beam turns elliptical rather than changing size uniformly; the measured
ellipticity stays modest, within about fourteen percent of circular at worst. The two units do
not track each other — EOD34 departs from circular progressively toward positive drive, while
EOD35 is worst near the middle of the range.

Two independent indications that the profile is not exactly Gaussian: the fit R² sits between
roughly 0.94 and 0.97 rather than approaching unity, and the 1/e² radius derived from the fit
disagrees with the radius derived from the measured FWHM by roughly ten percent, in the same
direction for both units. For a true Gaussian those two derivations must agree, so the gap is a
shape discrepancy rather than noise. Worth resolving before any width from these plots is quoted
as a beam parameter.

The source filenames are generic ordinals (`1_fwhm.png` and so on) and are unique only because a
single source root holds them; see the warning in the manifest.

## Experiment 2 — beam deflection against drive voltage

Setup drawing: `optics_svg/EOD/EOD_exp_2_beam delfection.png`, exported from
`optics_svg/EOD_exp_2_beam delfection.psd` one directory up. Note the typo in both filenames,
"delfection"; the manifest glob reproduces it deliberately so the match keeps working, and
renaming the source means editing the manifest to match.

Same 642 nm, 80 mW source and two steering mirrors as experiment 1, but the deflector is driven
instead of translated: a USB-6001 issues the command voltage, an HVA200 high-voltage amplifier
raises it to the crystal drive level, and the deflected beam lands directly on the camera sensor.
The crystal-to-sensor distance is the lever arm that converts measured displacement into angle.

| Figure | Shows |
|---|---|
| `eod-setup-beam-deflection` | bench layout for the voltage-sweep measurement |

The measurements made on this bench are recorded under "Beam quality against deflection voltage"
above and "Polarization dependence of the deflection sensitivity" below.

## Experiment 3 — two deflectors relayed onto one another

Setup drawing: `optics_svg/EOD/EOD_exp_3_relay system_2EOD.png`, exported from the Photoshop
source of the same name in the `optics_svg` root.

Two deflectors in series, each on its own HVA200. Lenses L1 and L2 sit one focal length from the
neighbouring crystal and two focal lengths apart, so the deflection plane of the first crystal is
imaged onto the second and the pair acts as a single two-axis deflector. A half-wave plate
between them rotates the polarization into the second crystal's axis. The beam is recorded
directly on the camera.

| Figure | Shows |
|---|---|
| `eod-setup-relay-two-deflectors` | bench layout for the relayed deflector pair |

The measurements made on this configuration are recorded under "Station definitions for the
along-the-path measurement" above.

## Experiment 4 — donut creation on the relayed pair

Setup drawing: `optics_svg/EOD/EOD_exp_4_relay system_2EOD_donut_creation.png`, exported from the
Photoshop source of the same name in the `optics_svg` root.

The relayed deflector pair of experiment 3, followed by the L3-L4 and L5-L6 relays, the vortex
phase plate, fold mirror M3, a quarter-wave plate, and L7 forming the donut on the camera. The
drawing shows the plate and lenses L3 to L7.

| Figure | Shows |
|---|---|
| `donut-setup-creation` | bench layout for the donut-forming path |

The measurements made on this configuration are recorded under "Donut beam (jun4)" below.

## Polarization dependence of the deflection sensitivity

Measured results: NAS `EOD Driver test/beam characterizatiom/polarization/apr10`, acquired
2026-04-10. Four graphs per drive channel, `HVA<n>_polarization_{radial,cx,cy,mrad_per_kV}.png`.
These replace the combined `HVA1_polarization_angle_35.png` and `HVA2_polarization_angle_34.png`,
which carried a serial number in the filename; the split names carry none.

**HVA1 drives EOD34 and HVA2 drives EOD35** (confirmed by the user, 2026-10-26). The old
combined filenames carried the suffixes the other way round (`HVA1_..._35`, `HVA2_..._34`); those
suffixes were wrong. The data folders, the project's EOD audit and the measured values all agree
with the confirmed pairing: the audit records EOD34 at 0.96 / 2.40 / 3.42 mrad/kV (190 mm), which
is exactly the HVA1 result, and EOD35 at 1.01 / 3.21 / 3.61, exactly the HVA2 result. The
per-frame camera data for each sit in the `EOD34` and `EOD35` subfolders beside them.

Each sweep runs the amplifier output across roughly plus and minus 200 V and records the beam
centre on the camera, at three input polarizations: parallel to the deflection axis,
perpendicular to it, and with the polarizer removed. Angles are derived from the displacement
using a 5.2 micrometre pixel pitch and a 220 mm lever arm, both recorded in the sidecars; the
sensitivity bars are compared against the vendor's quoted minimum of 3 mrad/kV.

**Lever arm.** The 190 mm measured on the bench runs from the deflector housing face to the
sensor. The vendor puts the deflection pivot at the centre of the 60 mm housing, 30 mm further
back, so the angle is referred to 220 mm. The figures were regenerated at 220 mm on 2026-10-26;
anything computed earlier used 190 mm and overstates every sensitivity by the factor 220/190,
about sixteen percent.

| Figure | Shows |
|---|---|
| `eod-polarization-hva1-radial` | radial beam-centre position against amplifier output, EOD34 |
| `eod-polarization-hva1-cx`, `-cy` | beam centre in x and in y against amplifier output, EOD34 |
| `eod-polarization-hva1-mrad-per-kv` | sensitivity per input polarization against the 3 mrad/kV minimum, EOD34 |
| `eod-polarization-hva2-*` | the same four for EOD35 |

Each deflector is one 2×2 figure in the manuscript, (a) to (d) in the order above. The stable
filenames keep the amplifier name; the text and captions use the serial.

Measured sensitivities at 220 mm with step 1 excluded, in mrad/kV: perpendicular 3.15 and 3.31,
polarizer removed 2.14 and 2.77, parallel 0.89 and 0.90, for EOD34 and EOD35 respectively. Step 1
of five of the six sweeps is a camera frame taken before the new voltage took effect (its beam
sits where the previous sweep ended, or at 0 V); it is dropped from every fit and every panel.
The values before 2026-11-18, 2.95 and 3.12, 2.08 and 2.77, 0.83 and 0.88, included it, as do
the 190 mm audit values quoted above.

The horizontal axis is -20 times the amplifier monitor. The monitor reads +1/20 of the output (the
HVA200 inverts between input and output, not between output and monitor), so the axis is -1
times the crystal voltage, on the scale of the command.

The combined plots labelled the deflector "ODE" rather than "EOD" in legend and title. The split
graphs have no title and their legends name only the polarization, so that no longer shows.

## Pointing stability at held drive voltages

Measured results: NAS `EOD Driver test/beam characterizatiom/angle_stability/apr_4`, acquired
2026-04-03. Each deflector held at nine command voltages, −10 to +10 V in 2.5 V steps, 40 frames
per hold about 0.9 s apart (from the file timestamps), so roughly 36 s per hold. Regenerated by
`MicroscopeMinFlux.jl` commit `1598356`.

The sources say EOD1 and EOD2: **EOD1 = HVA1 = EOD34, EOD2 = HVA2 = EOD35** (folders `EOD34`,
`EOD35` beside them). The stable names use the serial. The `ODE*_` files in the same folder are
old diagnostics and are not cited.

**Lever arm 380 mm** — this is a different bench from the polarization one: 350 mm from the
housing face to the sensor, plus the same 30 mm to the crystal centre (user-confirmed). One pixel
is about 0.0137 mrad.

| Figure | Shows |
|---|---|
| `eod-stab-eod34-timeseries-{m10v,0v,p10v}` | deviation from hold mean, x and y, frame by frame, EOD34 at −10, 0, +10 V (shared y range) |
| `eod-stab-eod35-timeseries-*` | the same for EOD35 |
| `eod-stab-eod34-std`, `-p2p` | standard deviation and peak-to-peak of radial wander per hold, in px, EOD34 |
| `eod-stab-eod35-std`, `-p2p` | the same for EOD35 |
| `eod-stab-eod34-angular`, `eod-stab-eod35-angular` | box plot of angular wander per hold, σ labelled, in mrad |

Manuscript figures: `fig:eod-stab-timeseries` (2×3), `fig:eod-stab-spread` (2×2),
`fig:eod-stab-angular` (1×2). In brief: EOD35 sits at about 0.001 mrad σ throughout; EOD34
matches that at −2.5 V and positive voltages but drifts through the hold at −10, −7.5, −5 and
0 V (σ 0.003–0.007 mrad; about 0.03 mrad over 36 s at 0 V, mostly in y). Across the whole run
this is one excursion of about 4 px (0.05 mrad) over the first four minutes, continuous across
holds and changing sign within them. The voltages were visited once in order, so it cannot be
assigned to EOD34 or to a voltage.

## Laser pointing stability baseline

Measured results: NAS `EOD Driver test/beam characterizatiom/stability_laser/MAR_27`, 1000
frames over 673 s (14:10:34 to 14:21:46, about 0.67 s per frame). Lever arm 380 mm.

Three corrections to what the old combined figure implied:

- The old time axis was step × settle time and read 100 s; the real span is 673 s, so any drift
  rate read off the old plot was about 6.7 times too fast.
- It measures the laser and bench, not the deflector: the files come from the sweep program, but
  the HVA1 monitor stayed within 0.5 V. Beam y correlates with the command and the monitor
  (r = −0.94, 1.1 px over the run), which cannot be told from drift because the command rose
  steadily in time.
- At 380 mm: σ 0.0019 mrad in x, 0.0046 in y, 0.0022 total; peak-to-peak 0.0119, 0.0199, 0.0116.

| Figure | Shows |
|---|---|
| `laser-stab-angular-x`, `-y`, `-total` | angular deviation from the mean against elapsed time |
| `laser-stab-xy-scatter` | beam-centre displacement on the camera, coloured by time |

Manuscript figure: `fig:laser-stab` (2×2).

## Donut beam (jun4)

Measured results: NAS `EOD Driver test/beam characterizatiom/donut/jun4`, analysed by
MicroscopeMinFlux.jl `dev/analysis/donut_jun4_thesis.jl` at 331cd95 (branch
worktree-galvo-delay-analysis). Every per-run number is in `donut_runs_summary.csv`,
and every sweep step is in `deflec_donut/donut_sweep_steps.csv`.

Bench, from the user's third drawing of 2026-10-30, in path order (the two earlier drawings
placed the QWP and the plate differently):

1. EOD34, then the L1–L2 relay.
2. A half-wave plate, then EOD35.
3. The L3–L4 and L5–L6 relays.
4. The vortex plate (Vortex Photonics V-633-10-1, charge 1), one focal length past L6, in the
   plane conjugate to both deflectors.
5. Fold mirror M3.
6. A quarter-wave plate, just ahead of L7.
7. The camera in the focal plane of L7: a Thorlabs DCx, MONO8 8-bit, 5.2 µm pixels, 10 ms
   exposure.

"Polarizer" runs have a polarizer ahead of the QWP. L7 is 100 mm (see the lens note below), but
the recorded geometry does not reproduce the measured scale, so displacements stay in µm at the
camera.

Corrections to the earlier analysis of this data:

- **Fit model.** The old fit used a charge-2 model, (r/w)^4. The refit is charge 1. The l=1 and
  l=2 R² values agree within 0.03, so the radial profile alone cannot fix the charge; the charge
  is the plate's.
- **Extinction-ratio extremes.** Both were artifacts.
  - 1.33 (donut_pol): the ring centre was misdetected.
  - 0.0005 (min_ER): the minimum pixel, which was 0.
  - Now the null is the mean of the darkest 3×3 spot inside 0.5 r_peak, against an annulus
    background. It is reported as an upper bound when unresolved.
  - Only the optimized run resolves a null: 0.048 ± 0.018, on a 1-ADU floor of 0.039.
- **Sweep control.** The old control ER of 0.0175 was the minimum-pixel artifact; the control is
  0.035 ± 0.016.
- **Symmetry measures.** CV and the Fourier terms now use background-subtracted profiles, with
  m_k = 2|F_k|/|F_0|.
- **First frame excluded.** Step 1 of the X sweep (+10 V) predates the move and is excluded.

Sweep pairing: X = HVA1 = EOD34, Y = HVA2 = EOD35, from the sweep_channel attribute.

- **EOD34:** 4.82 µm/V along x, with no cross-motion.
- **EOD35:** 4.33 µm/V along y plus −1.08 µm/V along x, i.e. 4.47 µm/V at −14.0° from y. The
  EOD35 axis is rotated 14° relative to EOD34.

| Figure | Shows |
|---|---|
| `donut-static-image` | optimized run, camera frame about the fitted centre, fitted ring radius and null marked |
| `donut-static-radial`, `-residual` | radial profile against l=1, l=2 and Gaussian fits, and the residuals |
| `donut-static-azimuthal` | ring intensity around r_peak |
| `donut-runs-er`, `donut-runs-cv` | extinction ratio (or bound) and ring CV for the five runs |
| `donut-sweep-ncc`, `donut-sweep-er` | shape similarity to the control and extinction ratio during both sweeps |
| `donut-sweep-disp-eod34`, `-eod35` | displacement at the camera with straight-line fits |

Manuscript: `fig:donut-static`, `tab:donut-runs`, `fig:donut-runs`, `fig:donut-sweep`.

**Lens focal lengths (user, 2026-10-30):** 100 mm for every lens except L5, 13.5 mm; L5-L6 is a 7.4x expander and the camera is 100 mm after L7. These do not reproduce the data: they predict about 0.85 um/V displacement (at 3.15 mrad/kV) and a ring a few um in radius, against 4.8 um/V and 86 um measured. No 13.5 mm lens appears in the inventory or order forms; the value is the user's (reconfirmed 2026-11-18). Displacements therefore stay in um at the camera until the L7-to-camera distance and the beam size at the plate are measured.

## Donut beam, first deflection sweep (may8)

Data: NAS `EOD Driver test/beam characterizatiom/donut/may8/angle_stability` (each EOD swept
-10 to +10 V in 200 steps, other at 0 V; control frame at 0 V). Two frames, EOD34 at -10 V and
+10 V, rendered by `scripts/donut-deflection-frames.jl` in this repository at 2f93964, cropped
about the control frame's stored centre on one colour scale. No numbers from this sweep are in
the text.

Manuscript: `fig:donut-prelim` (`donut-prelim-eod34-m10v.png`, `donut-prelim-eod34-p10v.png`);
not in `figures.manifest`, since the script writes them here directly.

**Comparison with jun4 (2026-11-23, not in the text):** the jun4 analysis applied to both sweeps,
with the ring fit started from each frame's own radius, reproduces the jun4 numbers. The may8 ring
is 34 um in radius against 86 um, so its extinction ratio (0.21-0.23 against 0.035-0.041) and NCC
(min 0.966-0.972 against 0.987) are worse mostly because of the smaller ring in pixels: measured
over ideal extinction ratio is about 2.7 on both dates. The ring CV varies about half as much
across the jun4 sweeps. In may8 the null tracked the ring (100%, 104%) and the two EOD axes were
orthogonal within about 3 degrees; the 14-degree rotation of EOD35 appears only in jun4, and
EOD34 moved the donut along camera y in may8 but x in jun4.

## EOD step response (October 2026)

Measured results: NAS `EOD Driver test/EOD_delay/10-16-26 high speed/{EOD34,EDO35}`. The folder
`EDO35` is a misspelling of EOD35. Scope stamps: EOD35 16 Oct 2026, EOD34 19 Oct 2026 (a
recapture). Analysis: MicroscopeMinFlux.jl `dev/analysis/EOD_delay_thesis.jl` at 4655371
(branch worktree-galvo-delay-analysis). Per-capture numbers are in
`delay_edges_summary.csv`.

Bench:

- CH1 is the HVA200 monitor output.
- CH2 is the PDQ80A quadrant detector's difference output (150 kHz specified). It swings
  symmetrically through 0 V: ±92 mV for EOD34, ±164 mV for EOD35.
- Square drive at 1–50 kHz. The generator amplitude is not in the files. Between settled levels
  the monitor swings 3.9 Vpp for EOD34 (78 V at the crystal, recorded 2026-10-19) and 5.8 Vpp for
  EOD35 (116 V, 2026-10-16); the two units were driven at different amplitudes.
- The PDQ80A was not characterized on its own. The whole measured response (delay and both
  stages) is of the size the detector could produce, so the text reports it as an upper bound on
  the deflector's response.
- Whether the X or Y difference output was used is not recorded.

Corrections to the first summaries:

- **Rise times at 1–8 kHz.** The 13–15 µs values were 2.5-sample Gaussian smoothing at
  2 µs/sample.
- **Rise times at higher frequency.** The apparent shortening with frequency was the half period
  truncating the slow stage.
- **Delay.** It now runs from the drive's 50% crossing; on 8-bit data the drive's 10% crossing
  fires on noise.
- **Duplicates.** EOD34 5 and 8 kHz are copies of 2 kHz, and EOD35 8 kHz is a copy of 5 kHz.

Key numbers (10–50 kHz):

- **Delay to 10% of throw:** EOD34 0.44–0.53 µs, EOD35 0.42–0.50 µs. Falling edges agree within
  0.06 µs.
- **Two-stage fit:**

  | Unit | t0 (µs) | Fast share | τf (µs) | τs (µs) |
  |---|---|---|---|---|
  | EOD34 | 0.46 | 0.41 | 0.32 | 3.69 |
  | EOD35 | 0.36 | 0.59 | 0.85 | 2.83 |

- **Fraction of throw reached:**

  | Unit | at 5 µs | at 10 µs | at 25 µs |
  |---|---|---|---|
  | EOD34 | 0.80–0.82 | 0.96–0.97 | 1.00 |
  | EOD35 | 0.91–0.94 | 0.98–1.00 | 1.00 |

  One 8 mV level of CH2 is 4% of the EOD34 throw and 2% of EOD35's, and settled levels differ by
  2–3% between captures, so the text rounds these to about 0.80 / 0.96 and 0.92 / 0.99.
- **Delay against frequency.** The rise from 10 to 50 kHz follows the sample interval (0.4 to
  0.1 µs); resampled to a common 0.4 µs there is no significant trend.

| Figure | Shows |
|---|---|
| `eod-delay-trace-50khz` | drive and both responses over three edges at 50 kHz |
| `eod-delay-step-response` | 10 kHz edge-averaged step, two-stage fit, ideal 150 kHz detector |
| `eod-delay-vs-frequency` | delay against frequency, rising ±SEM, falling ×, unresolved hollow |
| `eod-delay-settled-fraction` | fraction of throw at 5, 10, 25 µs against frequency |
| `eod-delay-trace-10khz` | copied but not used in the manuscript |

Manuscript figure: `fig:eod-delay` (2×2).

## Galvanometer pair (September–October 2026)

Data: `Y:\Projects\NSF-MINFLUX\projects\Data\Evaluation Experiments\Galvo\`. Setup drawing:
`optics_svg/EOD/galvo_setup.png` (Photoshop source `galvo.psd` beside it) → `galvo-setup.png`.

Bench, in path order (user, 2026-11-02): 642 nm laser → M1 → M2 → G1 (X galvo) → L1 → L2 → G2
(Y galvo) → L3 → camera. L1–L2 is a 1:1 4f relay (both f = 100 mm) imaging G1 onto G2. The camera
sits at the focal plane of L3 (f = 100 mm) for the angle calibration; for every time-resolved run a
bare PDQ80A sits 200 mm from the galvo (standoff measured; confirmed by the user 2026-11-02).

Hardware: Cambridge Technology 6230K + Model 671 servo, 12 mm Si mirrors, factory-set for 40°
optical p-p over ±10 V = 2.0 optical °/V (quote QU200428gt). The "4.0 °/V" in the run notes is
the 671's generic 0.5 V/mech° factor and does not apply. "Off" in the on/off runs = servo driver
powered off (user).

Data folders: angle calibration `9-16-2026/1v-1v sweep`; power cycling `off-on comparation` and
`9-28-2026`; return and drift `9-30-2026 drift`; step response `10-2-2026_xy_high_speed`; delay
`10-7-2026 delay` and `10-16-2026 small amp delay`. The numbers used in the text are in the
re-analysis section at the end of this file.

Axis names: G1 steers in the table plane, so its shaft is vertical; G2 steers out of it, shaft
horizontal. The instrument record (`instrument/subsystems/galvo/README.md`, "as built") calls the
shaft-horizontal scanner X, the reverse of this bench, so the thesis table names each column by
its shaft too.

Stated as fact in the text (confirmed by the user 2026-11-02): Y/X = 0.712 ≈ cos 45° = 0.707, which fits G2
rotating about an axis in its plane of incidence (45° fold, scanning out of the table plane).

## Deflector drive circuit (13 March 2026)

Source: `EOD Driver test/amp_vol/` → `eod-drive-circuit.png` (schematic export), with the user's
report `impedance missmacth report .docx` and ramp plots `ramp_test_no_amp.png` (direct drive),
`ramp_test_amp.png` (buffered, before decoupling) and `ramp_test.png`.

Numbers from the report: HVA200 input measured at 1.002 and 1.045 kΩ; DAQ current at saturation
6.70 and 7.68 mA → 6.71 and 8.03 V, within about half a volt of the plateaus. LF411 followers run from ±15 V
(report). Decoupling capacitors on the rails removed the supply noise.

Discrepancies resolved in the text:
- The report says the USB-6001 AO is rated ±2 mA. The NI spec sheet gives ±5 mA continuous and
  ±11 mA short-circuit, so the text uses ±5 mA.
- The schematic labels the op-amp rails ±5 V and the caps 100 µF. The report says ±15 V and 100 nF.
  The text follows the report (±10 V out is impossible from ±5 V rails), so the schematic labels
  should be corrected. The schematic also numbers the op-amp pins as for a dual package; on the
  LF411 the output is pin 6 and V+ pin 7. The caption says so.
- The report's "Unit 1/Unit 2" saturating at 6.71/8.04 V is the reverse of the ramp plot (AO0/HVA1
  about 7.5–7.8 V, AO1/HVA2 about 6.6–6.8 V), so the text does not assign the two values to units.

### Re-analysis used in the text (peer, 2026-11-02, `dev/analysis/galvo_thesis.jl` @ a4acb2e)

CSVs sit beside the figures on the NAS. The fit errors on the scale factors (±0.0005, ±0.0001 °/V)
understate the uncertainty: the narrow sweeps differ by up to 0.55%, the x slope varies 2.5%
across the range, and focal length and pixel pitch enter at the percent level. The text quotes
2.03 and 1.44 °/V.

| Figure | Key numbers |
|---|---|
| `galvo-cal-angle` | X 2.0287 ± 0.0005 °/V (183 frames), Y 1.4446 °/V (187); ±0.1 V sweeps 2.0312 / 1.4525 (folder `sweep_x_…163844` is really Y) |
| `galvo-cal-residuals` | X rms 6.2 µm, quadratic −0.0139 °/V²; Y rms 0.5 µm, none |
| `galvo-cal-bow` | Y bow 28.8 ± 0.1 µm/V² vs f·φ²/2 = 31.8 predicted; X 2.4 µm/V². Scan axes 7.6° off orthogonal |
| `galvo-onoff-landing` | 12 settled ON readings, 4.5 min: sd x 0.29 / y 0.47 µm; noise 0.15 / 0.16; trend −0.12 / +1.04 µm/min. µm from the erf spot model (w = 0.841 mm) |
| `galvo-drift-return` | X 0.22 µm scatter, −0.44 µm/min (−1.50 µm in 3.59 min); Y 0.63 µm, +0.06 µm/min. Dwell SEM 0.12 / 0.14 µm |
| `galvo-step-*` | erfinv-linearised; overshoot X 1.6–1.8 %, Y 0.33–0.49 %; settling ±2 % from the 10 % point X 240–258, Y 274–288 µs; 10–90 X 198–205, Y 211–218 µs |
| `galvo-delay-amplitude`, `-rise-`, `-edges` | 10-16: drive 50 % → 10 % 152–168 µs, → 50 % 246–261 µs, 10–90 201–213 µs, X = Y, flat 10–100 mVpp; X 5 mVpp unresolved |
| `galvo-delay-frequency` | 10-7 (0.52 Vpp): QPD saturated; the X 312/240 rise/fall split is gap-crossing geometry, not the axis; rise/fall mean X 276–278, Y 270–275 µs |

## Review of 2026-11-16

A factual-accuracy review of the manuscript was answered on 2026-11-18. The re-analyses behind the
changed numbers are committed on `MicroscopeMinFlux.jl` branch `worktree-galvo-delay-analysis`:

| Commit | Script | Answers |
|---|---|---|
| `ac39811` | `dev/analysis/polarization_angle_step1.jl` | sensitivities with step 1 dropped, half-range slopes and linearity |
| `f0a1b80` | `dev/analysis/review_2026_11_16/b3_*.jl`, `donut_funcs.jl` | null against ring under deflection, m1 along the axis, NCC sawtooth floor |
| `5ded345` | `dev/analysis/review_2026_11_16/s9_*.jl` | peak counts and noise-limited R² ceiling at each station |
| `d7ca348` | `dev/analysis/review_2026_11_16/n4_stage.jl`, `xcorr_funcs.jl` | plateau widths at 0.97, 0.95 and 0.90 |
| `47e3e91` | `dev/analysis/review_2026_11_16/s10_donut.jl` | null bounds, sweep range and darkest-spot bias |

The eight polarization figures were regenerated from `47e3e91` with step 1 dropped from every
panel and fit; their sidecars name that commit. The other review numbers (B3, S9, S10, N4, the
delay resampling and drive amplitudes) are in the text only and have no figure.

## Instrument beam path (abstract page)

`minflux-instrument-path.png` is the instrument schematic from slide 5 ("Minflux setup") of the
honors presentation, cropped of its blank margins (2026-12-10). It is not produced by the refresh
script and has no manifest entry. It shows the full steering path: fiber, EOD x, half-wave plate,
relays RL1-RL3, EOD y, M1, relays RL4-RL6, quarter-wave plate, 2pi phase plate, M2, relays RL7-RL8,
Galvo x, relays RL9-RL10, Galvo y, RL11, tube lens TL1 (180 mm) and objective. The step-response
arrangement of the EOD chapter is drawn in TikZ in `main.tex`, not as a file.
