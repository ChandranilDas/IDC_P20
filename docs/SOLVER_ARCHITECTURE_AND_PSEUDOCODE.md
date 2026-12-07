# IDC_P20: Solver Architecture and Repository Pseudocode

**Project:** Simulating the 1D and 2D Time-Dependent Ginzburg–Landau Equation  
**Authors:** Chandranil Das (261340004), Devkinandan Sharma (261340005)  
**Programme:** M.Tech in AI for Sustainability, Kotak School of Sustainability, IIT Kanpur

This guide describes the existing repository, rather than a proposed replacement. Paths below are relative to the repository root. Pseudocode expresses the algorithms; it is not executable code. Generated outputs and historical copies are grouped by purpose rather than described file by file.

## 1. System overview

The project implements a real scalar, nonconserved **Model-A TDGL** equation in two environments:

- **Python/NumPy:** full scientific runs, validation, archived arrays, figures, animations and the notebook.
- **TypeScript/React:** interactive simulation in a browser Web Worker, live diagnostics, field inspection and replay.

Both use periodic finite differences and Forward Euler. They do not use an external dataset, a trained model, superconducting TDGL, electromagnetic fields or a conserved Model-B equation.

```text
Professor-provided papers
        ↓ model and numerical formulation
Python core ← same mathematical scheme → TypeScript core
    ↓                                       ↓
experiment runners                    browser Web Worker
    ↓                                       ↓
NPZ arrays + diagnostics              current field + diagnostics
    ↓                                       ↓
plots / animations / notebook         React plots + point inspector
    ↓
export scripts → browser Saved Results
    ↓
report / presentation / submission / downloadable documents
```

The current live integration runs on the user's device. Hosting supplies the website and archived files; the repository does not currently contain a cloud simulation API.

## 2. Repository map

| Location | Responsibility |
|---|---|
| `src/tdgl_core.py` | Python configuration classes, Laplacians, RHS, Euler steps and discrete free energy. |
| `src/tdgl_1d.py`, `src/tdgl_2d.py` | Integration loops, snapshot scheduling and diagnostic histories. |
| `src/initial_conditions.py` | Random fields, biased fields, analytical kink and paired walls. |
| `src/diagnostics.py` | Field moments, extrema and free energy. |
| `src/validation.py` | Fixed points, kink residual convergence, sampled energy monotonicity and stability demonstrations. |
| `src/plotting.py`, `src/plot_style.py` | Scientific figures and shared colour conventions. |
| `src/spectra.py` | Optional FFT spectra and finite-window power-law fits. |
| `experiments/` | Reproducible experiment entry points and output generation. |
| `notebooks/P20_Simulations.ipynb` | Executable tutorial, short demonstrations, archived-run analysis and figures. |
| `results/raw/` | Generated NPZ fields, diagnostic CSVs and optional spectral arrays. |
| `results/figures/`, `results/animations/` | Rendered scientific outputs. |
| `results/validation/` | Convergence tables, validation summaries and spectral-fit summaries. |
| `web/src/core/` | Browser numerical implementation, configuration checks and reference initial fields. |
| `web/src/workers/simulation.worker.ts` | Background integration, pacing and worker message protocol. |
| `web/src/views/` | Simulation Lab, Saved Results, Validation and About pages. |
| `web/src/components/` | Field canvas, graphs, inspector, timeline and error boundary. |
| `web/public/generated/` | Exported reference trajectories and metadata for the app. |
| `web/public/downloads/` | Downloadable report, presentation and notebook. |
| `tests/`, `web/tests/` | Python and browser numerical/interface tests. |
| `audit/` | Independent replay, numerical checks and execution/release evidence. |
| `scripts/` | Reference exports, fixture generation, report helpers and release synchronization. |
| `docs/`, `presentation/` | Documentation, report resources, slides and their build resources. |
| `Project20/` | Submission copies: `codes/`, `report/`, `ppt/`. |
| `submission_history/`, `work/` | Historical submissions and intermediate working material. |

`web/dist/` is generated hosting output; `web/node_modules/` contains installed dependencies. Neither is the main editable source. The root PDFs `2023_Verma_PRE_coarsen.pdf` and `2024_yadav_PRE.pdf` are the supplied references. The root allocation screenshot records the assigned topic.

## 3. Governing physics

### 3.1 Free energy and PDE

For a scalar order parameter $\phi(\mathbf{x},t)$, the dimensionless functional is

$$
F[\phi]=\int_\Omega\left[-\frac{\phi^2}{2}+\frac{\phi^4}{4}
+\frac12|\nabla\phi|^2\right]dV.
$$

Taking its variational derivative gives

$$
\frac{\delta F}{\delta\phi}=-\phi+\phi^3-\nabla^2\phi,
\qquad
\boxed{\partial_t\phi=-\frac{\delta F}{\delta\phi}
=\phi-\phi^3+\nabla^2\phi.}
$$

The 1D Laplacian is $\partial_{xx}$; the 2D Laplacian is $\partial_{xx}+\partial_{yy}$. Mobility and model coefficients are absorbed into the nondimensionalization. Simulation time is consequently not calibrated to physical seconds.

The local potential has stable minima at $\phi=\pm1$. The homogeneous state $\phi=0$ is an exact but unstable equilibrium: perturbations can grow, whereas an exactly zero field remains zero in exact arithmetic. The spatial mean is **not conserved**. Randomness enters the initial field; there is no time-dependent stochastic forcing in the evolution equation.

With periodic boundaries,

$$
\frac{dF}{dt}=-\int_\Omega(\partial_t\phi)^2dV\le0.
$$

This continuous identity does not make arbitrary explicit numerical timesteps energy stable.

### 3.2 Source correspondence

The implementation's source map is in `docs/source_notes.md`:

1. Verma et al., *Nonlinear energy dissipation and transfers in coarsening systems*, PRE **107**, 034207 (2023): Model-A physics and domain-wall discussion.
2. Yadav, Verma and Puri, *Spectral energy transfers in domain growth problems*, PRE **110**, 044130 (2024): model/free energy, central differences, Forward Euler and ordered-state stability bound.

Only the relevant Model-A subset is implemented; optional spectra do not constitute an implementation of every spectral-transfer calculation in the papers.

## 4. Grid, ODE system and numerical update

A periodic grid contains $N$ distinct points over $[0,L)$:

$$h=L/N,\qquad x_i=ih,\qquad i=0,\ldots,N-1.$$

Do not include a duplicated endpoint at $L$. In 2D, Python stores an array of shape `(Nx, Ny)`; the browser flattens it using `index = i * Ny + j`. Axis 0/index `i` represents $x$, and axis 1/index `j` represents $y$.

### 4.1 Central finite differences

$$
(D_{xx}\phi)_i=\frac{\phi_{i+1}-2\phi_i+\phi_{i-1}}{h_x^2},
$$

$$
(\nabla_h^2\phi)_{ij}=
\frac{\phi_{i+1,j}-2\phi_{ij}+\phi_{i-1,j}}{h_x^2}
+\frac{\phi_{i,j+1}-2\phi_{ij}+\phi_{i,j-1}}{h_y^2}.
$$

Indices wrap modulo the corresponding grid size. These are second-order spatial approximations for smooth fields. Python uses `np.roll`; TypeScript uses explicit neighbour-index loops.

Spatial discretization yields one coupled ODE per grid point:

$$\dot\phi_a=R_a(\phi)=\phi_a-\phi_a^3+(\nabla_h^2\phi)_a.$$

Forward Euler integrates this system:

$$\boxed{\phi_a^{n+1}=\phi_a^n+\Delta t\,R_a(\phi^n).}$$

Time accuracy is first order. This is neither an implicit scheme nor a spectral time integrator.

```text
FUNCTION RHS(field, grid):
    FOR every grid point:
        obtain periodic neighbours from the OLD field
        laplacian = sum of directional central second differences
        rhs[point] = field[point] - field[point]^3 + laplacian
    RETURN rhs

FUNCTION EULER_STEP(field, grid, dt):
    rhs = RHS(field, grid)       # complete before overwriting field
    FOR every grid point:
        next[point] = field[point] + dt * rhs[point]
    RETURN next
```

The browser can safely reuse `field` as `next` because the entire RHS is first computed in a separate scratch array. Updating neighbours directly while traversing the stencil would implement a different algorithm.

### 4.2 Discrete free energy

The code uses **forward-edge gradients counted once**, not centred-gradient squares:

$$
F_h=\Delta V\sum_a\left[-\frac{\phi_a^2}{2}+\frac{\phi_a^4}{4}
+\frac12\sum_\alpha
\left(\frac{\phi_{a+e_\alpha}-\phi_a}{h_\alpha}\right)^2\right].
$$

This choice matches the nearest-neighbour Laplacian:

$$\frac{\partial F_h}{\partial\phi_a}=-\Delta V\,R_a.$$

Thus the spatially discrete, continuous-time ODE is a gradient flow. Euler still introduces timestep error. The unshifted energy of a uniform $\pm1$ field is $-V/4$, not zero.

### 4.3 Stability and input checks

For equal spacing $h$ in $d$ dimensions, the ordered-state linear bound is

$$\Delta t_{\rm lin}=\frac{h^2}{h^2+2d}.$$

The browser additionally applies the implemented conservative bound

$$\Delta t_{\rm mono}=\frac{1}{3M^2-1+2d/h^2},$$

where $M\ge1$ estimates the initial peak amplitude from the bias and noise. Its interpretation depends on maintaining the assumed amplitude bound; it is not an unconditional guarantee for arbitrary data.

`validateSimulationConfig()` strictly parses inputs, checks finite values, positive lengths/timesteps/duration, integer grid sizes, seed range, nonnegative noise, pair geometry, representable array sizes and timestep bounds. Large cell-step estimates produce warnings, not a fixed total-work rejection. The UI currently constructs equal-sided, equal-resolution grids, although the low-level Laplacians support unequal spacings.

Python config classes expose the linear bound and safety ratio; they are not equivalent to the browser's full input-validation layer. Callers of the Python runners must select appropriate parameters.

## 5. Function correspondence

| Operation | Python | TypeScript |
|---|---|---|
| Configuration | `TDGL1DConfig`, `TDGL2DConfig` | `SimulationConfig`; `validateSimulationConfig()` |
| Linear timestep bound | `stability_limit_dt()` | `getStabilityBound()` |
| Laplacian | `laplacian_1d()`, `laplacian_2d()` | `laplacian1D()`, `laplacian2D()` |
| TDGL RHS | `tdgl_rhs_1d()`, `tdgl_rhs_2d()` | `rhs1D()`, `rhs2D()` |
| Euler update | `euler_step_1d()`, `euler_step_2d()` | `eulerStep1D()`, `eulerStep2D()` |
| Free energy | `free_energy_1d()`, `free_energy_2d()` | `freeEnergy1D()`, `freeEnergy2D()` |
| Diagnostics | `compute_diagnostics_1d()`, `compute_diagnostics_2d()` | `computeDiagnostics()` |
| Initial fields | `make_random_ic_*()`, `make_biased_ic_1d()`, `make_kink_1d()`, `make_kink_antikink_1d()` | `generateInitialCondition()` |
| Time integration | `simulate_1d()`, `simulate_2d()` | worker `runBatch()` and message handlers |
| Selected-point calculation | direct array/core calculations | `inspectPoint()` |

`Diagnostics` contains time, integer step, total free energy, mean, mean square and extrema. Python runners return the corresponding histories plus coordinates, snapshot arrays and configuration metadata.

## 6. Initial conditions and reproducibility

```text
FUNCTION INITIAL_FIELD(config):
    IF exact supported canonical random configuration:
        decode and copy archived Python initial field
    ELSE IF random or biased:
        seed deterministic generator
        phi = bias + Uniform(-noiseAmplitude, +noiseAmplitude)
    ELSE IF plus1 or minus1:
        fill entire field with +1 or -1
    ELSE IF kink pair:
        x1 = L/2 - R0/2; x2 = L/2 + R0/2
        phi(x) = tanh((x-x1)/sqrt(2)) - tanh((x-x2)/sqrt(2)) - 1
        for the supported 2D core case, repeat this profile along y
    RETURN float64 field
```

Python random fields use NumPy `default_rng` (PCG64). Custom browser fields use `createPRNG()` (Mulberry32). The same numeric seed alone therefore does **not** guarantee the same field across these two generators. `canonicalFixtures.ts` supplies matching initial arrays for specifically recognized reference configurations; it does not replace live integration with prerecorded trajectories.

The analytical isolated kink is $\tanh((x-x_0)/\sqrt2)$. It is not a periodic single-wall solution. The pair is an approximate superposition suitable for a sufficiently separated interior pair; it is not an exact stationary solution for arbitrary domain sizes and separations.

## 7. Python experiment pipeline

```text
FUNCTION SIMULATE(config, initialField, saveSchedule, diagnosticInterval):
    field = float64 copy(initialField)
    record initial diagnostics
    save initial field if requested by schedule
    numberOfSteps = round(finalTime / dt)

    FOR step = 1 TO numberOfSteps:
        field = EULER_STEP(field, grid, dt)
        time = step * dt
        IF next requested snapshot time is reached (half-dt tolerance):
            append COPY(field) and its actual time
            advance snapshot schedule
        IF diagnostic time is reached:
            append moments, extrema and discrete free energy
        IF callback supplied:
            callback(time, field)

    RETURN coordinates, snapshots, actual timestamps,
           diagnostic histories and configuration
```

Snapshot saving and diagnostics have independent schedules. The Python loop rounds the requested number of steps; use durations and output schedules aligned with `dt` when exact endpoints are required. It records numerical states at actual step times, not interpolated fields.

`experiments/run_all.py` calls the random 1D, isolated-kink, kink–antikink, random 2D and validation drivers. Drivers choose configurations, create initial fields, invoke runners, save arrays and generate applicable figures/animations.

The archived observation windows include 1D random evolution to $t=1000$, 2D evolution to $t=100$, and the paired-wall run to $t=800$. Browser presets and notebook demonstrations use different, shorter windows. Their outputs should only be compared directly when configuration, initial field and timestamp agree.

## 8. Live browser pipeline and worker protocol

`SimulationLab.tsx` owns editable parameters, the validated active configuration, worker lifecycle, selected coordinates, current display bundle and retained snapshots. Each run has a `runId`; stale messages are ignored so a previous run cannot replace the current field.

```text
ON valid editable parameters changing while idle:
    validate and derive config
    clear previous field and history
    generate new runId
    send INIT(runId, config)

WORKER ON INIT:
    stop prior timer
    store config and runId
    totalSteps = max(1, ceil(duration / dt))
    field = INITIAL_FIELD(config)
    allocate RHS scratch buffer
    choose snapshot interval targeting approximately 200 snapshots
    send INITIALIZED(field copy, initial diagnostics)

WORKER ON START or RESUME:
    verify runId
    anchorWall = current wall clock
    anchorSim = currentStep * dt
    schedule batch

FUNCTION RUN_BATCH:
    targetStep = min(totalSteps,
        floor((anchorSim + elapsedWallSeconds * speed) / dt))
    WHILE currentStep < targetStep:
        perform one complete Euler step
        increment integer step
        periodically stop this batch after approximately 8 ms of computation
    IF endpoint reached:
        stop timer; publish COMPLETED
    ELSE:
        publish TICK if snapshot due or UI refresh due (~33 ms)
        otherwise check field remains finite
        schedule next batch after approximately 16 ms
```

All required numerical steps are computed; display throttling does not skip integration steps. Time is `step * dt`, avoiding cumulative floating-point clock drift. The UI normalizes the duration to a discrete step endpoint; worker allocation uses a ceiling.

| Incoming message | Behaviour |
|---|---|
| `INIT` | Replace run state and publish initial field. |
| `START`, `RESUME` | Begin paced integration from a rebased clock. |
| `PAUSE` | Stop timer and acknowledge with current field/diagnostics. |
| `SET_SPEED` | Change pacing factor and rebase clock; retain numerical `dt`. |
| `STEP_ONCE` | Execute one Euler step, provided duration is not exhausted. |
| `RESET` | Release active arrays and acknowledge reset. |

Outgoing messages are `INITIALIZED`, `TICK`, `PAUSED`, `COMPLETED`, `RESET_ACK` and `ERROR`. Nonfinite fields or diagnostics cause an explicit error rather than being shown as a successful result. Publishing copies the field; transferring that copy does not detach the integrator's working array.

At **1×**, the target is one dimensionless simulation-time unit per wall second. Factors 0.5, 2 and 5 change pacing, not the equation or timestep. A slow device can lag behind the target. Numerical parameters are locked during an active/paused run; reset and initialize a new run to change them.

## 9. Diagnostics, live plots and replay

For $P$ grid points, the displayed quantities include

$$\langle\phi\rangle=P^{-1}\sum_a\phi_a,\qquad
Q=\tfrac12\langle\phi^2\rangle,\qquad f=F_h/V.$$

$Q$ is a quadratic ordering measure, **not variance** and not the Ginzburg–Landau free energy. Variance would subtract $\langle\phi\rangle^2$ from $\langle\phi^2\rangle$.

- `FieldCanvas.tsx`: current 1D curve or 2D field, coordinates, selected-point marker and readable value badge.
- `InspectorCard.tsx` / `inspectPoint()`: local field value, neighbour-based Laplacian, RHS and predicted Euler increment. This is a calculation from the selected field, not an extra integration step.
- `DiagnosticsPlot.tsx`: scalar histories.
- `ResearchPlots.tsx`: energy density, $Q$, real profile overlays, 1D space–time map or 2D morphology thumbnails. Display/raster subsampling does not change the solver grid.
- `TimelineScrubber.tsx`: selects stored states using actual snapshot timestamps and wall-clock playback pacing; fields are not numerically interpolated.
- `SavedResearchPlots.tsx`: computes diagnostics from archived fields and displays their full recorded trajectory.
- `ValidationFigures.tsx`: separate analytical-kink profile, interior residual and spatial-convergence plots.
- `ErrorBoundary.tsx`: contains interface rendering failures; it is not a numerical correction mechanism.

```text
ON current-run worker field:
    update displayed field and diagnostics together
    IF designated retained snapshot:
        append to bounded history, preserving initial state

TO BUILD live research figures:
    include stored snapshots no later than displayed step
    append latest displayed field if it is not already stored
    compute curves/overlays from these actual states

ON timeline seek:
    display selected stored field and matching diagnostics
    exclude future states from live evolution figures
```

History aims at 64 MiB, with retention clamped between 2 and 300 snapshots. This is a history-management target, not a hard cap on all browser memory. At very large resolutions, even two fields can exceed that target. Archived Saved Results remain fixed recorded trajectories and do not change with the live form.

## 10. Scientific validation

| Check | Algorithm and interpretation |
|---|---|
| Uniform fixed points | Evaluate RHS/update at $\pm1$; perturb near zero and verify growth. Static ground states are expected. |
| Spatial convergence | Sample the analytic kink, compute discrete RHS, measure interior RMS/max residual over $[0.2L,0.8L]$, regress $\log(error)$ against $\log(h)$. Expected spatial order is approximately 2. |
| Energy/operator consistency | Compare a directional finite difference of $F_h$ with $-\Delta V\sum_a R_a v_a$. |
| Energy dissipation | Inspect sampled energy; independent replay checks every step with numerical tolerance. |
| Temporal convergence | Compare homogeneous evolution against its analytical ODE solution while refining `dt`; expected Euler order is approximately 1. |
| Stability | Compare `dt` with the relevant bound; separate deliberately unstable demonstrations from ordinary runs. |
| Python/browser parity | Start from matching arrays, evolve the same scheme and compare fields/diagnostics within floating-point tolerance. |
| Interface behaviour | Test initialization, reset, stale-run isolation, pacing, replay, plot updates and presets. |

A single-kink interior residual is a **stencil benchmark**, not proof that a single kink is periodic. Spatial residual convergence, temporal convergence and qualitative morphology answer different questions; none alone proves accuracy for every possible configuration.

## 11. Optional Fourier analysis

`src/spectra.py` operates on computed fields after integration; FFTs are not used to advance the PDE.

```text
SPECTRUM_1D:
    transform = rfft(field) / N
    modalEnergy = 0.5 * abs(transform)^2
    fold paired positive/negative modes; handle zero/Nyquist separately

SPECTRUM_2D:
    transform = fft2(field) / (Nx * Ny)
    energyPerMode = 0.5 * abs(transform)^2
    bin ALL wavevectors by radial magnitude, including diagonal corners
    shellEnergy = sum of mode energies in each bin
    modalMean = shellEnergy / numberOfModesInBin

FIT_POROD:
    select finite positive spectrum values inside requested k window
    regress log10(E) against log10(k)
    return exponent, amplitude, regression uncertainty, R² and point count
```

Parseval normalization gives $\sum E=\langle\phi^2\rangle/2$. In 2D the shell sum and modal mean have different geometry and scaling; they must not be interchanged. Fits are finite-window diagnostics, not a measured universal growth law or a nonlinear spectral-transfer calculation.

## 12. Notebook, exports and deliverables

The notebook imports the Python library, checks fixed points, runs smaller 1D/2D demonstrations, evaluates kink convergence and sampled dissipation, then loads full archived project runs. It also builds evolution figures and reads optional spectral results. It must be rerun after editing its parameters; it is not connected live to the website.

```text
BUILD SCIENTIFIC OUTPUTS:
    run experiment drivers → results/raw + diagnostics
    generate scientific plots / animations
    execute notebook demonstrations and archived analysis
    build report and presentation from selected results

BUILD BROWSER REFERENCE DATA:
    export_saved_results.py → browser trajectory buffers and metadata
    generate_canonical_fixtures.py → reference initial/short-step fixtures
    generate_fixtures.py → numerical test/reference fixtures

SYNCHRONIZE RELEASE:
    copy canonical code/results into Project20/codes
    copy final report, PPT and notebook to submission/download destinations
    recompute reference metrics and file hashes
    verify copies and selected report/PPT values against source arrays
```

`sync_release.py --check` verifies existing artifacts without regenerating simulations. Its ordinary synchronization mode copies files and updates manifests/checksums. Neither operation replaces actually running the experiments. Report generation is supported by `docs/build_audited_report.py` and report helper scripts; presentation build scripts live under `presentation/`.

## 13. Running and modifying the repository

Run scientific commands from the repository root, or from `Project20/codes/` when using the packaged copy:

```bash
python -m pip install -r requirements-notebook.txt
python -m pytest -q
python experiments/run_all.py
jupyter lab notebooks/P20_Simulations.ipynb
```

In the submission copy, the notebook is directly in `codes/`, so open `P20_Simulations.ipynb` there. Full experiment reruns overwrite their generated output files.

For the web application:

```bash
cd web
npm ci
npm test
npm run dev
npm run build
```

Use the declared Node version in `web/package.json`. The production build goes to `web/dist/`; `web/vercel.json` supplies the existing hosting configuration. Moving local folders does not modify an already deployed website.

When changing the PDE or stencil, update both cores, their energy diagnostic and validation together. Changing only plots does not change physics. When changing initial generators, document whether cross-language seeds still correspond. Re-run only the relevant numerical/interface checks, then regenerate affected outputs deliberately.

## 14. Porting boundary and computational cost

The reusable numerical unit is **configuration + initial-condition generation + RHS/Euler step + diagnostics**. A cloud implementation should wrap these routines in a job/request interface; it should not attempt to run React or the notebook as part of each numerical job.

```text
PROPOSED CLOUD ADAPTER (not currently implemented):
    receive and validate config
    generate initial field; allocate working buffers
    integrate complete timesteps in bounded chunks
    emit selected snapshots + diagnostics with actual step/time
    support cancellation/checkpointing as required
    let browser render and pace playback independently
```

Cost per step is $O(P)$ and working-field memory is $O(P)$; keeping $S$ full snapshots costs $O(SP)$. For a square $512^2$ grid, $P=262144$ and one Float64 field occupies 2 MiB. A run to $t=25$ at `dt=0.01` requires 2500 steps, approximately 655 million cell updates. A cloud runtime needs its own benchmark; local measurements do not establish remote CPU speed.

For fixed physical domain and comparable explicit stability margin, doubling resolution in every direction increases both point count and required step count: approximate total-work scaling is $N^{d+2}$. Practical performance also includes diagnostics, copies, rendering and output volume. No GPU, adaptive timestep, implicit integrator, distributed decomposition or cloud execution service is implemented in the current solver.
