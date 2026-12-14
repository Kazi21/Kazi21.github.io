# Flow benchmark — acceptance criteria (release 2026.12)

Written on 10 November 2026, before the first formal run of `t_flow.js`, `reference_flow.py` and `browser_flow.js`.
Rules as for the other Continuum Lab experiments: criteria are fixed before evaluation, failing runs are kept, a FAIL is
never turned into a PASS, and nothing here is described as verified against OpenFOAM.

**What had been seen before these criteria were written.** While the plan was prepared (10 November 2026), values were
extracted from the published figures and compared with hand calculations. The reproduction criterion below (PR) was
therefore not preregistered for those values; it is the generic rule "within twice the combined extraction uncertainty",
and every record reports the normalised deviation z so that the margin is visible. The numerical criteria (P) do not
depend on any figure value.

**Three separate reports.**

1. *Numerical verification* (P): does the code solve the stated equations? Pass/fail.
2. *Source-curve reproduction* (PR): with the parameters read from the source paper, does the code return the model
   values the paper plots? Pass/fail within the extraction uncertainty. Parameters are taken from their own figures
   (Figs. 5a, 8a–c), never from the curve that is being compared.
3. *Agreement with molecular dynamics*: retrospective differences between the model and the published MD points.
   They are reported as numbers and carry no PASS or FAIL. No case is called a qualified prediction until an
   intended-use accuracy requirement has been written down and tested on an independent condition; no published case
   provides such a condition yet.

## Case under test

`pccp2024-water-cnt2020` in `lab/continuum/flow/data/cases.json`: water in a (20,20) tube, Phys. Chem. Chem. Phys. 26,
19069 (2024). Declared configuration: tube length 6.4 nm, gradient ΔP/L, slip-velocity form (Eqs. 3 and 5). Extraction
uncertainties are 2.5 px on the figure axis, taken as one standard uncertainty u.

Normalised deviation: z = (model − source) / sqrt(u_model² + u_source²), where u_model propagates the uncertainties of the
inputs (ΔP, viscosity, slip velocity, D′) to first order and u_source is the extraction uncertainty of the plotted value.

## Numerical verification (Node, `node tools/continuum/flow/t_flow.js`)

| # | Check | Criterion |
|---|---|---|
| P1 | Zero drive | With ΔP = 0 and zero slip velocity the profile is exactly 0 at 201 radii and Q = 0 exactly |
| P2 | Reversal | Reversing ΔP and the slip velocity reverses u(r) at 201 radii and Q; largest relative deviation ≤ 1 × 10⁻¹² |
| P3 | No-slip limit | The slip-velocity form with zero slip equals Hagen–Poiseuille: u(0) = R²G/(4μ) and Q = πR⁴G/(8μ) within 1 × 10⁻¹² (relative), at D and at D′ |
| P4 | Flow rate equals the integral of the profile | Q against 2π∫u r dr by composite Simpson quadrature (2000 intervals) within 1 × 10⁻⁹ (relative), for both families, both boundaries and three viscosities (12 combinations) |
| P5 | Mean velocity | Q/(πR²) equals u_s + R²G/(8μ) within 1 × 10⁻¹² (relative) for the same 12 combinations |
| P6 | Equivalent slip length | The slip-length form with L_s = 2μu_s/(GR) returns the slip-velocity profile at 201 radii and the flow rate within 1 × 10⁻¹² (relative) |
| P7 | Entrance resistance without double counting | With a series resistance cμ/R³: Q = ΔP/(R_ends + R_tube); interior and end pressure drops sum to ΔP; the profile computed with the interior gradient integrates to Q; all within 1 × 10⁻⁹ (relative), for c = 3 and c = 1 |
| P8 | Units | 1 pL/s = 1 × 10⁻¹⁵ m³/s and 1 MPa/nm = 1 × 10¹⁵ Pa/m; conversions there and back within 1 × 10⁻¹⁵ (relative) |
| P9 | Independent implementation | `reference_flow.py` (separate Python code, quadrature for the flow rate) agrees with the JavaScript module for every enabled combination: profile at the MD radii, flow rate, mean velocity and the entrance-resistance fraction, within 1 × 10⁻⁹ (relative) |
| P10 | Guards | Non-positive radius, viscosity or length, an unknown model family, boundary or viscosity, a disabled case and an entrance-resistance request at zero drive are each refused with an error (8 probes, 8 refusals) |
| P11 | Uncertainty propagation | The module's first-order standard uncertainty of Q (from the extraction uncertainties of ΔP, viscosity, slip velocity and D′) equals a propagation by central finite differences on each of those inputs, combined in quadrature, within 1 × 10⁻⁶ (relative), for the 12 combinations. Added on 10 November 2026 before run 3; see the record of runs |

## Source-curve reproduction (Node, same program)

| # | Check | Criterion |
|---|---|---|
| PR1 | Fig. 6a, curve at D: curvature | Model ΔP/(4μL) with the interfacial viscosity against the fitted curvature of the published curve; −2 ≤ z ≤ 2 |
| PR2 | Fig. 6a, curve at D: wall value | Slip velocity at D (Fig. 5a) against the end value of the published curve; −2 ≤ z ≤ 2 |
| PR3 | Fig. 6a, curve at D′ | Curvature, end radius (D′/2 from Fig. 8a) and wall value (slip velocity at D′, Fig. 5a) against the published curve; each −2 ≤ z ≤ 2 |
| PR4 | Fig. 7a, Eq. 5 at D, experimental viscosity | Model flow rate against the plotted value; −2 ≤ z ≤ 2 |
| PR5 | Fig. 7c, Eq. 5 at D, Green–Kubo and interfacial viscosity | Model flow rates against the two plotted values; each −2 ≤ z ≤ 2 |
| PR6 | Fig. 7a, Eq. 5 at D′, experimental viscosity | Model flow rate against the plotted value; −2 ≤ z ≤ 2 |

The same six comparisons with the alternative tube length of 6.0 nm are recorded for information and are not judged.

## Browser (Chromium, `node tools/continuum/flow/browser_flow.js`)

| # | Check | Criterion |
|---|---|---|
| PB1 | Load | `lab/continuum/flow.html` returns HTTP 200; no page error; no request outside the site, and every request of the page succeeds (no HTTP status of 400 or more; from release 2026.12.2); from release 2026.12.6 the footer names the website version, the `version` of `health.json` (2026.12.6), and `data-version` names the release of `cases.json`, the dataset version (2026.12.4); before release 2026.12.6 both showed the release of `cases.json` (2026.12.4, 2026.12.3, 2026.12.2, 2026.12.1 and 2026.12) |
| PB2 | Default state | The (20,20) case with the slip-velocity form at D and the interfacial viscosity is selected; flow rate, mean velocity and difference from MD in the page state equal the Node record within 1 × 10⁻¹² (relative), and the displayed text shows them to three significant figures; evidence label "Published-case reconstruction" (from release 2026.12.1; "Reconstruction" before) |
| PB3 | Plot | Six MD points, one classical curve and one model curve are drawn; the boundary band is absent; the model values at the six MD radii in the page state equal the Node record within 1 × 10⁻¹² (relative) |
| PB4 | Model choices | For all 12 combinations of family, boundary and viscosity selected through the page controls, flow rate and mean velocity equal the Node record within 1 × 10⁻¹² (relative) |
| PB5 | Boundary comparison | Off on load; switching it on draws the second curve and a band labelled "Boundary-convention sensitivity" (from release 2026.12.2; "Boundary-choice sensitivity" before); switching it off removes both |
| PB6 | Entrance-resistance sensitivity | Off on load; switching it on shows the remaining flow fraction equal to the Node record within 1 × 10⁻¹² (relative), names the assumption c = 3, and the flow rate equals fraction × the value without end resistance |
| PB7 | Cases not yet enabled | The four other cases are listed with their reasons, cannot be selected, and the page state stays on the enabled case |
| PB8 | Layout, keyboard and motion | No horizontal scrolling at 360, 390, 768 and 1440 px; every control is reached by Tab and shows a focus outline (of the view tabs, the selected one, as in the tabs pattern; from release 2026.12.2); with reduced motion the tracers do not move (two frames 600 ms apart are identical) and without it they do |
| PB9 | Retired addresses | From release 2026.12.2 (before: "Experiment switch", three entries on the benchmark, ion and water pages). `lab/continuum/` and `lab/continuum/water.html` return HTTP 200 with a notice: a heading that says the experiment has been retired, `noindex` in the robots meta element, a link "Open the Continuum Lab" that opens `lab/continuum/flow.html` with the case ready, no page error and no failed request. Six files excluded from the deployment answer 404: `lab/continuum/ions/app.js`, `lab/continuum/worker.js`, `lab/continuum/continuum.css`, `lab/continuum/core/solver.js`, `tools/continuum/ions/t_ions.js`, `tools/continuum/openfoam/run_all.sh`. No link on `index.html`, `lab/continuum/flow.html`, `evidence/models/`, `lab/cnt/`, `lab/water/`, `evidence/nacl-water-cnt/index.html` or `evidence/nacl-water-cnt/source.html` resolves to `lab/continuum/`, `lab/continuum/index.html` or `lab/continuum/water.html` |
| PB10 | Both error measures | On load at 1440 × 1000 and at 390 × 844 px: the results show the flow-rate difference and the velocity-profile difference (root-mean-square) from molecular dynamics as separate entries, each equal to the Node record to three significant figures, with a sentence directly below them that (from release 2026.12.6) begins "Measured slip brings the calculated flow rate closer to the published MD value than the no-slip baseline." and contains "Flow rate integrates velocity with radial weighting; profile RMS compares relative differences at the sampled radii."; both comparisons in that sentence hold in the Node record (the absolute flow-rate difference of the default combination is smaller than that of the classical form at D with the interfacial viscosity, and the profile rms of the default combination is larger than its absolute flow-rate difference); at 1440 × 1000 px with "Classical, no slip" selected through its accessible name, the sentence begins "Flow rate integrates velocity with radial weighting;" and does not contain "Measured slip". The evidence label, the result texts and that sentence are at least 12 px high and not clipped; every text in the plot renders at least 10 px high. Added for release 2026.12.1, before its first run; sentence criterion changed in release 2026.12.6 (before: the sentence "Agreement in total flow does not establish agreement in the local velocity profile.") |
| PB11 | Controls beside the plot | The model choice (radio buttons with the accessible names "Slip-velocity form" and "Classical, no slip" in a group named "Model") and the checkbox named "Compare boundary definitions" sit inside the figure that holds the plot; while the case sheet has one enabled case and one drive, no case or pressure selector is shown and the case description names the tube, the temperature and the pressure drop. Added for release 2026.12.1, before its first run |
| PB12 | Main links | On the home page the hero holds exactly one link to `lab/continuum/flow.html`, "How does wall slip change water flow?" in the "At a glance" box (from release 2026.12.6; before: the hero button "Compare molecular and continuum flow"), and it and the Continuum Lab card's primary link "Open the flow comparison" each open `lab/continuum/flow.html` with the case ready; the Live Water Lab and trajectory-inspector cards come before the Continuum Lab card; the card has that one action and no "Further experiments" section (from release 2026.12.2; before: "Further experiments" closed on load, with links that opened the ion and water experiments). Added for release 2026.12.1, before its first run |
| PB13 | Three views of one case | A tab list named "Views of this case" holds three tabs with the accessible names "Velocity profile", "Boundary sensitivity" and "Flow rate & evidence". On load the first is selected, its section is shown, the other two sections are hidden and the comparison is off. Clicking "Boundary sensitivity" switches the comparison on and shows only its section; its table gives, for the carbon-centre and the first-density-peak conventions, the effective radius (D/2 and D′/2 of the case sheet, three decimals), the slip velocity of that convention (case sheet) and the flow rate (Node record, three significant figures), and the same molecular-dynamics flow rate for both rows. ArrowRight on that tab selects "Flow rate & evidence" and moves the focus to it; its table shows the model flow rate, the MD flow rate, the flow-rate difference and the profile rms equal to the Node record to three significant figures, and its list gives the tallies of `validation.json` and names independent physical validation as not established. "Classical, no slip" chosen before a change of view is kept, and the evidence table then shows the classical flow rate of the Node record. Clicking "Velocity profile" switches the comparison off. In every view the page state equals the Node record within 1 × 10⁻¹² (relative). Added for release 2026.12.2, before its first run |
| PB14 | Phone hierarchy, compact case | At 390 × 844 px the model choice and the top of the velocity plot lie within the first screen (the plot's top less than 844 px below the top of the page) and the plot comes before the cutaway. At 1440 × 1000 px the case information takes two lines (each of its two text lines is one line box) and the page shows exactly one evidence badge. Added for release 2026.12.2, before its first run |
| PB15 | Model-dependent boundary wording | From release 2026.12.3. At 1440 × 1000 px on "Boundary sensitivity" (comparison on): with "Classical, no slip" selected through its accessible name, the explanation above the boundary table reads "Both boundary conventions impose zero velocity at the boundary. Changing the convention changes the effective radius; the pressure gradient, viscosity and MD reference remain unchanged.", the legend lists "Classical no-slip model at D′", and no text of that view, of the view's lead line, of the legend or of the comparison line under the plot says that a convention uses its own or its associated slip velocity; both rows of the table show "0 (no slip)" and a flow rate equal to the Node record (classical, interfacial viscosity) to three significant figures. With "Slip-velocity form" selected again, without reloading, the explanation reads as in release 2026.12.2 ("The two rows are two continuum boundary conventions … Each uses its associated slip velocity …") and the legend lists "Same model at D′, with the slip velocity of that convention". In both models the note under the table names the radial ranges of the molecular-dynamics points that enter the two rms values, r = 0.115–1.247 nm and r = 0.115–0.795 nm. No page error. |

## Record of runs

- **Run 1 (10 Nov 2026): 16 PASS** (P1–P10, PR1–PR6; `../results/t_flow.2026.12-run1.json`, with the Python side in
  `../results/flow_python.2026.12-run1.json`). First formal run, with the criteria above.
- **Run 2 (10 Nov 2026): 16 PASS**, every number as in run 1 (`../results/t_flow.2026.12-run2.json`). Only the wording
  of the detail texts changed (three significant figures, the viscosity names, the Python and SciPy versions in the
  record).
- **Written before run 3 (10 Nov 2026).** Two changes, no change of a criterion or threshold:
  1. *Correction.* In runs 1 and 2 the test program propagated the uncertainty of D′ into the two terms of Eq. 5 as if
     they were independent. Both terms contain the same radius, so their contributions add before squaring. This
     affects the model uncertainty of PR6 only (the one flow comparison at D′). The propagation now lives in the
     module (`flowUncertainty` in `lab/continuum/flow/core.js`), because the page also shows the uncertainty of the
     flow-rate difference, and the test program uses it for PR4–PR6.
  2. *Addition.* P11 checks that propagation against central finite differences. It was written before it was run.
- **Run 3 (10 Nov 2026): 17 PASS** (P1–P11, PR1–PR6; `../results/t_flow.2026.12-run3.json`). The
  correction changes one number: the model uncertainty of PR6 from 0.000512 to 0.000517 pL/s, and its z from +1.32 to
  +1.31. P11: largest relative difference from the finite-difference propagation 3.2 × 10⁻¹¹. Every other number as in
  runs 1 and 2. Largest |z| of the reproduction checks: 1.31 (PR6); the next is 1.01 (PR2).
- **Run 4 (10 Nov 2026): 17 PASS**, every verdict and detail text identical to run 3 (`../results/t_flow.json`,
  `../results/flow_python.json`). Only the record changed: it now also lists the z values of the comparisons with the
  alternative tube length as numbers, which the page prints. Kept as `../results/t_flow.2026.12-run4.json`.
- **Written before run 5 (10 Nov 2026): three readings corrected; no criterion or threshold changed.** A check of the
  case sheet against the figure images showed that three values had been read from triangle markers as the centroid of
  the marker area. The plotting program places the value at the centre of the marker's bounding box, 2.4–2.8 px
  higher. The (6,6) point of Fig. 7a decides between the two: Eq. 5 gives +0.00005 pL/s there; the centroid reads
  −0.00020 pL/s and the bounding-box centre +0.00004 pL/s. Re-read by bounding-box centre:
  - Green–Kubo viscosity, Fig. 8c (an input): 0.640 → 0.648 mPa·s;
  - Eq. 5 at D with Green–Kubo viscosity, Fig. 7c (the published value of PR5): 0.0231 → 0.0233 pL/s;
  - Eq. 5 at D′ with experimental viscosity, Fig. 7a (the published value of PR6): 0.0112 → 0.0114 pL/s.
  Every other value of the case sheet was read from a circle, a square, an asterisk or a curve, for which the two
  centres coincide. The second published value of the default combination (Fig. 9b, a triangle; not used by a check)
  is now recorded as 0.0244 instead of 0.0241 pL/s, and the molecular-dynamics flow rate of Fig. 9b is flagged as read
  from a partly covered marker. The corrections move PR5 and PR6 towards agreement. Both passed before (z = +0.48 and
  +1.31), so no verdict depends on them. `digitize_fig.py` gained the option `centre='bbox'`.
- **Run 5 (10 Nov 2026): 17 PASS** (P1–P11, PR1–PR6; `../results/t_flow.json`, `../results/flow_python.json`), with the
  corrected readings. PR5: z = +0.24 (Green–Kubo, was +0.48) and +0.32 (interfacial, unchanged); PR6: z = +0.95 (was
  +1.31). Largest |z| of the reproduction checks: 1.01 (PR2). The numerical checks and the reported agreement of the
  default combination are unchanged (flow rate +16.0 %, profile rms 32.5 %). The record for the released files.

### Browser checks

- **Browser run 1 (10 Nov 2026): 9 PASS** (PB1–PB9; `../results/browser_flow.2026.12-run1.json`), the first formal run,
  Chromium 141.0.7390.37 (headless shell). Page and Node record agree exactly for the default state, the six profile
  values, all 12 combinations, the second boundary and the entrance-resistance fraction (largest relative difference 0).
- **Written before run 2.** After run 1, files that the page loads changed, without any change of a criterion: the
  page's check records (`validation.json` now carries the browser record), `flow/app.js` (a linked panel is scrolled to
  once the page has been filled; the Pause button changes its label only), `flow/flow.css` (spacing of two notes),
  `flow.html` (one sentence on the bulk viscosity) and, for PB9, the ion and water pages, which were rebuilt with their
  own new records.
- **Browser run 2 (10 Nov 2026): 9 PASS** on the final files (`../results/browser_flow.json`). Every detail text as in
  run 1; `validation.json`, written again from this record, is byte-identical to the file the run used. The record for
  the released files.

## Release 2026.12.1 (16 November 2026; written before any run of this release)

A presentation update decided by Ehsan: the first screen of `flow.html` gets a new subtitle and introduction, the
evidence label "Published-case reconstruction", a case description in place of the case and pressure selectors while
one case and one drive are available, the model choice and "Compare boundary definitions" beside the plot, the
velocity-profile difference as its own result next to the flow-rate difference, and "Additional cases" lower on the
page. The home page links its main buttons to this page. The model, its defaults, the case values, the uncertainty
treatment and every numerical criterion are unchanged.

- **Criteria texts changed (wording follows the page, thresholds unchanged):** PB1 names the release through
  `cases.json` instead of a fixed number; PB2 expects the label "Published-case reconstruction".
- **Procedures changed (criteria unchanged):** PB8's list of controls no longer contains the case and pressure
  selectors, which stay in the page, hidden, while one case and one drive are available; PB7 keeps its procedure (the
  hidden case selector still carries the four other cases, disabled, and the list of reasons moves to "Additional
  cases").
- **Added:** PB10 (both error measures, readable at desktop and phone width), PB11 (controls beside the plot, accessible
  names, case description) and PB12 (main links from the home page). Screenshots of the new layout had been seen
  when these criteria were written; their thresholds (12 px for text, 10 px for plot text) are the usual minimum sizes
  for body and figure text, not values read off the screenshots.
- **Release check, not a criterion:** every number in `t_flow.json` (verification, reproduction, reported agreement and
  the expected values the browser checks use) must equal the record of run 5; the page must still show 0.0269 pL/s,
  +16.0 % and 32.5 % on load. A difference would mean the presentation edits changed a calculation.

### Runs of release 2026.12.1

- **Run 6 (16 Nov 2026): 17 PASS** (`../results/t_flow.json`). Every number of the record (verification,
  reproduction, reported agreement and the expected values) is identical to run 5 (`../results/t_flow.2026.12-run5.json`);
  only the date and the release of the case file differ. The presentation edits did not change a calculation.
- **Browser run 1 of 2026.12.1 (16 Nov 2026): 12 PASS** (PB1–PB12; `../results/browser_flow.2026.12.1-run1.json`), with
  the criteria written above before any run. PB10: smallest result or label text 12.8 px and smallest plot text 11.0 px
  at 1440 and 390 px, nothing clipped. PB12: both main links open this page; "Further experiments" is closed on load.
- **Written before browser run 2.** After run 1 the page's check records (`validation.json`, now with the PB1–PB12
  record) and the ion and water pages (rebuilt with their new suite records) changed. No criterion changed.
- **Browser run 2 of 2026.12.1 (16 Nov 2026): 12 PASS** on the final files (`../results/browser_flow.json`). Every
  detail text as in run 1; `validation.json`, written again from this record, is byte-identical to the file the run
  used. The record for the released files.

## Release 2026.12.2 (16 November 2026; written before any run of this release)

A focused revision decided by Ehsan. The flow comparison becomes the whole public Continuum Lab: title "The Continuum
Lab", subtitle "Molecular boundaries and nanoscale flow" and a new introduction; the three-entry experiment switch is
replaced by three views of the same case ("Velocity profile", "Boundary sensitivity", "Flow rate & evidence") that
share one state and one set of controls; the ion-transport and membrane experiments leave the public site (their
addresses show a notice; their files, criteria and records, including the F2–F4 failures, are in the development
archive and in the repository history). The boundary comparison is described as two continuum conventions, each with
its own radius and slip velocity, against one unchanged molecular-dynamics reference. The model, its defaults, the case
values, the uncertainty treatment and every numerical criterion are unchanged. Release 2026.12.1 was not deployed; its
records are kept as `../results/t_flow.2026.12.1-run6.json` and `../results/browser_flow.2026.12.1-run2.json`.

- **Criteria texts changed (thresholds unchanged):** PB1 adds that every request succeeds (files that left the
  deployment would fail); PB5 expects the band label "Boundary-convention sensitivity"; PB8's procedure includes the
  selected view tab.
- **Replaced:** PB9 (the experiment switch no longer exists) now checks the retired addresses, the exclusions and the
  absence of links to the retired pages. PB12 no longer expects "Further experiments".
- **Added:** PB13 (three views of one case, shared state, the boundary and evidence tables against the Node record)
  and PB14 (phone hierarchy, compact case, one evidence badge). The new layout had been seen during development when
  these criteria were written; the thresholds are the brief's requirements (plot and model choice within the first
  phone screen, case information in two lines, one badge), not values read off the screenshots.
- **Release check, not a criterion:** every number in `t_flow.json` must equal the records of runs 5 and 6; the page must
  still show 0.0269 pL/s, 4.66 m/s, +16.0 % and 32.5 % on load and 0.0129 pL/s at D′. A difference would mean the
  revision changed a calculation.

### Runs of release 2026.12.2

- **Run 7 (16 Nov 2026): 17 PASS** (kept as `../results/t_flow.2026.12.2-run7.json`). Every number of the record is
  identical to runs 5 and 6; only the date and the environment line differ. The revision did not change a calculation.
- **Written before run 8.** `t_flow.js` now describes the default combination as "slip-velocity form at the
  carbon-centre boundary D …" (before: "at the wall position D"), and a comment no longer says "reported, not judged".
  Wording only; no criterion, threshold or computation changed.
- **Run 8 (16 Nov 2026): 17 PASS** (`../results/t_flow.json`). Identical to run 7 except the date and that description;
  the expected values the browser checks use are unchanged. The record for the released files.
- **Browser run 1 of 2026.12.2 (16 Nov 2026): 14 PASS** (PB1–PB14; `../results/browser_flow.2026.12.2-run1.json`), with
  the criteria written above before any run. PB9: both retired addresses show the notice and lead to the Continuum Lab;
  six excluded files answer 404; no link to a retired address on seven pages. PB13: the boundary table gives R = 1.356
  and 0.962 nm, u_s = 3.89 and 4.04 m/s and Q = 0.0269 and 0.0129 pL/s, as the case sheet and the Node record. PB14:
  on a 390 × 844 px screen the model choice ends at 651 px and the plot starts at 703 px.
- **Written before browser run 2.** After run 1 the page's check records (`validation.json`, now with the PB1–PB14
  record and run 8) changed. No criterion changed.
- **Browser run 2 of 2026.12.2 (16 Nov 2026): 14 PASS** (`../results/browser_flow.2026.12.2-run2.json`). Every detail
  text as in run 1 except PB13, whose evidence list now shows the browser tally of the new records ("14 of 14 pass"
  instead of "12 of 12 pass"). `validation.json` written from this record therefore differs from the file the run used
  in that one text.
- **Written before browser run 3.** Only `validation.json` changed (the PB13 text above). No criterion changed.
- **Browser run 3 of 2026.12.2 (16 Nov 2026): 14 PASS** (`../results/browser_flow.2026.12.2-run3.json`). Every
  detail text as in run 2; `validation.json`, written again from this record, is byte-identical to the file the run
  used.
- **Written before browser run 4.** A look at the phone previews showed the boundary table's caption running off the
  scrolled table and the evidence table's last column squeezed to one word. The caption moved into a paragraph above
  the table (`aria-describedby`), and the two tables got minimum column widths for phones. Layout of the two view
  tables only; no criterion changed.
- **Browser run 4 of 2026.12.2 (16 Nov 2026): 14 PASS** on the final files (`../results/browser_flow.json`). Every
  detail text as in runs 2 and 3; `validation.json`, written again from this record, is byte-identical to the file the
  run used. The record for the released files. Run 3 is kept as `../results/browser_flow.2026.12.2-run3.json`.

## Release 2026.12.3 (17 November 2026; written before any run of this release)

A wording correction decided by Ehsan after a review of the live release 2026.12.2 (commit 3c6b8bd). With "Classical,
no slip" selected, the "Boundary sensitivity" view still said that each boundary convention uses its associated
measured slip velocity (the explanation above the table, the view's lead line and the legend entry of the second curve),
while the table correctly showed zero slip in both rows. These texts now follow the selected model. With the classical
model the explanation reads "Both boundary conventions impose zero velocity at the boundary. Changing the convention
changes the effective radius; the pressure gradient, viscosity and MD reference remain unchanged." and the legend entry
reads "Classical no-slip model at D′" (at D when D′ is selected); with the slip-velocity form they are unchanged. The
model section adds one sentence for the classical model. The note under the boundary table now names the radial range
of the molecular-dynamics points that enter each rms value. The two retirement notices give the date the retirement
went live, 17 November 2026 (before: 16 November, the build date). No calculation, default, case value, uncertainty or
numerical criterion changes.

- **Added:** PB15 (model-dependent boundary wording), in the table above.
- **Criteria texts changed (thresholds unchanged):** PB1 names release 2026.12.3.
- **Release check, not a criterion:** every number in `t_flow.json` must equal the records of runs 7 and 8; the page must
  still show 0.0269 pL/s, 4.66 m/s, +16.0 % and 32.5 % on load and 0.0129 pL/s at D′, and 0.00444 and 0.00112 pL/s for
  the classical model at D and D′. A difference would mean the correction changed a calculation.

### Runs of release 2026.12.3

- **Run 9 (17 Nov 2026): 17 PASS** (`../results/t_flow.json`). Every number of the record is identical to run 8; only
  the date and the environment line differ. The correction did not change a calculation. Run 8 is kept as
  `../results/t_flow.2026.12.2-run8.json`; browser run 4 of 2026.12.2 as `../results/browser_flow.2026.12.2-run4.json`.
- **Browser run 1 of 2026.12.3 (17 Nov 2026): stopped by a program error before PB15.** PB1–PB14 passed with the same
  details as browser run 4 of 2026.12.2, apart from the version and the smallest plot text (11.7 px). PB15 was placed
  after the line that closes the browser, so it could not open a page; no verdict for PB15, and no record was written
  (`browser_flow.json` stayed the record of 2026.12.2). The log is kept with the review records.
- **Written before browser run 2.** The browser now closes after PB15. Program order only; no criterion changed.
- **Browser run 2 of 2026.12.3 (17 Nov 2026): 15 PASS** (PB1–PB15; `../results/browser_flow.2026.12.3-run2.json`).
  PB15: with "Classical, no slip" the explanation is the no-slip text, the legend lists "Classical no-slip model at D′",
  no text of the view, lead line, legend or comparison line names a convention's own or associated slip velocity, and
  both rows show "0 (no slip)" with Q = 0.00444 and 0.00112 pL/s, as the Node record; with "Slip-velocity form" again
  the explanation and the legend are those of release 2026.12.2; both radial ranges are named in both models.
- **Between browser runs 2 and 3** only the page's check records changed (`validation.json`, now with the PB1–PB15
  record and run 9). No criterion changed.
- **Browser run 3 of 2026.12.3 (17 Nov 2026): 15 PASS** (`../results/browser_flow.2026.12.3-run3.json`). Every detail
  text as in run 2 except PB13, whose evidence list now shows the browser tally of the new records ("15 of 15 pass"
  instead of "14 of 14 pass"); `validation.json` written from this record differs from the file the run used in that
  one text.
- **Between browser runs 3 and 4** only `validation.json` changed (the PB13 text above). No criterion changed.
- **Browser run 4 of 2026.12.3 (17 Nov 2026): 15 PASS** on the final files (`../results/browser_flow.json`). Every
  detail text as in run 3; `validation.json`, written again from this record, is byte-identical to the file the run
  used. The record for the released files.
## Release 2026.12.4 (23 November 2026; written before any run of this release)

A publication release decided by Ehsan: the home page features the PCCP inside-back-cover selection of the 2026 graphene-
slit article and gives that article as published. Release 2026.12.3 was never uploaded, so 2026.12.4 carries its wording
correction to the live site as well (base: live release 2026.12.2, commit 3c6b8bd). Nothing in the Continuum Lab changes
except the release label: no calculation, default, case value, uncertainty, text or criterion changes.

- **Criteria texts changed (thresholds unchanged):** PB1 names release 2026.12.4.
- **Release check, not a criterion:** every number in `t_flow.json` must equal the record of run 9, and PB1–PB15 must pass
  with the details of browser run 4 of 2026.12.3 apart from the release label.

### Runs of release 2026.12.4

- **Run 10 (23 Nov 2026): 17 PASS** (`../results/t_flow.json`). Every number of the record is identical to run 9; only
  the date and the environment line differ (Node v22.23.5, Python 3.13.18, case file of release 2026.12.4; the Python
  version also appears in the detail of P9). Run 9 is kept as `../results/t_flow.2026.12.3-run9.json`; browser run 4 of
  2026.12.3 as `../results/browser_flow.2026.12.3-run4.json`.
- **Browser run 1 of 2026.12.4 (23 Nov 2026): 15 PASS** (`../results/browser_flow.2026.12.4-run1.json`). Every detail
  text as in browser run 4 of 2026.12.3 apart from the release label in PB1; the browser is Chromium 157.0.8103.78
  (headless shell) instead of 141.0.7390.37.
- **Between browser runs 1 and 2** only `validation.json` changed (written from run 10 and browser run 1: release label,
  dates, environment lines and the PB1 text). No criterion changed.
- **Browser run 2 of 2026.12.4 (23 Nov 2026): 15 PASS** on the final files (`../results/browser_flow.json`). Every
  detail text as in run 1 (only the timing data of PB8 differ, 0.617 s and 0.600 s of clock advance); `validation.json`,
  written again from this record, is byte-identical to the file the run used. The record for the released files.

## Release 2026.12.6 (14 December 2026; amendments written after browser run 1 of this release, before run 2)

Website releases 2026.12.5 and 2026.12.6 were prepared by Ehsan as one update of the live release 2026.12.4 (commit
a98e46e). They change the Continuum Lab's texts and the home page's links to it: the evidence note and the status note
now follow the selected model; the sentence under the two error measures states, in the default state, that measured slip
brings the flow rate closer to the MD value than the no-slip baseline and that the profile mismatch is larger, and
otherwise explains what the two measures assess; the hero buttons now open the trajectory inspector and the featured
paper, and the hero links to the Continuum Lab from "At a glance" ("How does wall slip change water flow?"). The footer
shows the website version 2026.12.6, while `cases.json` and `data-version` keep the dataset version 2026.12.4 (Ehsan's
decision for this release). No calculation (`core.js`), case value, default, uncertainty or numerical criterion changes.

- **Browser run 1 of 2026.12.6 (14 Dec 2026), with the criteria of release 2026.12.4, on the files as prepared:** PB1
  FAIL (the footer names 2026.12.6; the criterion asked for the release of `cases.json`, 2026.12.4); PB2–PB9 PASS; PB10
  FAIL (the sentence below the two results no longer begins "Agreement in total flow does not establish agreement in the
  local velocity profile."; values, layout and text sizes as required); PB11 PASS; PB12 stopped the program: the hero
  link "Compare molecular and continuum flow" no longer exists, and the program waited for it until its 30 s limit. PB12
  to PB15 have no verdict, and no record file was written (`browser_flow.json` stayed browser run 2 of 2026.12.4). The
  log is kept with the review records. The run stays FAIL.
- **Diagnostic, not a check run:** a copy of the program with that one click made conditional (the copy is not kept)
  gave PB12 FAIL (no such hero link) and PB13–PB15 PASS. The details of PB2–PB11, PB13 and PB15 were those of browser run
  2 of 2026.12.4; PB14 placed the cutaway at 1955 px instead of 1852 px (longer texts above it). Its log is kept with the
  review records.
- **Amended after run 1, before run 2 (table above):** PB1, PB10 and PB12. Each failure follows from a change decided for
  this release (version scheme, wording, link), none from a calculation. PB10 now also checks that the two comparisons
  its sentence states hold in the Node record, and that the default-state sentence is not shown for the classical
  model. No threshold changes.
- **Release check, not a criterion:** every number in `t_flow.json` must equal run 10; PB1–PB15 must pass with the amended
  criteria, and PB2–PB9, PB11, PB13 and PB15 must give the details of browser run 2 of 2026.12.4.

### Runs of release 2026.12.6

- **Run 11 (14 Dec 2026): 17 PASS** (`../results/t_flow.json`). Every number of the record is identical to run 10; only
  the date differs (same environment: Node v22.23.5, Python 3.13.18, case file of release 2026.12.4). Run 10 is kept as
  `../results/t_flow.2026.12.4-run10.json`; browser run 2 of 2026.12.4 as `../results/browser_flow.2026.12.4-run2.json`.
- **Browser run 2 of 2026.12.6 (14 Dec 2026): 15 PASS** with the amended criteria
  (`../results/browser_flow.2026.12.6-run2.json`). PB1: footer "Website version 2026.12.6.", `data-version` 2026.12.4,
  the release of `cases.json`. PB10: at 1440 and 390 px the sentence below the two results opens with the default-state
  statement and defines both measures; in the Node record the absolute flow-rate difference is 16.0 % for the default
  combination and 80.9 % for the classical form at D, and the profile rms (32.5 %) exceeds 16.0 %; with "Classical, no
  slip" the sentence is the general one, without "Measured slip". PB12: one link from the hero to the Continuum Lab, "How
  does wall slip change water flow?" in "At a glance", which opens it. PB2–PB9, PB11, PB13 and PB15 give the details of
  browser run 2 of 2026.12.4; PB14 places the cutaway at 1955 px (1852 px before).
- **Between browser runs 2 and 3** only `validation.json` changed (written from run 11 and browser run 2: dates, the
  processor line of the environment and the texts of PB1, PB10, PB12 and PB14). No criterion changed.
- **Browser run 3 of 2026.12.6 (14 Dec 2026): 15 PASS** on the final files (`../results/browser_flow.json`). Every
  detail text as in run 2; `validation.json`, written again from this record, is byte-identical to the file the run
  used. The record for the released files.

## Records

- `tools/continuum/results/t_flow.json` (P, PR and the reported agreement with MD), `flow_python.json` (the Python
  side of P9) and `browser_flow.json` (PB). Superseded records are kept beside them with the release and run number.
- `lab/continuum/flow/data/validation.json` is written from those records by `make_flow_validation.js` after the runs;
  the page reads it. The page's code is not rebuilt after the runs.
