# Carbon-Reactor

A Swing tool that simulates methane and propyne (C₃H₄) burning in a stirred reactor, plots concentrations and temperature over time, and searches inlet volume and temperature for the setting that leaves the most solid carbon.

## What it does

Inputs are inlet mole fractions of CH₄ and C₃H₄ (O₂ is the remainder), reactor volume, inlet temperature, time span and step. `Calculate` fills five graphs: solid carbon, temperature, CH₄, C₃H₄, O₂; each step's carbon concentration also goes to the log at six decimals.

`Optimize` maximizes carbon over the box given by `V min`, `V max`, `T min`, `T max`, reports the best (V, T_in), and draws the search path on a 30×30 contour plot. `Randomize` replaces the constant CH₄ feed with a correlated random process from a linear congruential generator (seed, multiplier and modulus in fields).

## How it works

**Reactor** (`core/CarbonReactor.java`). State is eight concentrations plus `q`, total heat in joules: `init` sets `q = T·V·ρ·c_t`, `tick` takes one explicit Euler step.

- Three Arrhenius rates, k = A·exp(−E/RT) with A = 1600/600/10 and E = 160/127/98 kJ/mol, give r₁ = k₁[CH₄][O₂], r₂ = k₂[C₃H₄][O₂], r₃ = k₃[C₃H₄].
- Stoichiometry from the update lines: CH₄ + 2O₂ → CO₂ + 2H₂O, 2C₃H₄ + 5O₂ → 6CO + 4H₂O, C₃H₄ → 3C + 2H₂.
- Perfect mixing: each species carries a feed term (1/ts)(c_in − c) with ts = V / volumeRate, flow fixed at 0.7 m³/s.
- Energy: dq = c_t·ṁ·T_in − c_t·ṁ·T + q₁·r₁·V + q₂·r₂·V, q₁ = 22.5 and q₂ = 12.15 kJ/mol. Temperature is recovered as q/(c_t·m) instead of stored.

R = 8.31, ρ = 1.5 kg/m³ and c_t = 1190 J/(kg·K) are field initializers; steps are capped at 10⁷.

**Optimizer.** `math/HookeJeevesSolver` is a pattern search: `coordinateStep` probes ±axis per coordinate, returns on the first improvement, and halves both axes (alpha = 0.5) until they fall under 0.001; the outer loop then extrapolates along the last good direction while the objective keeps falling. `math/PenaltyAdjuster` wraps it with a quadratic penalty on four box constraints, raising k tenfold for up to 16 rounds and projecting results back into the box.

**Drawing.** `graphics/GraphDisplay` paints any `Interpolator`; the series are `LinearInterpolator`s over the collected points. `graphics/ContourGraphDisplay` colours a value grid, traces iso-lines per cell, and draws the solver's points. The random feed is `CongruentialRNG`, a multiplicative LCG over `BigInteger`, smoothed by `RandomProcessGenerator`.

## Build and run

```bash
mvn package
```

Then run `ionshield.carbonreactor.core.MainWindow` with `target/classes` and the Darcula jar on the classpath. There is no shade or exec plugin, so no runnable jar. The theme, `com.bulenkov:darcula:2018.2`, is not on Maven Central; the pom adds `repo.spring.io/plugins-release` for it.

## Limits

No tests, and the integration is not checked against measured data. Form fields `p1Field`, `deltaField`, `deltaCField`, `deltaMField`, `deltaTfield` are never read; `Solver.findMinOnAxis` duplicates `SolverUtils.findMinOnAxis` uncalled; in randomize mode `MainWindow` passes `m0` into `reactor.init` where the initial CH₄ concentration goes.

Course project, 2020.
