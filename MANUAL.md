#
# CurveExpert Professional 1000-Model Statistical Regression Library

## Production documentation

This repository provides **1,000 one-dimensional custom regression models** for **CurveExpert Professional**, organised into **71 mathematical, scientific, engineering, and statistical families**. The package contains 500 general scientific and engineering models and 500 models dedicated to probability, survival analysis, hazard models, quantiles, generalized response models, robust statistics, time-series dependence, covariance, spectral density, geostatistics, smoothing, diagnostic operating curves, and reliability growth.

Every operational model is supplied as an individual Python file compatible with CurveExpert's advanced custom-model interface. Every model has no more than five fitted parameters, allowing the full library to remain available for datasets containing five or more valid observations. More observations than parameters are strongly recommended for meaningful uncertainty estimates, residual degrees of freedom, and stable model discrimination.

CurveExpert Professional is separate software. This repository supplies custom user models and does not redistribute the CurveExpert application.


## Why these are models

This repository provides **custom regression models** for CurveExpert Professional. Each model contains one or more free parameters that CurveExpert estimates from the supplied dataset. The fitting engine adjusts those parameters to minimise the difference between the model prediction and the observed response.

This differs from a fixed mathematical expression whose numerical coefficients are already known and which is only evaluated or plotted. Such an expression performs no parameter estimation and no regression against the dataset.

| Characteristic | Regression models in this repository | Fixed mathematical expressions |
|---|---|---|
| Main purpose | Fit experimental or observed data | Evaluate a predefined expression |
| Free parameters | Present and estimated by CurveExpert | Absent |
| Dependence on data | Parameters are optimised from the dataset | No parameter fitting is performed |
| Typical result | Best-fit parameters, residuals, uncertainty, and fit statistics | Direct numerical values and plots |
| Included here | All 1,000 supplied files | None |

Throughout this manual, every installable CurveExpert item supplied by the library is referred to as a **model**.

## CurveExpert Professional

CurveExpert Professional is a curve-fitting, regression, interpolation, smoothing, data-analysis, and scientific-graphing application. It supports linear and polynomial regression, nonlinear least-squares regression, splines, smoothing methods, weighting, model comparison, residual analysis, parameter uncertainty, confidence and prediction bands where applicable, numerical evaluation, differentiation, integration, tabulation, and publication-quality graphing.

For a model with one independent variable, CurveExpert estimates a relation of the form:

$y=f(x;\theta_1,\theta_2,\ldots,\theta_p)$

where $x$ is the independent variable, $y$ is the fitted response, and the quantities $\theta_1$ through $\theta_p$ are fitted parameters.

CurveExpert's advanced custom-model interface uses Python. An operational model defines an `evaluate` routine whose first argument is the independent-variable vector and whose remaining arguments are the fitted parameters. The `initialize` routine uses the current dataset to return starting values for nonlinear regression.

## Library design

Each operational model defines:

| Element | Purpose |
|---|---|
| `name` | Model name displayed by CurveExpert. |
| `nindvar` | Number of independent variables. All models use one. |
| `equation` | Parameter-exact expression shown in result presentation. |
| `display equation` | Typeset equation shown in CurveExpert. |
| `evaluate` | Vectorised model evaluation with finite numerical protection. |
| `initialize` | Data-dependent initial values with multi-start screening and local numerical refinement. |

The fitted parameter names in `evaluate`, `equation`, `display equation`, the CurveExpert result report, and the README catalogue are identical. Repeated products are written as powers, so expressions such as three repeated factors of $x$ are displayed as $x^3$.

## Package structure

```text
curveexpert_1000_models/
|-- INSTALL.bat
|-- README.md
|-- build_library.py
`-- models/
    `-- 1000 CurveExpert model files
```

## System requirements

CurveExpert Professional is normally installed in:

```text
C:\Program Files\CurveExpert Professional
```

The custom models are installed in:

```text
%USERPROFILE%\.curveexpert\lib\2D\Custom
```

Python is not required for one-click or manual installation because all 1,000 operational files are included. Python 3 is required only for rebuilding, validating, installing from source, uninstalling from source, listing families, or regenerating the README.

## One-click Windows installation

1. Close CurveExpert Professional.
2. Extract the ZIP archive to a writable folder.
3. Open the extracted `curveexpert_1000_models` folder.
4. Double-click `INSTALL.bat`.
5. Confirm that the installer reports 1,000 copied models.
6. Restart CurveExpert Professional.
7. Open a dataset.
8. Choose `Calculate -> Nonlinear Model Fit -> Custom`.
9. Locate models whose names begin with `EXT`.

The installer removes files matching `ext_*.py`, `ext_*.pyc`, and `ext_*.pyo` before copying the production library. Preserve separately any unrelated personal model whose filename also begins with `ext_`.

## Manual installation

1. Close CurveExpert Professional.
2. Open the package's `models` directory.
3. Copy all `ext_*.py` files to `%USERPROFILE%\.curveexpert\lib\2D\Custom`.
4. Remove stale `ext_*.pyc` and `ext_*.pyo` files from the destination.
5. Restart CurveExpert Professional.

## Source commands

```bat
py -3 build_library.py all
py -3 build_library.py build
py -3 build_library.py validate
py -3 build_library.py readme
py -3 build_library.py install
py -3 build_library.py list
py -3 build_library.py uninstall
```

## Using the models

For these one-dimensional models, $x$ is the independent variable and $y$ is the measured response. Verify column order, units, decimal separators, missing values, duplicated observations, standard-deviation columns, and the valid domain of the selected model.

Choose `Calculate -> Nonlinear Model Fit`, expand `Custom`, and select a coherent set of `EXT` models. Do not select all 1,000 models for routine datasets. Restrict the candidate set according to curve shape, domain, asymptotic behaviour, process knowledge, statistical meaning, observation count, and intended extrapolation range.

CurveExpert uses nonlinear least squares. A numerical convergence is not proof of uniqueness, scientific validity, parameter identifiability, or reliable extrapolation. Inspect the fitted curve, residuals, standard error, parameter values, uncertainties, covariance, parameter correlations, and limiting behaviour.

## Selecting candidate families

| Observed quantity or behaviour | Suitable family groups |
|---|---|
| Power scaling or elasticity | Power and Scaling; Transformed Response and Elasticity |
| Exponential rise or decay | Exponential and Decay; Kinetic and Transient |
| Sigmoid or adoption transition | Sigmoidal and Growth; Asymmetric Sigmoids; Epidemic and Adoption Curves |
| Saturation or finite capacity | Saturation and Hyperbolic; Adsorption and Saturation; Hill and Dose Response |
| Single peak | Peak and Distribution; Chromatography and Separation; Optical Spectroscopy and Line Shapes |
| Multiple peaks | Multi-Peak Mixtures; Statistical Mixture Density Curves |
| Oscillation or resonance | Periodic and Oscillatory; Spectral and Wave Packets; Frequency Response and Resonance |
| Threshold or activation | Threshold and Activation; Smooth Transition and Piecewise |
| Probability density | Statistical Density Kernels; Statistical Skew and Heavy-Tail Curves |
| Cumulative probability or survival | Probability CDF and Survival; Statistical CDF and Survival Extensions |
| Hazard or cumulative hazard | Statistical Hazard and Cumulative Hazard |
| Quantile or rank | Statistical Quantile and Rank Curves |
| Extreme-value tail | Extreme Value and Heavy Tail; Statistical Extreme-Value Extensions |
| Count mean or dispersion | Statistical Count Mean and Dispersion |
| Generalized response link | Statistical GLM Inverse Links; Statistical Bounded-Response Models |
| Robust influence or weight | Statistical Robust Influence and Weight Curves |
| Autocorrelation or covariance | Statistical Time-Series Correlation; Statistical Covariance Models |
| Spectral density | Statistical Spectral-Density Models |
| Variogram | Statistical Variogram Models |
| Statistical kernel or smoother | Statistical Kernel Models; Statistical Smoothing and Basis Curves |
| Reliability growth or renewal | Statistical Reliability Growth and Renewal |

## Data preparation

Nonlinear regression is more stable when $x$, $y$, and the principal parameters have comparable numerical scales. Transform or scale variables that span many orders of magnitude. Retain the scale factors required to interpret fitted parameters in physical units.

The number of observations must be at least the number of fitted parameters. A larger observation count is required for useful residual statistics and parameter uncertainty. A sigmoid needs observations near both asymptotes and through the transition. A peak needs data on both sides. A periodic model needs enough cycles. A threshold model needs data below and above the threshold. Tail and dependence models need informative observations in the corresponding regions.

## Numerical robustness and convergence

The operational files use:

- finite-array conversion for inputs and responses;
- positive, non-negative, unit-interval, and greater-than-one domain preparation;
- bounded exponential and hyperbolic arguments;
- protected logarithms, square roots, divisions, powers, and inverse trigonometric inputs;
- finite checks without dataset-specific parameter bounds;
- protected numerical evaluation outside regular mathematical regions;
- robust response-range statistics for starting values;
- data-dependent location, scale, baseline, amplitude, and rate candidates;
- deterministic screening of multiple data-scaled starting candidates;
- local finite-difference refinement of the selected starting vector;
- a maximum of five fitted parameters per model;
- exact formula, model-call signature, README, and result parameter agreement.

No dataset-specific parameter limits are imposed. Machine-safety clipping is confined to elementary numerical operations and initial-candidate sanitation. These safeguards prevent numerical exceptions and reduce flat or singular trial regions. They do not make an unsuitable model scientifically valid.

## Statistical-model interpretation

CurveExpert performs curve fitting. A probability-shaped equation fitted by least squares is not automatically a full likelihood-based analysis.

| Statistical model type | Appropriate input | Interpretation |
|---|---|---|
| Density | Density estimates or normalised histogram ordinates versus $x$. | Least-squares fit of a density-shaped curve. |
| CDF | Empirical cumulative probability versus ordered value. | Parametric approximation to an empirical CDF. |
| Survival | Estimated survival probability versus time or exposure. | Parametric fit to a survival curve. Raw censored records require appropriate survival estimation. |
| Hazard | Estimated hazard versus time. | Curve fit to an estimated hazard, not direct censored-data likelihood estimation. |
| Quantile | Probability or plotting position versus observed quantile. | Fitted inverse-distribution relation. |
| Count mean or dispersion | Predictor or mean versus an observed count statistic. | Response-shape model rather than a complete discrete likelihood. |
| Covariance or autocorrelation | Lag versus an empirical dependence estimate. | Parametric dependence model. |
| Spectral density | Frequency versus an estimated spectrum. | Parametric approximation to a PSD estimate. |
| Variogram | Separation distance versus empirical semivariance. | Parametric geostatistical variogram fit. |

## Interpreting results

Review residual structure before accepting a model. Systematic curvature, drift, seasonality, long sign runs, clusters, or changing variance indicate missing structure or unsuitable error assumptions.

Compare models fitted to the same observations and weighting basis. Consider standard error, information criteria, residual behaviour, parameter uncertainty, parsimony, scientific meaning, and predictive performance together. A high coefficient of determination does not establish causality, identifiability, correct uncertainty assumptions, or reliable extrapolation.

## Troubleshooting

### Models are not visible

- Confirm that the files exist in `%USERPROFILE%\.curveexpert\lib\2D\Custom`.
- Restart CurveExpert after installation.
- Confirm that the dataset has one independent variable.
- Inspect the Messages pane for import errors.

### A fit does not converge

- verify the model domain;
- scale $x$ and $y$;
- choose a simpler related model;
- reduce the candidate set;
- check whether all parameters are identifiable from the available data;
- inspect duplicated points, outliers, censoring, and instrument limits.

### A fitted result is implausible

- check parameter signs, units, and uncertainty;
- inspect residuals and extrapolation;
- compare against known limits and asymptotes;
- reject a mathematically attractive model when its interpretation is invalid.

## Uninstallation

```bat
py -3 build_library.py uninstall
```

Alternatively, close CurveExpert and remove this library's `ext_*.py`, `ext_*.pyc`, and `ext_*.pyo` files from `%USERPROFILE%\.curveexpert\lib\2D\Custom`.

## Family summary

| No. | Family | Models | Classification | Scope |
|---:|---|---:|---|---|
| 1 | Power and Scaling | 8 | General scientific/engineering | Shifted, composite, saturating, and smoothly broken power-law models. |
| 2 | Exponential and Decay | 8 | General scientific/engineering | Multi-exponential, stretched, inverse-variable, and drifted exponential models. |
| 3 | Logarithmic and Hybrid | 8 | General scientific/engineering | Shifted logarithmic, log-polynomial, and mixed log-linear models. |
| 4 | Rational and Pade | 8 | General scientific/engineering | Pade-type rational approximants and inverse-polynomial response models. |
| 5 | Sigmoidal and Growth | 10 | General scientific/engineering | Logistic, Richards, Gompertz, Chapman-Richards, and pulse-like sigmoids. |
| 6 | Hill and Dose Response | 8 | General scientific/engineering | Hill, Emax, inhibition, biphasic, and hormetic response curves. |
| 7 | Peak and Distribution | 10 | General scientific/engineering | Symmetric, asymmetric, heavy-tailed, and positive-domain peak profiles. |
| 8 | Adsorption and Saturation | 10 | General scientific/engineering | Classical and generalized isotherm and finite-capacity saturation models. |
| 9 | Kinetic and Transient | 8 | General scientific/engineering | Rise, relaxation, consecutive-reaction, pulse, and damped-step response models. |
| 10 | Periodic and Oscillatory | 8 | General scientific/engineering | Harmonic, multi-harmonic, damped, chirped, modulated, and beating signals. |
| 11 | Rheology and Transport | 8 | General scientific/engineering | Yield-stress, generalized Newtonian, and shear-dependent viscosity models. |
| 12 | Smooth Transition and Piecewise | 8 | General scientific/engineering | Differentiable approximations to hinges, caps, plateaus, V-shapes, and line transitions. |
| 13 | Polynomial and Basis Expansions | 12 | General scientific/engineering | Polynomial, Laurent, fractional-polynomial, and mixed basis regressions. |
| 14 | Inverse and Reciprocal | 12 | General scientific/engineering | Shifted reciprocal, inverse-power, and reciprocal-hybrid models. |
| 15 | Saturation and Hyperbolic | 12 | General scientific/engineering | Finite-capacity, hyperbolic, algebraic, and asymptotic saturation models. |
| 16 | Probability CDF and Survival | 12 | General scientific/engineering | Scaled cumulative-distribution and survival curves for common probability families. |
| 17 | Extreme Value and Heavy Tail | 12 | General scientific/engineering | Power-law, generalized Pareto, Burr, Student-type, and tempered heavy-tail responses. |
| 18 | Diffusion and Transport Profiles | 12 | General scientific/engineering | Error-function fronts, diffusion kernels, release profiles, and advective attenuation curves. |
| 19 | Population and Ecological | 12 | General scientific/engineering | Resource-response, density dependence, recruitment, and population growth models. |
| 20 | Enzyme and Binding Kinetics | 12 | General scientific/engineering | Enzyme-rate, inhibition, cooperative binding, and receptor occupancy models. |
| 21 | Reliability and Fatigue | 12 | General scientific/engineering | Survival, hazard, fatigue-life, crack-growth, and cumulative-damage regressions. |
| 22 | Geotechnical and Hydraulic | 12 | General scientific/engineering | Hydraulic rating, infiltration, soil retention, conductivity, threshold transport, and attenuation models. |
| 23 | Thermal and Reaction Engineering | 12 | General scientific/engineering | Temperature dependence, vapor pressure, heat transfer, shift factors, and reaction conversion models. |
| 24 | Finance and Economic Growth | 12 | General scientific/engineering | Growth, adoption, diffusion, learning, demand, discounting, and mean-reversion curves. |
| 25 | Spectral and Wave Packets | 12 | General scientific/engineering | Localized oscillations, wavelets, chirps, harmonics, beating, and spectral-line models. |
| 26 | Asymmetric Sigmoids | 12 | General scientific/engineering | Richards, Gompertz, Weibull, skewed, double, and generalized asymmetric transition models. |
| 27 | Multi-Peak Mixtures | 12 | General scientific/engineering | Two- and three-component peak mixtures with Gaussian, Lorentzian, lognormal, Gumbel, and sech profiles. |
| 28 | Threshold and Activation | 12 | General scientific/engineering | Hard and smooth thresholds, onset laws, capped ramps, dead zones, and activated responses. |
| 29 | Kernel and Basis Models | 12 | General scientific/engineering | Gaussian, Laplacian, Cauchy, rational-quadratic, Matern, periodic, sinc, and compact kernels. |
| 30 | Orthogonal Polynomial Series | 12 | General scientific/engineering | Chebyshev, Legendre, Hermite, and Bernstein regression bases. |
| 31 | Transformed Response and Elasticity | 12 | General scientific/engineering | Box-Cox, generalized-log, elasticity, and smooth signed transforms. |
| 32 | Pharmacokinetic Profiles | 12 | General scientific/engineering | Absorption, transit-compartment, infusion, recirculation, and clearance profiles. |
| 33 | Epidemic and Adoption Curves | 12 | General scientific/engineering | Incidence waves, cumulative outbreaks, Bass diffusion, and seasonal adoption profiles. |
| 34 | Soil Water and Hydrology | 12 | General scientific/engineering | Water-retention, infiltration, runoff, rating, recession, and hydrograph models. |
| 35 | Coastal and Ocean Engineering | 12 | General scientific/engineering | Wave spectra, exceedance, attenuation, overtopping, sediment transport, and directional spreading. |
| 36 | Viscoelastic Relaxation and Creep | 12 | General scientific/engineering | Classical, fractional, dielectric-analogue, and multi-element relaxation and creep responses. |
| 37 | Electrochemical and Battery | 11 | General scientific/engineering | Electrode kinetics, transient current, impedance scaling, and battery charge-discharge relations. |
| 38 | Chromatography and Separation | 11 | General scientific/engineering | Asymmetric chromatographic peaks, breakthrough curves, residence-time profiles, and plate-height equations. |
| 39 | Turbulence, Boundary Layer, and Flow | 11 | General scientific/engineering | Wall laws, boundary layers, wakes, jets, turbulence profiles, and friction correlations. |
| 40 | Fracture, Damage, and Creep | 11 | General scientific/engineering | Fatigue-life, crack-growth, damage-evolution, and creep-deformation regressions. |
| 41 | Optical Spectroscopy and Line Shapes | 11 | General scientific/engineering | Fano, dispersive, derivative, diffraction, interference, absorption-edge, and asymmetric spectral profiles. |
| 42 | Learning, Performance, and Queueing | 11 | General scientific/engineering | Learning curves, acquisition and forgetting, utilization delays, throughput, and queue response models. |
| 43 | Atmospheric and Environmental | 11 | General scientific/engineering | Plume, deposition, scavenging, biodegradation, seasonal, photosynthetic, aerosol, and soil-gas profiles. |
| 44 | Particle Size and Mineral Processing | 11 | General scientific/engineering | Particle-size distributions, grinding kinetics, energy-size relations, and separator efficiency curves. |
| 45 | Neural Activation and Soft Nonlinearity | 11 | General scientific/engineering | Smooth activation, clipping, shrinkage, and saturating nonlinear regression models. |
| 46 | Frequency Response and Resonance | 11 | General scientific/engineering | Mechanical and electrical resonance, Debye relaxation, filters, notch, and multi-resonance responses. |
| 47 | Statistical Density Kernels | 20 | Dedicated statistical | Scaled continuous probability-density and density-kernel regression curves. |
| 48 | Statistical CDF and Survival Extensions | 20 | Dedicated statistical | Additional scaled cumulative-distribution and survival regression models. |
| 49 | Statistical Hazard and Cumulative Hazard | 20 | Dedicated statistical | Parametric hazard-rate and cumulative-hazard regression models. |
| 50 | Statistical Count Mean and Dispersion | 20 | Dedicated statistical | Generalised-count mean and variance regression models. |
| 51 | Statistical GLM Inverse Links | 20 | Dedicated statistical | Inverse-link response curves used in generalised linear and related regression models. |
| 52 | Statistical Robust Influence and Weight Curves | 20 | Dedicated statistical | Robust M-estimation influence, score, and weight curves represented as regression models. |
| 53 | Statistical Kernel Models | 20 | Dedicated statistical | Kernel-density, local-regression, and covariance-style basis models. |
| 54 | Statistical Skew and Heavy-Tail Curves | 20 | Dedicated statistical | Asymmetric, leptokurtic, and heavy-tail density-kernel regression models. |
| 55 | Statistical Mixture Density Curves | 20 | Dedicated statistical | Two- and three-component statistical mixture regression models. |
| 56 | Statistical Order-Statistic Curves | 20 | Dedicated statistical | CDF and density models for sample maxima and minima. |
| 57 | Statistical Quantile and Rank Curves | 20 | Dedicated statistical | Quantile models, normal scores, and rank-size regression relations. |
| 58 | Statistical Extreme-Value Extensions | 20 | Dedicated statistical | GEV, GPD, Frechet, reverse-Weibull, and Gumbel tail models. |
| 59 | Statistical Survival Cure and Frailty | 20 | Dedicated statistical | Cure-fraction, promotion-time, frailty, proportional-odds, and competing-risk survival curves. |
| 60 | Statistical Time-Series Correlation | 20 | Dedicated statistical | Continuous-lag autocorrelation models for stationary and seasonal processes. |
| 61 | Statistical Spectral-Density Models | 20 | Dedicated statistical | Parametric spectra for time-series, stochastic-process, and signal regression. |
| 62 | Statistical Covariance Models | 20 | Dedicated statistical | Stationary, periodic, compact-support, and Gaussian-process covariance models. |
| 63 | Statistical Variogram Models | 20 | Dedicated statistical | Classical, nested, oscillatory, and bounded semivariogram models. |
| 64 | Statistical Bayesian Prior Shapes | 20 | Dedicated statistical | Common Bayesian prior densities and shrinkage-prior kernels. |
| 65 | Statistical Entropy and Information Curves | 20 | Dedicated statistical | Entropy, divergence, scoring-rule, and information models for probability regression. |
| 66 | Statistical Power and Operating-Characteristic Curves | 20 | Dedicated statistical | Power, ROC, precision-recall, threshold, and diagnostic operating curves. |
| 67 | Statistical Bounded-Response Models | 20 | Dedicated statistical | Beta-regression, fractional-response, and bounded nonlinear mean models. |
| 68 | Statistical Zero-Inflated and Hurdle Models | 20 | Dedicated statistical | Two-part, zero-inflated, hurdle, occupancy, and dropout-adjusted mean curves. |
| 69 | Statistical Smoothing and Basis Curves | 20 | Dedicated statistical | Spline, radial-basis, local-polynomial, and penalised-smoother regression curves. |
| 70 | Statistical Distribution Transformations | 20 | Dedicated statistical | Variance-stabilising, link, power, and normalising transformations. |
| 71 | Statistical Reliability Growth and Renewal | 20 | Dedicated statistical | Repairable-system, software-reliability, NHPP, renewal, and failure-intensity curves. |

**Total:** 1,000 models in 71 families.

## Complete model catalogue

Each formula is shown in a full-width mathematical block. Metadata is placed in a separate two-column table.

## Family 01: Power and Scaling

**Identifier:** `power_and_scaling`  
**Classification:** General scientific/engineering family  
**Models:** 8  
**Scope:** Shifted, composite, saturating, and smoothly broken power-law models.

#### 0001. Shifted Power with Offset

$y=c + a\,{\left(x + s\right)}^{b}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Power and Scaling; Shifted Power with Offset` |
| Parameters shown in results | `a`, `b`, `c`, `s` |
| Parameter count | 4 |
| Valid input domain | x + s > 0 when b is non-integer |
| Notes | — |
| Python file | `ext_power_and_scaling_shifted_power_offset.py` |

#### 0002. Double Power Sum

$y=c + a\,{x}^{b} + d\,{x}^{e}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Power and Scaling; Double Power Sum` |
| Parameters shown in results | `a`, `b`, `c`, `d`, `e` |
| Parameter count | 5 |
| Valid input domain | x > 0 for unrestricted real exponents |
| Notes | — |
| Python file | `ext_power_and_scaling_double_power_sum.py` |

#### 0003. Power-Exponential Hybrid

$y=c + a\,{x}^{b}\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Power and Scaling; Power-Exponential Hybrid` |
| Parameters shown in results | `a`, `b`, `logk`, `c` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_power_and_scaling_power_exponential_hybrid.py` |

#### 0004. Power-Log Hybrid

$y=c + a\,{x}^{b}\,\ln\left(x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Power and Scaling; Power-Log Hybrid` |
| Parameters shown in results | `a`, `b`, `c` |
| Parameter count | 3 |
| Valid input domain | x > 0; x close to 1 may reduce identifiability |
| Notes | — |
| Python file | `ext_power_and_scaling_power_log_hybrid.py` |

#### 0005. Inverse Shifted Power

$y=c + \frac{a}{{\left(x + s\right)}^{b}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Power and Scaling; Inverse Shifted Power` |
| Parameters shown in results | `a`, `b`, `c`, `s` |
| Parameter count | 4 |
| Valid input domain | x + s > 0 |
| Notes | — |
| Python file | `ext_power_and_scaling_inverse_shifted_power.py` |

#### 0006. Power Saturation with Log Scale

$y=c + \frac{a\,{x}^{b}}{\exp\left(\mathrm{logk}\,b\right) + {x}^{b}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Power and Scaling; Power Saturation with Log Scale` |
| Parameters shown in results | `a`, `b`, `logk`, `c` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_power_and_scaling_power_saturation_logscale.py` |

#### 0007. Smooth Broken Power Law

$\begin{aligned} y ={}& c \\ &{} + a\,{x}^{\mathrm{b1}}\,{\left(1 + \frac{x}{\exp\left(\mathrm{logk}\right)}\right)}^{\mathrm{b2} - \mathrm{b1}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Power and Scaling; Smooth Broken Power Law` |
| Parameters shown in results | `a`, `b1`, `b2`, `logk`, `c` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_power_and_scaling_smooth_broken_power.py` |

#### 0008. Power Ratio Transition

$\begin{aligned} y ={}& c \\ &{} + \frac{a\,{\left(\frac{x}{\exp\left(\mathrm{logk}\right)}\right)}^{b}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logk}\right)}\right)}^{d}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Power and Scaling; Power Ratio Transition` |
| Parameters shown in results | `a`, `b`, `d`, `logk`, `c` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_power_and_scaling_power_ratio_transition.py` |

## Family 02: Exponential and Decay

**Identifier:** `exponential_and_decay`  
**Classification:** General scientific/engineering family  
**Models:** 8  
**Scope:** Multi-exponential, stretched, inverse-variable, and drifted exponential models.

#### 0009. Bi-Exponential with Offset

$\begin{aligned} y ={}& c \\ &{} + \mathrm{a1}\,\exp\left(-\exp\left(\mathrm{logkslow}\right)\,x\right) \\ &{} + \mathrm{a2}\,\exp\left(-\left(\exp\left(\mathrm{logkslow}\right) + \exp\left(\mathrm{logdelta}\right)\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Exponential and Decay; Bi-Exponential with Offset` |
| Parameters shown in results | `a1`, `logkslow`, `a2`, `logdelta`, `c` |
| Parameter count | 5 |
| Valid input domain | typically x >= 0 |
| Notes | Ordered decay rates reduce parameter interchangeability. |
| Python file | `ext_exponential_and_decay_biexponential_offset.py` |

#### 0010. Tri-Exponential with Offset

$\begin{aligned} y ={}& c \\ &{} + \mathrm{a1}\,\exp\left(-\exp\left(\mathrm{logkslow}\right)\,x\right) \\ &{} + \mathrm{a2}\,\exp\left(-\left(\exp\left(\mathrm{logkslow}\right) + \exp\left(\mathrm{logdelta}\right)\right)\,x\right) \\ &{} + 0.5\,\mathrm{a2}\,\exp\left(-\left(\exp\left(\mathrm{logkslow}\right) + 2\,\exp\left(\mathrm{logdelta}\right)\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Exponential and Decay; Tri-Exponential with Offset` |
| Parameters shown in results | `a1`, `logkslow`, `a2`, `logdelta`, `c` |
| Parameter count | 5 |
| Valid input domain | typically x >= 0; high parameter correlation is possible |
| Notes | Ordered decay rates reduce parameter interchangeability. |
| Python file | `ext_exponential_and_decay_triexponential_offset.py` |

#### 0011. Stretched Exponential Decay

$\begin{aligned} y ={}& c \\ &{} + a\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logbeta}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Exponential and Decay; Stretched Exponential Decay` |
| Parameters shown in results | `a`, `logtau`, `logbeta`, `c` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_exponential_and_decay_stretched_exponential_decay.py` |

#### 0012. Weibull Exponential Rise

$\begin{aligned} y ={}& c \\ &{} + a\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logbeta}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Exponential and Decay; Weibull Exponential Rise` |
| Parameters shown in results | `a`, `logtau`, `logbeta`, `c` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_exponential_and_decay_weibull_exponential_rise.py` |

#### 0013. Exponential with Linear Drift

$y=c + a\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right) + m\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Exponential and Decay; Exponential with Linear Drift` |
| Parameters shown in results | `a`, `logk`, `m`, `c` |
| Parameter count | 4 |
| Valid input domain | any real x, but commonly x >= 0 |
| Notes | — |
| Python file | `ext_exponential_and_decay_exponential_with_linear_drift.py` |

#### 0014. Power Prefactor Exponential

$y=c + a\,{x}^{p}\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Exponential and Decay; Power Prefactor Exponential` |
| Parameters shown in results | `a`, `p`, `logk`, `c` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_exponential_and_decay_power_prefactor_exponential.py` |

#### 0015. Inverse-X Exponential

$y=c + a\,\exp\left(\frac{-\exp\left(\mathrm{logk}\right)}{x + s}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Exponential and Decay; Inverse-X Exponential` |
| Parameters shown in results | `a`, `logk`, `s`, `c` |
| Parameter count | 4 |
| Valid input domain | x + s > 0 |
| Notes | — |
| Python file | `ext_exponential_and_decay_inverse_x_exponential.py` |

#### 0016. Arrhenius-Type Offset

$y=c + a\,\exp\left(\frac{-E}{x + s}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Exponential and Decay; Arrhenius-Type Offset` |
| Parameters shown in results | `a`, `E`, `s`, `c` |
| Parameter count | 4 |
| Valid input domain | x + s > 0 |
| Notes | — |
| Python file | `ext_exponential_and_decay_arrhenius_offset.py` |

## Family 03: Logarithmic and Hybrid

**Identifier:** `logarithmic_and_hybrid`  
**Classification:** General scientific/engineering family  
**Models:** 8  
**Scope:** Shifted logarithmic, log-polynomial, and mixed log-linear models.

#### 0017. Shifted Logarithm

$y=c + a\,\ln\left(x + s\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Logarithmic and Hybrid; Shifted Logarithm` |
| Parameters shown in results | `a`, `s`, `c` |
| Parameter count | 3 |
| Valid input domain | x + s > 0 |
| Notes | — |
| Python file | `ext_logarithmic_and_hybrid_shifted_logarithm.py` |

#### 0018. Quadratic in Logarithm

$y=c + a\,\ln\left(x\right) + b\,{\ln\left(x\right)}^{2}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Logarithmic and Hybrid; Quadratic in Logarithm` |
| Parameters shown in results | `a`, `b`, `c` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_logarithmic_and_hybrid_quadratic_logarithm.py` |

#### 0019. Power of Logarithm

$y=c + a\,{\ln\left(x\right)}^{p}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Logarithmic and Hybrid; Power of Logarithm` |
| Parameters shown in results | `a`, `p`, `c` |
| Parameter count | 3 |
| Valid input domain | x > 1 for unrestricted real p |
| Notes | — |
| Python file | `ext_logarithmic_and_hybrid_log_power.py` |

#### 0020. Reciprocal Logarithm

$y=c + \frac{a}{b + \ln\left(x\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Logarithmic and Hybrid; Reciprocal Logarithm` |
| Parameters shown in results | `a`, `b`, `c` |
| Parameter count | 3 |
| Valid input domain | x > 0 and b + log(x) != 0 |
| Notes | — |
| Python file | `ext_logarithmic_and_hybrid_reciprocal_logarithm.py` |

#### 0021. Logarithmic Saturation

$y=c + a\,\ln\left(1 + \frac{x}{\exp\left(\mathrm{logk}\right)}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Logarithmic and Hybrid; Logarithmic Saturation` |
| Parameters shown in results | `a`, `logk`, `c` |
| Parameter count | 3 |
| Valid input domain | x > -exp(logk) |
| Notes | — |
| Python file | `ext_logarithmic_and_hybrid_logarithmic_saturation.py` |

#### 0022. Logarithmic Ratio

$y=c + a\,\ln\left(\frac{x + \mathrm{s1}}{x + \mathrm{s2}}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Logarithmic and Hybrid; Logarithmic Ratio` |
| Parameters shown in results | `a`, `s1`, `s2`, `c` |
| Parameter count | 4 |
| Valid input domain | x+s1 > 0 and x+s2 > 0 |
| Notes | — |
| Python file | `ext_logarithmic_and_hybrid_logarithmic_ratio.py` |

#### 0023. Exponential Log-Quadratic

$y=c + a\,\exp\left(b\,\ln\left(x\right) + d\,{\ln\left(x\right)}^{2}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Logarithmic and Hybrid; Exponential Log-Quadratic` |
| Parameters shown in results | `a`, `b`, `d`, `c` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_logarithmic_and_hybrid_exponential_log_quadratic.py` |

#### 0024. Log-Linear Interaction

$y=c + a\,\ln\left(x\right) + b\,x + d\,x\,\ln\left(x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Logarithmic and Hybrid; Log-Linear Interaction` |
| Parameters shown in results | `a`, `b`, `d`, `c` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_logarithmic_and_hybrid_log_linear_interaction.py` |

## Family 04: Rational and Pade

**Identifier:** `rational_and_pade`  
**Classification:** General scientific/engineering family  
**Models:** 8  
**Scope:** Pade-type rational approximants and inverse-polynomial response models.

#### 0025. Pade [1/1]

$y=\frac{a + b\,x}{1 + c\,x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rational and Pade; Pade [1/1]` |
| Parameters shown in results | `a`, `b`, `c` |
| Parameter count | 3 |
| Valid input domain | 1 + c*x != 0 |
| Notes | — |
| Python file | `ext_rational_and_pade_pade_11.py` |

#### 0026. Pade [2/1]

$y=\frac{a + b\,x + c\,{x}^{2}}{1 + d\,x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rational and Pade; Pade [2/1]` |
| Parameters shown in results | `a`, `b`, `c`, `d` |
| Parameter count | 4 |
| Valid input domain | 1 + d*x != 0 |
| Notes | — |
| Python file | `ext_rational_and_pade_pade_21.py` |

#### 0027. Pade [1/2]

$y=\frac{a + b\,x}{1 + c\,x + d\,{x}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rational and Pade; Pade [1/2]` |
| Parameters shown in results | `a`, `b`, `c`, `d` |
| Parameter count | 4 |
| Valid input domain | denominator != 0 |
| Notes | — |
| Python file | `ext_rational_and_pade_pade_12.py` |

#### 0028. Pade [2/2]

$y=\frac{a + b\,x + c\,{x}^{2}}{1 + d\,x + e\,{x}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rational and Pade; Pade [2/2]` |
| Parameters shown in results | `a`, `b`, `c`, `d`, `e` |
| Parameter count | 5 |
| Valid input domain | denominator != 0 |
| Notes | — |
| Python file | `ext_rational_and_pade_pade_22.py` |

#### 0029. Reciprocal Quadratic

$y=\mathrm{c0} + \frac{a}{1 + b\,x + d\,{x}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rational and Pade; Reciprocal Quadratic` |
| Parameters shown in results | `a`, `b`, `d`, `c0` |
| Parameter count | 4 |
| Valid input domain | denominator != 0 |
| Notes | — |
| Python file | `ext_rational_and_pade_reciprocal_quadratic.py` |

#### 0030. Rational Saturation with Offset

$y=c + \frac{a\,x}{\exp\left(\mathrm{logk}\right) + x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rational and Pade; Rational Saturation with Offset` |
| Parameters shown in results | `a`, `logk`, `c` |
| Parameter count | 3 |
| Valid input domain | x != -exp(logk); commonly x >= 0 |
| Notes | — |
| Python file | `ext_rational_and_pade_rational_saturation_offset.py` |

#### 0031. Rational Power Response

$y=c + \frac{a\,{x}^{p}}{1 + b\,{x}^{p}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rational and Pade; Rational Power Response` |
| Parameters shown in results | `a`, `p`, `b`, `c` |
| Parameter count | 4 |
| Valid input domain | x > 0 and denominator != 0 |
| Notes | — |
| Python file | `ext_rational_and_pade_rational_power.py` |

#### 0032. Inverse Cubic Polynomial

$y=\mathrm{c0} + \frac{a}{1 + b\,x + c\,{x}^{2} + d\,{x}^{3}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rational and Pade; Inverse Cubic Polynomial` |
| Parameters shown in results | `a`, `b`, `c`, `d`, `c0` |
| Parameter count | 5 |
| Valid input domain | denominator != 0 |
| Notes | — |
| Python file | `ext_rational_and_pade_inverse_cubic_polynomial.py` |

## Family 05: Sigmoidal and Growth

**Identifier:** `sigmoidal_and_growth`  
**Classification:** General scientific/engineering family  
**Models:** 10  
**Scope:** Logistic, Richards, Gompertz, Chapman-Richards, and pulse-like sigmoids.

#### 0033. Four-Parameter Logistic

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(-k\,\left(x - \mathrm{x0}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Sigmoidal and Growth; Four-Parameter Logistic` |
| Parameters shown in results | `lower`, `upper`, `k`, `x0` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_sigmoidal_and_growth_logistic_4p.py` |

#### 0034. Five-Parameter Logistic

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{{\left(1 + \exp\left(-k\,\left(x - \mathrm{x0}\right)\right)\right)}^{\exp\left(\mathrm{lognu}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Sigmoidal and Growth; Five-Parameter Logistic` |
| Parameters shown in results | `lower`, `upper`, `k`, `x0`, `lognu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_sigmoidal_and_growth_logistic_5p.py` |

#### 0035. Richards Logistic

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{{\left(1 + \exp\left(\mathrm{lognu}\right)\,\exp\left(-k\,\left(x - \mathrm{x0}\right)\right)\right)}^{\frac{1}{\exp\left(\mathrm{lognu}\right)}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Sigmoidal and Growth; Richards Logistic` |
| Parameters shown in results | `lower`, `upper`, `k`, `x0`, `lognu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_sigmoidal_and_growth_richards_logistic.py` |

#### 0036. Gompertz Growth

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\exp\left(-\exp\left(-k\,\left(x - \mathrm{x0}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Sigmoidal and Growth; Gompertz Growth` |
| Parameters shown in results | `lower`, `upper`, `k`, `x0` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_sigmoidal_and_growth_gompertz_growth.py` |

#### 0037. Generalized Gompertz

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,{\exp\left(-\exp\left(-k\,\left(x - \mathrm{x0}\right)\right)\right)}^{\exp\left(\mathrm{lognu}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Sigmoidal and Growth; Generalized Gompertz` |
| Parameters shown in results | `lower`, `upper`, `k`, `x0`, `lognu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_sigmoidal_and_growth_generalized_gompertz.py` |

#### 0038. Hyperbolic-Tangent Sigmoid

$y=\mathrm{mid} + \mathrm{amp}\,\tanh\left(k\,\left(x - \mathrm{x0}\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Sigmoidal and Growth; Hyperbolic-Tangent Sigmoid` |
| Parameters shown in results | `mid`, `amp`, `k`, `x0` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_sigmoidal_and_growth_tanh_sigmoid.py` |

#### 0039. Arctangent Sigmoid

$y=\mathrm{mid} + \mathrm{amp}\,\frac{2}{\pi}\,\arctan\left(k\,\left(x - \mathrm{x0}\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Sigmoidal and Growth; Arctangent Sigmoid` |
| Parameters shown in results | `mid`, `amp`, `k`, `x0` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_sigmoidal_and_growth_arctangent_sigmoid.py` |

#### 0040. Double-Logistic Pulse

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{a1}}{1 + \exp\left(-\left(\frac{4}{\max\left(\left\lvert \mathrm{x2} - \mathrm{x1} \right\rvert, 1e-12\right)}\right)\,\left(x - \mathrm{x1}\right)\right)} \\ &{} - \frac{\mathrm{a2}}{1 + \exp\left(-\left(\frac{4}{\max\left(\left\lvert \mathrm{x2} - \mathrm{x1} \right\rvert, 1e-12\right)}\right)\,\left(x - \mathrm{x2}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Sigmoidal and Growth; Double-Logistic Pulse` |
| Parameters shown in results | `base`, `a1`, `x1`, `a2`, `x2` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_sigmoidal_and_growth_double_logistic_pulse.py` |

#### 0041. Logistic with Linear Drift

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(-k\,\left(x - \mathrm{x0}\right)\right)} \\ &{} + m\,x \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Sigmoidal and Growth; Logistic with Linear Drift` |
| Parameters shown in results | `lower`, `upper`, `k`, `x0`, `m` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_sigmoidal_and_growth_logistic_with_drift.py` |

#### 0042. Chapman-Richards Growth

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,{\left(1 - \exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)\right)}^{\exp\left(\mathrm{logp}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Sigmoidal and Growth; Chapman-Richards Growth` |
| Parameters shown in results | `lower`, `upper`, `logk`, `logp` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_sigmoidal_and_growth_chapman_richards.py` |

## Family 06: Hill and Dose Response

**Identifier:** `hill_and_dose_response`  
**Classification:** General scientific/engineering family  
**Models:** 8  
**Scope:** Hill, Emax, inhibition, biphasic, and hormetic response curves.

#### 0043. Hill Activation (4P)

$\begin{aligned} y ={}& \mathrm{bottom} \\ &{} + \frac{\left(\mathrm{top} - \mathrm{bottom}\right)\,{x}^{\exp\left(\mathrm{logn}\right)}}{\exp\left(\mathrm{logec50}\,\exp\left(\mathrm{logn}\right)\right) + {x}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Hill and Dose Response; Hill Activation (4P)` |
| Parameters shown in results | `bottom`, `top`, `logec50`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_hill_and_dose_response_hill_activation_4p.py` |

#### 0044. Hill Inhibition (4P)

$\begin{aligned} y ={}& \mathrm{bottom} \\ &{} + \frac{\mathrm{top} - \mathrm{bottom}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logec50}\right)}\right)}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Hill and Dose Response; Hill Inhibition (4P)` |
| Parameters shown in results | `bottom`, `top`, `logec50`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_hill_and_dose_response_hill_inhibition_4p.py` |

#### 0045. Hill Response with Linear Baseline

$\begin{aligned} y ={}& \mathrm{bottom} \\ &{} + \mathrm{slope}\,x \\ &{} + \frac{\mathrm{emax}\,{x}^{\exp\left(\mathrm{logn}\right)}}{\exp\left(\mathrm{logec50}\,\exp\left(\mathrm{logn}\right)\right) + {x}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Hill and Dose Response; Hill Response with Linear Baseline` |
| Parameters shown in results | `bottom`, `slope`, `emax`, `logec50`, `logn` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_hill_and_dose_response_hill_with_linear_baseline.py` |

#### 0046. Substrate Inhibition

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{vmax}\,x}{\exp\left(\mathrm{logkm}\right) + x + \frac{{x}^{2}}{\exp\left(\mathrm{logki}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Hill and Dose Response; Substrate Inhibition` |
| Parameters shown in results | `base`, `vmax`, `logkm`, `logki` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_hill_and_dose_response_substrate_inhibition.py` |

#### 0047. Generalized Emax

$\begin{aligned} y ={}& \mathrm{e0} \\ &{} + \frac{\mathrm{emax}\,{\left(\frac{x}{\exp\left(\mathrm{logec50}\right)}\right)}^{\exp\left(\mathrm{logn}\right)}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logec50}\right)}\right)}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Hill and Dose Response; Generalized Emax` |
| Parameters shown in results | `e0`, `emax`, `logec50`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_hill_and_dose_response_generalized_emax.py` |

#### 0048. Biphasic Hill Difference

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{a1}\,\frac{x}{\exp\left(\mathrm{logk1}\right)}}{1 + \frac{x}{\exp\left(\mathrm{logk1}\right)}} \\ &{} - \frac{\mathrm{a2}\,\frac{x}{\exp\left(\mathrm{logk2}\right)}}{1 + \frac{x}{\exp\left(\mathrm{logk2}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Hill and Dose Response; Biphasic Hill Difference` |
| Parameters shown in results | `base`, `a1`, `logk1`, `a2`, `logk2` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_hill_and_dose_response_biphasic_hill_difference.py` |

#### 0049. Bell-Shaped Hill Product

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{{\left(\frac{x}{\exp\left(\mathrm{logk1}\right)}\right)}^{\exp\left(\mathrm{logn1}\right)}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logk1}\right)}\right)}^{\exp\left(\mathrm{logn1}\right)}}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logk2}\right)}\right)}^{\exp\left(\mathrm{logn1}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Hill and Dose Response; Bell-Shaped Hill Product` |
| Parameters shown in results | `base`, `amp`, `logk1`, `logn1`, `logk2` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_hill_and_dose_response_bell_shaped_hill_product.py` |

#### 0050. Brain-Cousens Hormesis

$\begin{aligned} y ={}& \mathrm{bottom} \\ &{} + \frac{\mathrm{top} - \mathrm{bottom} + f\,x}{1 + \exp\left(b\,\left(\ln\left(x\right) - \mathrm{logec50}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Hill and Dose Response; Brain-Cousens Hormesis` |
| Parameters shown in results | `bottom`, `top`, `f`, `b`, `logec50` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_hill_and_dose_response_brain_cousens_hormesis.py` |

## Family 07: Peak and Distribution

**Identifier:** `peak_and_distribution`  
**Classification:** General scientific/engineering family  
**Models:** 10  
**Scope:** Symmetric, asymmetric, heavy-tailed, and positive-domain peak profiles.

#### 0051. Gaussian Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Peak and Distribution; Gaussian Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_peak_and_distribution_gaussian_peak.py` |

#### 0052. Generalized Gaussian Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logalpha}\right)} \right\rvert}^{\exp\left(\mathrm{logbeta}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Peak and Distribution; Generalized Gaussian Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logalpha`, `logbeta` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_peak_and_distribution_generalized_gaussian_peak.py` |

#### 0053. Lorentzian Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{loggamma}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Peak and Distribution; Lorentzian Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `loggamma` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_peak_and_distribution_lorentzian_peak.py` |

#### 0054. Pearson VII Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logalpha}\right)}\right)}^{2}\right)}^{\exp\left(\mathrm{logm}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Peak and Distribution; Pearson VII Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logalpha`, `logm` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_peak_and_distribution_pearson_vii_peak.py` |

#### 0055. Pseudo-Voigt Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{eta\_raw}\right)}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right) + \frac{1 - \frac{1}{1 + \exp\left(-\mathrm{eta\_raw}\right)}}{1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Peak and Distribution; Pseudo-Voigt Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma`, `eta_raw` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_peak_and_distribution_pseudo_voigt_peak.py` |

#### 0056. Moffat Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logalpha}\right)}\right)}^{2}\right)}^{\exp\left(\mathrm{logbeta}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Peak and Distribution; Moffat Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logalpha`, `logbeta` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_peak_and_distribution_moffat_peak.py` |

#### 0057. Lognormal Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{\ln\left(x\right) - \mathrm{logmu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{x} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Peak and Distribution; Lognormal Peak` |
| Parameters shown in results | `base`, `amp`, `logmu`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_peak_and_distribution_lognormal_peak.py` |

#### 0058. Gumbel Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logbeta}\right)}\right) - \exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logbeta}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Peak and Distribution; Gumbel Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logbeta` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_peak_and_distribution_gumbel_peak.py` |

#### 0059. Sech-Squared Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\cosh\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Peak and Distribution; Sech-Squared Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_peak_and_distribution_sech_squared_peak.py` |

#### 0060. Skew-Normal Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)\,\left(1 + \mathrm{erf}\left(\frac{\mathrm{alpha}\,\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}}{\sqrt{2}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Peak and Distribution; Skew-Normal Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma`, `alpha` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_peak_and_distribution_skew_normal_peak.py` |

## Family 08: Adsorption and Saturation

**Identifier:** `adsorption_and_saturation`  
**Classification:** General scientific/engineering family  
**Models:** 10  
**Scope:** Classical and generalized isotherm and finite-capacity saturation models.

#### 0061. Langmuir Isotherm

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{qmax}\,\exp\left(\mathrm{logk}\right)\,x}{1 + \exp\left(\mathrm{logk}\right)\,x} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Adsorption and Saturation; Langmuir Isotherm` |
| Parameters shown in results | `base`, `qmax`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_adsorption_and_saturation_langmuir_isotherm.py` |

#### 0062. Freundlich Isotherm

$y=\mathrm{base} + \exp\left(\mathrm{logkf}\right)\,{x}^{\exp\left(\mathrm{logn}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Adsorption and Saturation; Freundlich Isotherm` |
| Parameters shown in results | `base`, `logkf`, `logn` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_adsorption_and_saturation_freundlich_isotherm.py` |

#### 0063. Sips Isotherm

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{qmax}\,{\left(\exp\left(\mathrm{logk}\right)\,x\right)}^{\exp\left(\mathrm{logn}\right)}}{1 + {\left(\exp\left(\mathrm{logk}\right)\,x\right)}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Adsorption and Saturation; Sips Isotherm` |
| Parameters shown in results | `base`, `qmax`, `logk`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_adsorption_and_saturation_sips_isotherm.py` |

#### 0064. Toth Isotherm

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{qmax}\,\exp\left(\mathrm{logk}\right)\,x}{{\left(1 + {\left(\exp\left(\mathrm{logk}\right)\,x\right)}^{\exp\left(\mathrm{logt}\right)}\right)}^{\frac{1}{\exp\left(\mathrm{logt}\right)}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Adsorption and Saturation; Toth Isotherm` |
| Parameters shown in results | `base`, `qmax`, `logk`, `logt` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_adsorption_and_saturation_toth_isotherm.py` |

#### 0065. Redlich-Peterson Isotherm

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{a\,x}{1 + \exp\left(\mathrm{logb}\right)\,{x}^{\frac{1}{1 + \exp\left(-\mathrm{rawg}\right)}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Adsorption and Saturation; Redlich-Peterson Isotherm` |
| Parameters shown in results | `base`, `a`, `logb`, `rawg` |
| Parameter count | 4 |
| Valid input domain | x >= 0 and denominator != 0 |
| Notes | The denominator coefficient is positive and the exponent lies between zero and one. |
| Python file | `ext_adsorption_and_saturation_redlich_peterson.py` |

#### 0066. Temkin Isotherm

$y=\mathrm{base} + b\,\ln\left(1 + \exp\left(\mathrm{logk}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Adsorption and Saturation; Temkin Isotherm` |
| Parameters shown in results | `base`, `b`, `logk` |
| Parameter count | 3 |
| Valid input domain | x > -exp(-logk) |
| Notes | — |
| Python file | `ext_adsorption_and_saturation_temkin_isotherm.py` |

#### 0067. Jovanovic Isotherm

$y=\mathrm{base} + \mathrm{qmax}\,\left(1 - \exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Adsorption and Saturation; Jovanovic Isotherm` |
| Parameters shown in results | `base`, `qmax`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_adsorption_and_saturation_jovanovic_isotherm.py` |

#### 0068. Dubinin-Radushkevich Isotherm

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{qmax}\,\exp\left(-\exp\left(\mathrm{logbeta}\right)\,{\ln\left(1 + \frac{1}{x}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Adsorption and Saturation; Dubinin-Radushkevich Isotherm` |
| Parameters shown in results | `base`, `qmax`, `logbeta` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_adsorption_and_saturation_dubinin_radushkevich.py` |

#### 0069. BET Isotherm

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{qm}\,\exp\left(\mathrm{logc}\right)\,x}{\left(1 - x\right)\,\left(1 + \left(\exp\left(\mathrm{logc}\right) - 1\right)\,x\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Adsorption and Saturation; BET Isotherm` |
| Parameters shown in results | `base`, `qm`, `logc` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_adsorption_and_saturation_bet_isotherm.py` |

#### 0070. Fowler-Guggenheim-Type Saturation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{qmax}\,\exp\left(\mathrm{logk}\right)\,x\,\exp\left(g\,x\right)}{1 + \exp\left(\mathrm{logk}\right)\,x\,\exp\left(g\,x\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Adsorption and Saturation; Fowler-Guggenheim-Type Saturation` |
| Parameters shown in results | `base`, `qmax`, `logk`, `g` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_adsorption_and_saturation_fowler_guggenheim.py` |

## Family 09: Kinetic and Transient

**Identifier:** `kinetic_and_transient`  
**Classification:** General scientific/engineering family  
**Models:** 8  
**Scope:** Rise, relaxation, consecutive-reaction, pulse, and damped-step response models.

#### 0071. First-Order Rise

$y=\mathrm{base} + \mathrm{amp}\,\left(1 - \exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kinetic and Transient; First-Order Rise` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_kinetic_and_transient_first_order_rise.py` |

#### 0072. Second-Order Saturation

$y=\mathrm{base} + \frac{\mathrm{amp}\,x}{\exp\left(\mathrm{logtau}\right) + x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kinetic and Transient; Second-Order Saturation` |
| Parameters shown in results | `base`, `amp`, `logtau` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_kinetic_and_transient_second_order_saturation.py` |

#### 0073. Avrami Kinetics

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logn}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kinetic and Transient; Avrami Kinetics` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_kinetic_and_transient_avrami_kinetics.py` |

#### 0074. Logistic-Delayed Exponential Rise

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(1 - \exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)\right)}{1 + \exp\left(-\mathrm{sharp}\,\left(x - \mathrm{t0}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kinetic and Transient; Logistic-Delayed Exponential Rise` |
| Parameters shown in results | `base`, `amp`, `logk`, `sharp`, `t0` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_kinetic_and_transient_logistic_delayed_rise.py` |

#### 0075. Bateman Two-Stage Transient

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\exp\left(-\exp\left(\mathrm{logkslow}\right)\,x\right) - \exp\left(-\left(\exp\left(\mathrm{logkslow}\right) + \exp\left(\mathrm{logdelta}\right)\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kinetic and Transient; Bateman Two-Stage Transient` |
| Parameters shown in results | `base`, `amp`, `logkslow`, `logdelta` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | The second rate exceeds the first. |
| Python file | `ext_kinetic_and_transient_bateman_two_stage.py` |

#### 0076. Rise-and-Decay Pulse

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\exp\left(\mathrm{logkr}\right)\,x\right)\right)\,\exp\left(-\exp\left(\mathrm{logkd}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kinetic and Transient; Rise-and-Decay Pulse` |
| Parameters shown in results | `base`, `amp`, `logkr`, `logkd` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_kinetic_and_transient_rise_and_decay_pulse.py` |

#### 0077. Damped Step with Overshoot

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\exp\left(\mathrm{logd}\right)\,x\right)\,\left(\cos\left(\exp\left(\mathrm{logw}\right)\,x\right) + \mathrm{zeta}\,\sin\left(\exp\left(\mathrm{logw}\right)\,x\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kinetic and Transient; Damped Step with Overshoot` |
| Parameters shown in results | `base`, `amp`, `logd`, `logw`, `zeta` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_kinetic_and_transient_damped_step_overshoot.py` |

#### 0078. Fractional Relaxation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logalpha}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kinetic and Transient; Fractional Relaxation` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logalpha` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_kinetic_and_transient_fractional_relaxation.py` |

## Family 10: Periodic and Oscillatory

**Identifier:** `periodic_and_oscillatory`  
**Classification:** General scientific/engineering family  
**Models:** 8  
**Scope:** Harmonic, multi-harmonic, damped, chirped, modulated, and beating signals.

#### 0079. Sinusoid with Offset

$y=\mathrm{base} + \mathrm{amp}\,\sin\left(\mathrm{omega}\,x + \mathrm{phase}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Periodic and Oscillatory; Sinusoid with Offset` |
| Parameters shown in results | `base`, `amp`, `omega`, `phase` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_periodic_and_oscillatory_sinusoid_offset.py` |

#### 0080. Sinusoid with Linear Trend

$y=\mathrm{base} + \mathrm{slope}\,x + \mathrm{amp}\,\sin\left(\mathrm{omega}\,x + \mathrm{phase}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Periodic and Oscillatory; Sinusoid with Linear Trend` |
| Parameters shown in results | `base`, `slope`, `amp`, `omega`, `phase` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_periodic_and_oscillatory_sinusoid_linear_trend.py` |

#### 0081. Two-Harmonic Fourier

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{a1}\,\sin\left(\mathrm{omega}\,x\right) \\ &{} + \mathrm{b1}\,\cos\left(\mathrm{omega}\,x\right) \\ &{} + \mathrm{a2}\,\sin\left(2\,\mathrm{omega}\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Periodic and Oscillatory; Two-Harmonic Fourier` |
| Parameters shown in results | `base`, `a1`, `b1`, `a2`, `omega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_periodic_and_oscillatory_two_harmonic_fourier.py` |

#### 0082. Exponentially Damped Sinusoid

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logd}\right)\,x\right)\,\sin\left(\mathrm{omega}\,x + \mathrm{phase}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Periodic and Oscillatory; Exponentially Damped Sinusoid` |
| Parameters shown in results | `base`, `amp`, `logd`, `omega`, `phase` |
| Parameter count | 5 |
| Valid input domain | typically x >= 0 |
| Notes | — |
| Python file | `ext_periodic_and_oscillatory_damped_sinusoid.py` |

#### 0083. Linear-Frequency Chirp

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\sin\left(\mathrm{phase} + \mathrm{omega}\,x + \mathrm{chirp}\,{x}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Periodic and Oscillatory; Linear-Frequency Chirp` |
| Parameters shown in results | `base`, `amp`, `phase`, `omega`, `chirp` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_periodic_and_oscillatory_linear_chirp.py` |

#### 0084. Damped Chirp

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logd}\right)\,x\right)\,\sin\left(\mathrm{omega}\,x + \mathrm{chirp}\,{x}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Periodic and Oscillatory; Damped Chirp` |
| Parameters shown in results | `base`, `amp`, `logd`, `omega`, `chirp` |
| Parameter count | 5 |
| Valid input domain | typically x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_periodic_and_oscillatory_damped_chirp.py` |

#### 0085. Amplitude-Modulated Sinusoid

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \mathrm{mod}\,\sin\left(\mathrm{omegam}\,x\right)\right)\,\sin\left(\mathrm{omegac}\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Periodic and Oscillatory; Amplitude-Modulated Sinusoid` |
| Parameters shown in results | `base`, `amp`, `mod`, `omegam`, `omegac` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_periodic_and_oscillatory_amplitude_modulated_sinusoid.py` |

#### 0086. Two-Frequency Beating

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{a1}\,\sin\left(\exp\left(\mathrm{logomega}\right)\,x\right) \\ &{} + \mathrm{a2}\,\sin\left(\left(\exp\left(\mathrm{logomega}\right) + \exp\left(\mathrm{logdomega}\right)\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Periodic and Oscillatory; Two-Frequency Beating` |
| Parameters shown in results | `base`, `a1`, `logomega`, `a2`, `logdomega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Frequencies are positive and ordered. |
| Python file | `ext_periodic_and_oscillatory_two_frequency_beating.py` |

## Family 11: Rheology and Transport

**Identifier:** `rheology_and_transport`  
**Classification:** General scientific/engineering family  
**Models:** 8  
**Scope:** Yield-stress, generalized Newtonian, and shear-dependent viscosity models.

#### 0087. Ostwald-de Waele Power Law

$y=\exp\left(\mathrm{logk}\right)\,{x}^{\exp\left(\mathrm{logn}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rheology and Transport; Ostwald-de Waele Power Law` |
| Parameters shown in results | `logk`, `logn` |
| Parameter count | 2 |
| Valid input domain | x >= 0 |
| Notes | No yield-stress term. |
| Python file | `ext_rheology_and_transport_ostwald_de_waele.py` |

#### 0088. Herschel-Bulkley

$y=\mathrm{tau0} + \exp\left(\mathrm{logk}\right)\,{x}^{\exp\left(\mathrm{logn}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rheology and Transport; Herschel-Bulkley` |
| Parameters shown in results | `tau0`, `logk`, `logn` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | Same algebraic form as a power law with an explicit yield-stress interpretation. |
| Python file | `ext_rheology_and_transport_herschel_bulkley.py` |

#### 0089. Bingham Plastic

$y=\mathrm{tau0} + \mathrm{mu}\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rheology and Transport; Bingham Plastic` |
| Parameters shown in results | `tau0`, `mu` |
| Parameter count | 2 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_rheology_and_transport_bingham_plastic.py` |

#### 0090. Casson Model

$y={\left(\sqrt{\exp\left(\mathrm{logtau0}\right)} + \sqrt{\exp\left(\mathrm{logeta}\right)\,x}\right)}^{2}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rheology and Transport; Casson Model` |
| Parameters shown in results | `logtau0`, `logeta` |
| Parameter count | 2 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_rheology_and_transport_casson_model.py` |

#### 0091. Cross Viscosity

$\begin{aligned} y ={}& \mathrm{eta\_inf} \\ &{} + \frac{\mathrm{eta0} - \mathrm{eta\_inf}}{1 + {\left(\exp\left(\mathrm{loglambda}\right)\,x\right)}^{\exp\left(\mathrm{logm}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rheology and Transport; Cross Viscosity` |
| Parameters shown in results | `eta_inf`, `eta0`, `loglambda`, `logm` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_rheology_and_transport_cross_viscosity.py` |

#### 0092. Carreau Viscosity

$\begin{aligned} y ={}& \mathrm{eta\_inf} \\ &{} + \left(\mathrm{eta0} - \mathrm{eta\_inf}\right)\,{\left(1 + {\left(\exp\left(\mathrm{loglambda}\right)\,x\right)}^{2}\right)}^{\frac{n - 1}{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rheology and Transport; Carreau Viscosity` |
| Parameters shown in results | `eta_inf`, `eta0`, `loglambda`, `n` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_rheology_and_transport_carreau_viscosity.py` |

#### 0093. Carreau-Yasuda Viscosity

$\begin{aligned} y ={}& \mathrm{eta\_inf} \\ &{} + \left(\mathrm{eta0} - \mathrm{eta\_inf}\right)\,{\left(1 + {\left(\exp\left(\mathrm{loglambda}\right)\,x\right)}^{\exp\left(\mathrm{loga}\right)}\right)}^{\frac{n - 1}{\exp\left(\mathrm{loga}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rheology and Transport; Carreau-Yasuda Viscosity` |
| Parameters shown in results | `eta_inf`, `eta0`, `loglambda`, `loga`, `n` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_rheology_and_transport_carreau_yasuda.py` |

#### 0094. Sisko Viscosity

$y=\mathrm{eta\_inf} + \exp\left(\mathrm{logk}\right)\,{x}^{n - 1}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Rheology and Transport; Sisko Viscosity` |
| Parameters shown in results | `eta_inf`, `logk`, `n` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_rheology_and_transport_sisko_viscosity.py` |

## Family 12: Smooth Transition and Piecewise

**Identifier:** `smooth_transition_and_piecewise`  
**Classification:** General scientific/engineering family  
**Models:** 8  
**Scope:** Differentiable approximations to hinges, caps, plateaus, V-shapes, and line transitions.

#### 0095. Softplus Growth

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\ln\left(1 + \exp\left(\mathrm{sharp}\,\left(x - \mathrm{x0}\right)\right)\right)}{\mathrm{sharp}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Smooth Transition and Piecewise; Softplus Growth` |
| Parameters shown in results | `base`, `amp`, `sharp`, `x0` |
| Parameter count | 4 |
| Valid input domain | any real x; very large sharp*(x-x0) can overflow |
| Notes | — |
| Python file | `ext_smooth_transition_and_piecewise_softplus_growth.py` |

#### 0096. Smooth Hinge

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{slope1}\,x \\ &{} + \frac{\mathrm{delta}\,\ln\left(1 + \exp\left(\mathrm{sharp}\,\left(x - \mathrm{x0}\right)\right)\right)}{\mathrm{sharp}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Smooth Transition and Piecewise; Smooth Hinge` |
| Parameters shown in results | `base`, `slope1`, `delta`, `sharp`, `x0` |
| Parameter count | 5 |
| Valid input domain | any real x; very large sharp*(x-x0) can overflow |
| Notes | — |
| Python file | `ext_smooth_transition_and_piecewise_smooth_hinge.py` |

#### 0097. Smooth Capped Line

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{slope}\,x \\ &{} - \frac{\mathrm{slope}\,\ln\left(1 + \exp\left(\mathrm{sharp}\,\left(x - \mathrm{xcap}\right)\right)\right)}{\mathrm{sharp}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Smooth Transition and Piecewise; Smooth Capped Line` |
| Parameters shown in results | `base`, `slope`, `sharp`, `xcap` |
| Parameter count | 4 |
| Valid input domain | any real x; very large sharp*(x-xcap) can overflow |
| Notes | — |
| Python file | `ext_smooth_transition_and_piecewise_smooth_capped_line.py` |

#### 0098. Smooth V-Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\sqrt{{\left(x - \mathrm{x0}\right)}^{2} + \exp\left(2\,\mathrm{logs}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Smooth Transition and Piecewise; Smooth V-Shape` |
| Parameters shown in results | `base`, `amp`, `x0`, `logs` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_smooth_transition_and_piecewise_smooth_v_shape.py` |

#### 0099. Two-Step Logistic

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{a1}}{1 + \exp\left(-\left(\frac{4}{\max\left(\left\lvert \mathrm{x2} - \mathrm{x1} \right\rvert, 1e-12\right)}\right)\,\left(x - \mathrm{x1}\right)\right)} \\ &{} + \frac{\mathrm{a2}}{1 + \exp\left(-\left(\frac{4}{\max\left(\left\lvert \mathrm{x2} - \mathrm{x1} \right\rvert, 1e-12\right)}\right)\,\left(x - \mathrm{x2}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Smooth Transition and Piecewise; Two-Step Logistic` |
| Parameters shown in results | `base`, `a1`, `x1`, `a2`, `x2` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_smooth_transition_and_piecewise_two_step_logistic.py` |

#### 0100. Smooth Plateau Window

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{k1}\,\left(x - \mathrm{x1}\right)\right)} - \frac{1}{1 + \exp\left(-\mathrm{k1}\,\left(x - \mathrm{x2}\right)\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Smooth Transition and Piecewise; Smooth Plateau Window` |
| Parameters shown in results | `base`, `amp`, `k1`, `x1`, `x2` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_smooth_transition_and_piecewise_smooth_plateau_window.py` |

#### 0101. Smooth Maximum of Two Lines

$y=0.5\,\left(\mathrm{a1} + \mathrm{b1}\,x + \left(\mathrm{a2} + \mathrm{b2}\,x\right) + \sqrt{{\left(\mathrm{a1} + \mathrm{b1}\,x - \left(\mathrm{a2} + \mathrm{b2}\,x\right)\right)}^{2} + \exp\left(2\,\mathrm{logs}\right)}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Smooth Transition and Piecewise; Smooth Maximum of Two Lines` |
| Parameters shown in results | `a1`, `b1`, `a2`, `b2`, `logs` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_smooth_transition_and_piecewise_smooth_max_two_lines.py` |

#### 0102. Smooth Minimum of Two Lines

$y=0.5\,\left(\mathrm{a1} + \mathrm{b1}\,x + \left(\mathrm{a2} + \mathrm{b2}\,x\right) - \sqrt{{\left(\mathrm{a1} + \mathrm{b1}\,x - \left(\mathrm{a2} + \mathrm{b2}\,x\right)\right)}^{2} + \exp\left(2\,\mathrm{logs}\right)}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Smooth Transition and Piecewise; Smooth Minimum of Two Lines` |
| Parameters shown in results | `a1`, `b1`, `a2`, `b2`, `logs` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_smooth_transition_and_piecewise_smooth_min_two_lines.py` |

## Family 13: Polynomial and Basis Expansions

**Identifier:** `polynomial_and_basis`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Polynomial, Laurent, fractional-polynomial, and mixed basis regressions.

#### 0103. Cubic Polynomial

$y=\mathrm{a0} + \mathrm{a1}\,x + \mathrm{a2}\,{x}^{2} + \mathrm{a3}\,{x}^{3}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Cubic Polynomial` |
| Parameters shown in results | `a0`, `a1`, `a2`, `a3` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_polynomial_and_basis_cubic_polynomial.py` |

#### 0104. Quartic Polynomial

$y=\mathrm{a0} + \mathrm{a1}\,x + \mathrm{a2}\,{x}^{2} + \mathrm{a3}\,{x}^{3} + \mathrm{a4}\,{x}^{4}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Quartic Polynomial` |
| Parameters shown in results | `a0`, `a1`, `a2`, `a3`, `a4` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_polynomial_and_basis_quartic_polynomial.py` |

#### 0105. Quintic Polynomial

$\begin{aligned} y ={}& \mathrm{a1}\,x \\ &{} + \mathrm{a2}\,{x}^{2} \\ &{} + \mathrm{a3}\,{x}^{3} \\ &{} + \mathrm{a4}\,{x}^{4} \\ &{} + \mathrm{a5}\,{x}^{5} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Quintic Polynomial` |
| Parameters shown in results | `a1`, `a2`, `a3`, `a4`, `a5` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_polynomial_and_basis_quintic_polynomial.py` |

#### 0106. Even Quartic Basis

$y=\mathrm{a0} + \mathrm{a2}\,{x}^{2} + \mathrm{a4}\,{x}^{4}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Even Quartic Basis` |
| Parameters shown in results | `a0`, `a2`, `a4` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_polynomial_and_basis_even_quartic.py` |

#### 0107. Odd Quintic Basis

$y=\mathrm{a1}\,x + \mathrm{a3}\,{x}^{3} + \mathrm{a5}\,{x}^{5}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Odd Quintic Basis` |
| Parameters shown in results | `a1`, `a3`, `a5` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_polynomial_and_basis_odd_quintic.py` |

#### 0108. Vertex-Form Quadratic

$y=\mathrm{y0} + \mathrm{a2}\,{\left(x - \mathrm{x0}\right)}^{2}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Vertex-Form Quadratic` |
| Parameters shown in results | `y0`, `a2`, `x0` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_polynomial_and_basis_vertex_quadratic.py` |

#### 0109. Shifted Cubic

$y=\mathrm{y0} + \mathrm{a1}\,\left(x - \mathrm{x0}\right) + \mathrm{a3}\,{\left(x - \mathrm{x0}\right)}^{3}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Shifted Cubic` |
| Parameters shown in results | `y0`, `a1`, `a3`, `x0` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_polynomial_and_basis_shifted_cubic.py` |

#### 0110. Quadratic plus Exponential

$\begin{aligned} y ={}& \mathrm{a0} \\ &{} + \mathrm{a1}\,x \\ &{} + \mathrm{a2}\,{x}^{2} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Quadratic plus Exponential` |
| Parameters shown in results | `a0`, `a1`, `a2`, `amp`, `logk` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_polynomial_and_basis_poly_exponential.py` |

#### 0111. Fractional Polynomial: sqrt(x)

$y=\mathrm{a0} + \mathrm{a05}\,\sqrt{x} + \mathrm{a1}\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Fractional Polynomial: sqrt(x)` |
| Parameters shown in results | `a0`, `a05`, `a1` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_polynomial_and_basis_fractional_sqrt.py` |

#### 0112. Linear plus Reciprocal Basis

$y=\mathrm{a0} + \mathrm{a1}\,x + \frac{\mathrm{a2}}{1 + \exp\left(\mathrm{logb}\right)\,x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Linear plus Reciprocal Basis` |
| Parameters shown in results | `a0`, `a1`, `a2`, `logb` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_polynomial_and_basis_linear_rational_basis.py` |

#### 0113. Quadratic in log(x)

$y=\mathrm{a0} + \mathrm{a1}\,\ln\left(x\right) + \mathrm{a2}\,{\ln\left(x\right)}^{2}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Quadratic in log(x)` |
| Parameters shown in results | `a0`, `a1`, `a2` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_polynomial_and_basis_log_quadratic_basis.py` |

#### 0114. Second-Order Laurent Polynomial

$y=\mathrm{a0} + \mathrm{a1}\,x + \frac{\mathrm{ainv1}}{x} + \frac{\mathrm{ainv2}}{{x}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Polynomial and Basis Expansions; Second-Order Laurent Polynomial` |
| Parameters shown in results | `a0`, `a1`, `ainv1`, `ainv2` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_polynomial_and_basis_laurent_second_order.py` |

## Family 14: Inverse and Reciprocal

**Identifier:** `inverse_and_reciprocal`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Shifted reciprocal, inverse-power, and reciprocal-hybrid models.

#### 0115. Shifted Reciprocal

$y=\mathrm{base} + \frac{\mathrm{amp}}{x + \exp\left(\mathrm{logshift}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Shifted Reciprocal` |
| Parameters shown in results | `base`, `amp`, `logshift` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_inverse_and_reciprocal_shifted_reciprocal.py` |

#### 0116. Reciprocal Square

$y=\mathrm{base} + \frac{\mathrm{amp}}{{\left(x + \exp\left(\mathrm{logshift}\right)\right)}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Reciprocal Square` |
| Parameters shown in results | `base`, `amp`, `logshift` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_inverse_and_reciprocal_reciprocal_square.py` |

#### 0117. Reciprocal Square Root

$y=\mathrm{base} + \frac{\mathrm{amp}}{\sqrt{x + \exp\left(\mathrm{logshift}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Reciprocal Square Root` |
| Parameters shown in results | `base`, `amp`, `logshift` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_inverse_and_reciprocal_reciprocal_sqrt.py` |

#### 0118. Shifted Inverse Power

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(x + \exp\left(\mathrm{logshift}\right)\right)}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Shifted Inverse Power` |
| Parameters shown in results | `base`, `amp`, `logshift`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_inverse_and_reciprocal_inverse_power.py` |

#### 0119. Double Shifted Reciprocal

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{a}{x + \exp\left(\mathrm{logshift1}\right)} \\ &{} + \frac{b}{x + \exp\left(\mathrm{logshift1}\right) + \exp\left(\mathrm{logdelta}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Double Shifted Reciprocal` |
| Parameters shown in results | `base`, `a`, `logshift1`, `b`, `logdelta` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | The second reciprocal shift exceeds the first. |
| Python file | `ext_inverse_and_reciprocal_double_reciprocal.py` |

#### 0120. Inverse-Argument Exponential

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-\exp\left(\mathrm{logk}\right)}{x + \exp\left(\mathrm{logshift}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Inverse-Argument Exponential` |
| Parameters shown in results | `base`, `amp`, `logk`, `logshift` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_inverse_and_reciprocal_inverse_argument_exponential.py` |

#### 0121. Inverse Logistic Saturation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \frac{\exp\left(\mathrm{logk}\right)}{x + \exp\left(\mathrm{logshift}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Inverse Logistic Saturation` |
| Parameters shown in results | `base`, `amp`, `logk`, `logshift` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_inverse_and_reciprocal_inverse_logistic.py` |

#### 0122. Reciprocal Hyperbola Rise

$y=\mathrm{base} + \frac{\mathrm{amp}\,x}{x + \exp\left(\mathrm{logk}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Reciprocal Hyperbola Rise` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_inverse_and_reciprocal_reciprocal_hyperbola.py` |

#### 0123. Inverse Quadratic Denominator

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \exp\left(\mathrm{logb}\right)\,x + \exp\left(\mathrm{logc}\right)\,{x}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Inverse Quadratic Denominator` |
| Parameters shown in results | `base`, `amp`, `logb`, `logc` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_inverse_and_reciprocal_inverse_quadratic_denominator.py` |

#### 0124. Signed Reciprocal Transition

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(x - \mathrm{x0}\right)}{1 + \exp\left(\mathrm{logb}\right)\,\left\lvert x - \mathrm{x0} \right\rvert} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Signed Reciprocal Transition` |
| Parameters shown in results | `base`, `amp`, `x0`, `logb` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_inverse_and_reciprocal_signed_reciprocal_transition.py` |

#### 0125. Inverse Logarithm

$y=\mathrm{base} + \frac{\mathrm{amp}}{\ln\left(x + \exp\left(\mathrm{logshift}\right)\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Inverse Logarithm` |
| Parameters shown in results | `base`, `amp`, `logshift` |
| Parameter count | 3 |
| Valid input domain | x + shift > 1 |
| Notes | — |
| Python file | `ext_inverse_and_reciprocal_inverse_logarithm.py` |

#### 0126. Reciprocal Hyperbolic Sine

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\sinh\left(\exp\left(\mathrm{logk}\right)\,\left(x + \exp\left(\mathrm{logshift}\right)\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Inverse and Reciprocal; Reciprocal Hyperbolic Sine` |
| Parameters shown in results | `base`, `amp`, `logk`, `logshift` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_inverse_and_reciprocal_reciprocal_sinh.py` |

## Family 15: Saturation and Hyperbolic

**Identifier:** `saturation_and_hyperbolic`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Finite-capacity, hyperbolic, algebraic, and asymptotic saturation models.

#### 0127. Michaelis-Menten with Offset

$y=\mathrm{base} + \frac{\mathrm{amp}\,x}{\exp\left(\mathrm{logk}\right) + x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Michaelis-Menten with Offset` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_saturation_and_hyperbolic_michaelis_menten_offset.py` |

#### 0128. Exponential Saturation

$y=\mathrm{base} + \mathrm{amp}\,\left(1 - \exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Exponential Saturation` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_saturation_and_hyperbolic_exponential_saturation.py` |

#### 0129. Hill Saturation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{x}^{\exp\left(\mathrm{logn}\right)}}{{\exp\left(\mathrm{logk}\right)}^{\exp\left(\mathrm{logn}\right)} + {x}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Hill Saturation` |
| Parameters shown in results | `base`, `amp`, `logk`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_saturation_and_hyperbolic_hill_saturation.py` |

#### 0130. Arctangent Saturation

$y=\mathrm{base} + \mathrm{amp}\,\frac{2}{\pi}\,\arctan\left(\exp\left(\mathrm{logk}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Arctangent Saturation` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_saturation_and_hyperbolic_arctangent_saturation.py` |

#### 0131. Hyperbolic-Tangent Saturation

$y=\mathrm{base} + \mathrm{amp}\,\tanh\left(\exp\left(\mathrm{logk}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Hyperbolic-Tangent Saturation` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_saturation_and_hyperbolic_tanh_saturation.py` |

#### 0132. Algebraic Saturation

$y=\mathrm{base} + \frac{\mathrm{amp}\,x}{\sqrt{{\exp\left(\mathrm{logk}\right)}^{2} + {x}^{2}}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Algebraic Saturation` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_saturation_and_hyperbolic_algebraic_saturation.py` |

#### 0133. Quadratic Saturation

$y=\mathrm{base} + \frac{\mathrm{amp}\,{x}^{2}}{{\exp\left(\mathrm{logk}\right)}^{2} + {x}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Quadratic Saturation` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_saturation_and_hyperbolic_quadratic_saturation.py` |

#### 0134. Logarithmic Response

$y=\mathrm{base} + \mathrm{amp}\,\ln\left(1 + \frac{x}{\exp\left(\mathrm{logk}\right)}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Logarithmic Response` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_saturation_and_hyperbolic_logarithmic_response.py` |

#### 0135. Langmuir Saturation with Drift

$y=\mathrm{base} + \frac{\mathrm{amp}\,x}{\exp\left(\mathrm{logk}\right) + x} + \mathrm{drift}\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Langmuir Saturation with Drift` |
| Parameters shown in results | `base`, `amp`, `logk`, `drift` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_saturation_and_hyperbolic_langmuir_drift.py` |

#### 0136. Dual-Site Saturation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp1}\,x}{\exp\left(\mathrm{logk1}\right) + x} \\ &{} + \frac{\mathrm{amp2}\,x}{\exp\left(\mathrm{logk1}\right) + \exp\left(\mathrm{logdelta}\right) + x} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Dual-Site Saturation` |
| Parameters shown in results | `base`, `amp1`, `logk1`, `amp2`, `logdelta` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | The second half-saturation scale exceeds the first. |
| Python file | `ext_saturation_and_hyperbolic_dual_site_saturation.py` |

#### 0137. Generalized Asymptotic Saturation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(1 + \frac{x}{\exp\left(\mathrm{logk}\right)}\right)}^{-\exp\left(\mathrm{logn}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Generalized Asymptotic Saturation` |
| Parameters shown in results | `base`, `amp`, `logk`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_saturation_and_hyperbolic_generalized_asymptotic.py` |

#### 0138. Gompertz Saturation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Saturation and Hyperbolic; Gompertz Saturation` |
| Parameters shown in results | `base`, `amp`, `logk`, `x0` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_saturation_and_hyperbolic_gompertz_saturation.py` |

## Family 16: Probability CDF and Survival

**Identifier:** `probability_cdf_and_survival`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Scaled cumulative-distribution and survival curves for common probability families.

#### 0139. Normal CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(1 + \mathrm{erf}\left(\frac{x - \mathrm{mu}}{\sqrt{2}\,\exp\left(\mathrm{logsigma}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Normal CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_normal_cdf.py` |

#### 0140. Normal Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\mathrm{erfc}\left(\frac{x - \mathrm{mu}}{\sqrt{2}\,\exp\left(\mathrm{logsigma}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Normal Survival` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_normal_survival.py` |

#### 0141. Logistic CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \exp\left(\frac{-\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Logistic CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_logistic_cdf.py` |

#### 0142. Logistic Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \exp\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Logistic Survival` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_logistic_survival.py` |

#### 0143. Weibull CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Weibull CDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_weibull_cdf.py` |

#### 0144. Weibull Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Weibull Survival` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_weibull_survival.py` |

#### 0145. Lognormal CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(1 + \mathrm{erf}\left(\frac{\ln\left(x\right) - \mathrm{logmu}}{\sqrt{2}\,\exp\left(\mathrm{logsigma}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Lognormal CDF` |
| Parameters shown in results | `base`, `amp`, `logmu`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_lognormal_cdf.py` |

#### 0146. Lognormal Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\mathrm{erfc}\left(\frac{\ln\left(x\right) - \mathrm{logmu}}{\sqrt{2}\,\exp\left(\mathrm{logsigma}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Lognormal Survival` |
| Parameters shown in results | `base`, `amp`, `logmu`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_lognormal_survival.py` |

#### 0147. Gumbel CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\frac{-\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logbeta}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Gumbel CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logbeta` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_gumbel_cdf.py` |

#### 0148. Log-Logistic CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{\exp\left(\mathrm{logscale}\right)}{x}\right)}^{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Log-Logistic CDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_loglogistic_cdf.py` |

#### 0149. Burr XII CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logc}\right)}\right)}^{-\exp\left(\mathrm{logk}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Burr XII CDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logc`, `logk` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_burr_xii_cdf.py` |

#### 0150. Cauchy CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(0.5 + \frac{\arctan\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{loggamma}\right)}\right)}{\pi}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Probability CDF and Survival; Cauchy CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `loggamma` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_probability_cdf_and_survival_cauchy_cdf.py` |

## Family 17: Extreme Value and Heavy Tail

**Identifier:** `extreme_value_and_heavy_tail`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Power-law, generalized Pareto, Burr, Student-type, and tempered heavy-tail responses.

#### 0151. Pareto-Like Decay

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logalpha}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Pareto-Like Decay` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logalpha` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_pareto_like_decay.py` |

#### 0152. Threshold Pareto Decay

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \frac{\max\left(x - \mathrm{x0}, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logalpha}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Threshold Pareto Decay` |
| Parameters shown in results | `base`, `amp`, `x0`, `logscale`, `logalpha` |
| Parameter count | 5 |
| Valid input domain | x >= x0 |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_threshold_pareto.py` |

#### 0153. Generalized Pareto Tail

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \frac{\exp\left(\mathrm{logxi}\right)\,x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Generalized Pareto Tail` |
| Parameters shown in results | `base`, `amp`, `logxi`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_generalized_pareto.py` |

#### 0154. Burr XII Tail

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logc}\right)}\right)}^{-\exp\left(\mathrm{logk}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Burr XII Tail` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logc`, `logk` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_burr_tail.py` |

#### 0155. Student-Type Heavy Tail

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \frac{{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}}{\exp\left(\mathrm{lognu}\right)}\right)}^{\frac{-\left(\exp\left(\mathrm{lognu}\right) + 1\right)}{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Student-Type Heavy Tail` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `lognu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_student_kernel.py` |

#### 0156. Cauchy Heavy Tail

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{loggamma}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Cauchy Heavy Tail` |
| Parameters shown in results | `base`, `amp`, `mu`, `loggamma` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_cauchy_tail.py` |

#### 0157. Stretched Power Tail

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logp}\right)}\right)}^{\exp\left(\mathrm{logq}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Stretched Power Tail` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logp`, `logq` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_stretched_power_tail.py` |

#### 0158. Inverse-Gaussian-Type Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{loga}\right)\,x - \frac{\exp\left(\mathrm{logb}\right)}{x}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Inverse-Gaussian-Type Kernel` |
| Parameters shown in results | `base`, `amp`, `loga`, `logb` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_inverse_gaussian_kernel.py` |

#### 0159. Generalized Lognormal Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{\ln\left(x\right) - \mathrm{logmu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{{x}^{\exp\left(\mathrm{logp}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Generalized Lognormal Kernel` |
| Parameters shown in results | `base`, `amp`, `logmu`, `logsigma`, `logp` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_lognormal_kernel.py` |

#### 0160. Exponential-Power Tail

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logp}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Exponential-Power Tail` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logp` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_exponential_power_tail.py` |

#### 0161. Hyperbolic-Secant Tail

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\cosh\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Hyperbolic-Secant Tail` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_sech_tail.py` |

#### 0162. Tempered Pareto Tail

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logalpha}\right)}\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Extreme Value and Heavy Tail; Tempered Pareto Tail` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logalpha`, `logk` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_extreme_value_and_heavy_tail_tempered_pareto.py` |

## Family 18: Diffusion and Transport Profiles

**Identifier:** `diffusion_and_transport_profiles`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Error-function fronts, diffusion kernels, release profiles, and advective attenuation curves.

#### 0163. Error-Function Front

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(1 + \mathrm{erf}\left(\frac{x - \mathrm{x0}}{\exp\left(\mathrm{logwidth}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Error-Function Front` |
| Parameters shown in results | `base`, `amp`, `x0`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_diffusion_and_transport_profiles_erf_front.py` |

#### 0164. Complementary Error-Function Front

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\mathrm{erfc}\left(\frac{x - \mathrm{x0}}{\exp\left(\mathrm{logwidth}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Complementary Error-Function Front` |
| Parameters shown in results | `base`, `amp`, `x0`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_diffusion_and_transport_profiles_erfc_front.py` |

#### 0165. Gaussian Diffusion Pulse

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left(\frac{x - \mathrm{x0}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Gaussian Diffusion Pulse` |
| Parameters shown in results | `base`, `amp`, `x0`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_diffusion_and_transport_profiles_diffusion_gaussian.py` |

#### 0166. Advective Gaussian Pulse

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\sqrt{x + \exp\left(-18\right)}}\,\exp\left(\frac{-\left({\left(\mathrm{distance} - \mathrm{speed}\,x\right)}^{2}\right)}{4\,\exp\left(\mathrm{logdiff}\right)\,\left(x + \exp\left(-18\right)\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Advective Gaussian Pulse` |
| Parameters shown in results | `base`, `amp`, `distance`, `speed`, `logdiff` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_diffusion_and_transport_profiles_advective_gaussian.py` |

#### 0167. Diffusion Breakthrough

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\mathrm{erfc}\left(\frac{\mathrm{distance}}{2\,\sqrt{\exp\left(\mathrm{logdiff}\right)\,\left(x + \exp\left(\mathrm{logt0}\right)\right)}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Diffusion Breakthrough` |
| Parameters shown in results | `base`, `amp`, `distance`, `logdiff`, `logt0` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_diffusion_and_transport_profiles_diffusion_breakthrough.py` |

#### 0168. Inverse-Square-Root Transport Decay

$y=\mathrm{base} + \frac{\mathrm{amp}}{\sqrt{x + \exp\left(\mathrm{logt0}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Inverse-Square-Root Transport Decay` |
| Parameters shown in results | `base`, `amp`, `logt0` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_diffusion_and_transport_profiles_inverse_sqrt_transport.py` |

#### 0169. Heat-Kernel Time Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\sqrt{x + \exp\left(\mathrm{logt0}\right)}}\,\exp\left(\frac{-\left({\mathrm{distance}}^{2}\right)}{4\,\exp\left(\mathrm{logdiff}\right)\,\left(x + \exp\left(\mathrm{logt0}\right)\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Heat-Kernel Time Profile` |
| Parameters shown in results | `base`, `amp`, `logt0`, `distance`, `logdiff` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_diffusion_and_transport_profiles_heat_kernel_time.py` |

#### 0170. Anomalous Diffusion Algebraic Decay

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logp}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Anomalous Diffusion Algebraic Decay` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logp` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_diffusion_and_transport_profiles_stretched_diffusion.py` |

#### 0171. Convective-Dispersive Front

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\mathrm{erfc}\left(\frac{\mathrm{distance} - \mathrm{speed}\,x}{2\,\sqrt{\exp\left(\mathrm{logdiff}\right)\,\left(x + \exp\left(-18\right)\right)}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Convective-Dispersive Front` |
| Parameters shown in results | `base`, `amp`, `distance`, `speed`, `logdiff` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_diffusion_and_transport_profiles_convective_front.py` |

#### 0172. Gaussian Plume Cross-Section

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Gaussian Plume Cross-Section` |
| Parameters shown in results | `base`, `amp`, `center`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_diffusion_and_transport_profiles_plume_profile.py` |

#### 0173. Advection with Dilution and Decay

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)}{\sqrt{1 + \frac{x}{\exp\left(\mathrm{logtau}\right)}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Advection with Dilution and Decay` |
| Parameters shown in results | `base`, `amp`, `logk`, `logtau` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_diffusion_and_transport_profiles_advection_decay.py` |

#### 0174. Fickian Release Surrogate

$y=\mathrm{base} + \frac{\mathrm{amp}\,\sqrt{x}}{\sqrt{x} + \sqrt{\exp\left(\mathrm{logtau}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Diffusion and Transport Profiles; Fickian Release Surrogate` |
| Parameters shown in results | `base`, `amp`, `logtau` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_diffusion_and_transport_profiles_fickian_release.py` |

## Family 19: Population and Ecological

**Identifier:** `population_and_ecological`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Resource-response, density dependence, recruitment, and population growth models.

#### 0175. Monod Resource Response

$y=\mathrm{base} + \frac{\mathrm{amp}\,x}{\exp\left(\mathrm{logk}\right) + x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Monod Resource Response` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_population_and_ecological_monod_response.py` |

#### 0176. Haldane Substrate Inhibition

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,x}{\exp\left(\mathrm{logk}\right) + x + \frac{{x}^{2}}{\exp\left(\mathrm{logki}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Haldane Substrate Inhibition` |
| Parameters shown in results | `base`, `amp`, `logk`, `logki` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_population_and_ecological_haldane_response.py` |

#### 0177. Holling Type II

$y=\mathrm{base} + \frac{\mathrm{attack}\,x}{1 + \mathrm{attack}\,\mathrm{handling}\,x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Holling Type II` |
| Parameters shown in results | `base`, `attack`, `handling` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_population_and_ecological_holling_type_ii.py` |

#### 0178. Holling Type III

$y=\mathrm{base} + \frac{\mathrm{attack}\,{x}^{2}}{1 + \mathrm{attack}\,\mathrm{handling}\,{x}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Holling Type III` |
| Parameters shown in results | `base`, `attack`, `handling` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_population_and_ecological_holling_type_iii.py` |

#### 0179. Generalized Ivlev Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\left({\left(\exp\left(\mathrm{logk}\right)\,x\right)}^{\exp\left(\mathrm{logp}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Generalized Ivlev Response` |
| Parameters shown in results | `base`, `amp`, `logk`, `logp` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_population_and_ecological_ivlev_response.py` |

#### 0180. Ricker Recruitment

$y=\mathrm{base} + \mathrm{alpha}\,x\,\exp\left(-\exp\left(\mathrm{logbeta}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Ricker Recruitment` |
| Parameters shown in results | `base`, `alpha`, `logbeta` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_population_and_ecological_ricker_recruitment.py` |

#### 0181. Beverton-Holt Recruitment

$y=\mathrm{base} + \frac{\mathrm{alpha}\,x}{1 + \frac{x}{\exp\left(\mathrm{logk}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Beverton-Holt Recruitment` |
| Parameters shown in results | `base`, `alpha`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_population_and_ecological_beverton_holt.py` |

#### 0182. Hassell Density Dependence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{alpha}\,x}{{\left(1 + \frac{x}{\exp\left(\mathrm{logk}\right)}\right)}^{\exp\left(\mathrm{logb}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Hassell Density Dependence` |
| Parameters shown in results | `base`, `alpha`, `logk`, `logb` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_population_and_ecological_hassell_model.py` |

#### 0183. Shepherd Recruitment

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{alpha}\,x}{1 + {\left(\frac{x}{\exp\left(\mathrm{logk}\right)}\right)}^{\exp\left(\mathrm{logb}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Shepherd Recruitment` |
| Parameters shown in results | `base`, `alpha`, `logk`, `logb` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_population_and_ecological_shepherd_model.py` |

#### 0184. Theta-Logistic Growth Rate

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{rate}\,x\,\left(1 - {\left(\frac{x}{\exp\left(\mathrm{logk}\right)}\right)}^{\exp\left(\mathrm{logtheta}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Theta-Logistic Growth Rate` |
| Parameters shown in results | `base`, `rate`, `logk`, `logtheta` |
| Parameter count | 4 |
| Valid input domain | 0 <= x <= K |
| Notes | — |
| Python file | `ext_population_and_ecological_theta_logistic_growth.py` |

#### 0185. Logistic Population Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \exp\left(\mathrm{loga}\right)\,\exp\left(-\exp\left(\mathrm{logr}\right)\,x\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Logistic Population Curve` |
| Parameters shown in results | `base`, `amp`, `loga`, `logr` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_population_and_ecological_logistic_population.py` |

#### 0186. Gompertz Population Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{loga}\right)\,\exp\left(-\exp\left(\mathrm{logr}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Population and Ecological; Gompertz Population Curve` |
| Parameters shown in results | `base`, `amp`, `loga`, `logr` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_population_and_ecological_gompertz_population.py` |

## Family 20: Enzyme and Binding Kinetics

**Identifier:** `enzyme_and_binding_kinetics`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Enzyme-rate, inhibition, cooperative binding, and receptor occupancy models.

#### 0187. Michaelis-Menten Rate

$y=\mathrm{base} + \frac{\mathrm{vmax}\,x}{\exp\left(\mathrm{logkm}\right) + x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; Michaelis-Menten Rate` |
| Parameters shown in results | `base`, `vmax`, `logkm` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_enzyme_and_binding_kinetics_michaelis_menten.py` |

#### 0188. Hill Activation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{vmax}\,{x}^{\exp\left(\mathrm{logn}\right)}}{{\exp\left(\mathrm{logk}\right)}^{\exp\left(\mathrm{logn}\right)} + {x}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; Hill Activation` |
| Parameters shown in results | `base`, `vmax`, `logk`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_enzyme_and_binding_kinetics_hill_activation.py` |

#### 0189. Hill Inhibition

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{vmax}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logki}\right)}\right)}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; Hill Inhibition` |
| Parameters shown in results | `base`, `vmax`, `logki`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_enzyme_and_binding_kinetics_hill_inhibition.py` |

#### 0190. Substrate Inhibition

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{vmax}\,x}{\exp\left(\mathrm{logkm}\right) + x + \frac{{x}^{2}}{\exp\left(\mathrm{logki}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; Substrate Inhibition` |
| Parameters shown in results | `base`, `vmax`, `logkm`, `logki` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_enzyme_and_binding_kinetics_substrate_inhibition.py` |

#### 0191. Sigmoidal Substrate with Activation Drift

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{vmax}\,{x}^{\exp\left(\mathrm{logn}\right)}}{{\exp\left(\mathrm{logk}\right)}^{\exp\left(\mathrm{logn}\right)} + {x}^{\exp\left(\mathrm{logn}\right)}}\,\left(1 + \mathrm{activation}\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; Sigmoidal Substrate with Activation Drift` |
| Parameters shown in results | `base`, `vmax`, `logk`, `logn`, `activation` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_enzyme_and_binding_kinetics_sigmoidal_substrate.py` |

#### 0192. Activation-Inhibition Bell

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\frac{\mathrm{vmax}\,x}{\exp\left(\mathrm{logkm}\right) + x}}{1 + \frac{x}{\exp\left(\mathrm{logki}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; Activation-Inhibition Bell` |
| Parameters shown in results | `base`, `vmax`, `logkm`, `logki` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_enzyme_and_binding_kinetics_activation_inhibition_bell.py` |

#### 0193. Competitive Inhibitor Response

$y=\mathrm{base} + \frac{\mathrm{v0}}{1 + \frac{x}{\exp\left(\mathrm{logki}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; Competitive Inhibitor Response` |
| Parameters shown in results | `base`, `v0`, `logki` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_enzyme_and_binding_kinetics_competitive_inhibitor_curve.py` |

#### 0194. Mixed Inhibitor Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{v0}}{\left(1 + \frac{x}{\exp\left(\mathrm{logki}\right)}\right)\,\left(1 + \frac{x}{\exp\left(\mathrm{logkiu}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; Mixed Inhibitor Response` |
| Parameters shown in results | `base`, `v0`, `logki`, `logkiu` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_enzyme_and_binding_kinetics_mixed_inhibitor_curve.py` |

#### 0195. One-Site Binding plus Nonspecific

$y=\mathrm{base} + \frac{\mathrm{bmax}\,x}{\exp\left(\mathrm{logkd}\right) + x} + \mathrm{nonspecific}\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; One-Site Binding plus Nonspecific` |
| Parameters shown in results | `base`, `bmax`, `logkd`, `nonspecific` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_enzyme_and_binding_kinetics_one_site_binding.py` |

#### 0196. Two-Site Binding

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{bmax1}\,x}{\exp\left(\mathrm{logkd1}\right) + x} \\ &{} + \frac{\mathrm{bmax2}\,x}{\exp\left(\mathrm{logkd1}\right) + \exp\left(\mathrm{logdelta}\right) + x} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; Two-Site Binding` |
| Parameters shown in results | `base`, `bmax1`, `logkd1`, `bmax2`, `logdelta` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | The second dissociation scale exceeds the first. |
| Python file | `ext_enzyme_and_binding_kinetics_two_site_binding.py` |

#### 0197. MWC-Type Cooperative Binding

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{logk}\right)}\right)}^{\exp\left(\mathrm{logn}\right)}}{\exp\left(\mathrm{logl}\right)\,{\left(1 + \frac{x}{\exp\left(\mathrm{logk}\right)}\right)}^{\exp\left(\mathrm{logn}\right)} + {\left(1 + \frac{x}{\exp\left(\mathrm{logk}\right)}\right)}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; MWC-Type Cooperative Binding` |
| Parameters shown in results | `base`, `amp`, `logk`, `logn`, `logl` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_enzyme_and_binding_kinetics_mwc_binding.py` |

#### 0198. Cooperative Bell-Shaped Rate

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{x}^{\exp\left(\mathrm{logn}\right)}}{{\exp\left(\mathrm{logk}\right)}^{\exp\left(\mathrm{logn}\right)} + {x}^{\exp\left(\mathrm{logn}\right)}}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logki}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Enzyme and Binding Kinetics; Cooperative Bell-Shaped Rate` |
| Parameters shown in results | `base`, `amp`, `logn`, `logk`, `logki` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_enzyme_and_binding_kinetics_cooperative_bell_rate.py` |

## Family 21: Reliability and Fatigue

**Identifier:** `reliability_and_fatigue`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Survival, hazard, fatigue-life, crack-growth, and cumulative-damage regressions.

#### 0199. Weibull Reliability

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logeta}\right)}\right)}^{\exp\left(\mathrm{logbeta}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Weibull Reliability` |
| Parameters shown in results | `base`, `amp`, `logeta`, `logbeta` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_weibull_survival_reliability.py` |

#### 0200. Weibull Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{\exp\left(\mathrm{logbeta}\right)}{\exp\left(\mathrm{logeta}\right)}\,{\left(\frac{x}{\exp\left(\mathrm{logeta}\right)}\right)}^{\exp\left(\mathrm{logbeta}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Weibull Hazard` |
| Parameters shown in results | `base`, `amp`, `logeta`, `logbeta` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_weibull_hazard.py` |

#### 0201. Gompertz Reliability

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-\exp\left(\mathrm{loga}\right)\,\left(\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) - 1\right)}{\exp\left(\mathrm{logb}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Gompertz Reliability` |
| Parameters shown in results | `base`, `amp`, `loga`, `logb` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_gompertz_reliability.py` |

#### 0202. Gompertz Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\mathrm{loga}\right)\,\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Gompertz Hazard` |
| Parameters shown in results | `base`, `amp`, `loga`, `logb` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_gompertz_hazard.py` |

#### 0203. Shifted Lognormal Reliability

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\mathrm{erfc}\left(\frac{\ln\left(x + \exp\left(\mathrm{logshift}\right)\right) - \mathrm{logmu}}{\sqrt{2}\,\exp\left(\mathrm{logsigma}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Shifted Lognormal Reliability` |
| Parameters shown in results | `base`, `amp`, `logshift`, `logmu`, `logsigma` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_lognormal_reliability.py` |

#### 0204. Bathtub Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{early}}{x + \exp\left(\mathrm{logshift}\right)} \\ &{} + \mathrm{wear}\,{x}^{\exp\left(\mathrm{logp}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Bathtub Hazard` |
| Parameters shown in results | `base`, `early`, `logshift`, `wear`, `logp` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_bathtub_hazard.py` |

#### 0205. Basquin Fatigue Law

$y=\mathrm{base} + \mathrm{amp}\,{x}^{-\exp\left(\mathrm{logb}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Basquin Fatigue Law` |
| Parameters shown in results | `base`, `amp`, `logb` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_basquin_fatigue.py` |

#### 0206. Coffin-Manson Composite

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{elastic}\,{x}^{-\exp\left(\mathrm{logb}\right)} \\ &{} + \mathrm{plastic}\,{x}^{-\exp\left(\mathrm{logc}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Coffin-Manson Composite` |
| Parameters shown in results | `base`, `elastic`, `logb`, `plastic`, `logc` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_coffin_manson.py` |

#### 0207. Paris Crack-Growth Law

$y=\mathrm{base} + \mathrm{coeff}\,{x}^{\exp\left(\mathrm{logm}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Paris Crack-Growth Law` |
| Parameters shown in results | `base`, `coeff`, `logm` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_paris_law.py` |

#### 0208. Crack-Growth Saturation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 - \exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)\right)}^{\exp\left(\mathrm{logn}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Crack-Growth Saturation` |
| Parameters shown in results | `base`, `amp`, `logk`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_crack_saturation.py` |

#### 0209. Nonlinear Damage Accumulation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{loglife}\right)}\right)}^{\exp\left(\mathrm{logp}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Nonlinear Damage Accumulation` |
| Parameters shown in results | `base`, `amp`, `loglife`, `logp` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_nonlinear_damage.py` |

#### 0210. Smooth Fatigue Knee

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logknee}\right)}\right)}^{\exp\left(\mathrm{logp}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Reliability and Fatigue; Smooth Fatigue Knee` |
| Parameters shown in results | `base`, `amp`, `logknee`, `logp` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_reliability_and_fatigue_smooth_fatigue_knee.py` |

## Family 22: Geotechnical and Hydraulic

**Identifier:** `geotechnical_and_hydraulic`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Hydraulic rating, infiltration, soil retention, conductivity, threshold transport, and attenuation models.

#### 0211. Manning-Type Rating Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{coeff}\,{\max\left(x - \mathrm{stage0}, 0\right)}^{\exp\left(\mathrm{logpower}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; Manning-Type Rating Curve` |
| Parameters shown in results | `base`, `coeff`, `stage0`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= stage0 |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_manning_rating_curve.py` |

#### 0212. Offset Power Rating Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{coeff}\,{\max\left(x - \mathrm{offset}, 0\right)}^{\exp\left(\mathrm{logpower}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; Offset Power Rating Curve` |
| Parameters shown in results | `base`, `coeff`, `offset`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= offset |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_offset_rating_curve.py` |

#### 0213. Horton Infiltration

$y=\mathrm{fc} + \left(\mathrm{f0} - \mathrm{fc}\right)\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; Horton Infiltration` |
| Parameters shown in results | `fc`, `f0`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_horton_infiltration.py` |

#### 0214. Philip Infiltration Rate

$y=\mathrm{steady} + \frac{\mathrm{sorptivity}}{2\,\sqrt{x + \exp\left(\mathrm{logt0}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; Philip Infiltration Rate` |
| Parameters shown in results | `steady`, `sorptivity`, `logt0` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_philip_infiltration_rate.py` |

#### 0215. Green-Ampt Infiltration Surrogate

$y=\mathrm{steady} + \frac{\mathrm{capillary}}{x + \exp\left(\mathrm{logt0}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; Green-Ampt Infiltration Surrogate` |
| Parameters shown in results | `steady`, `capillary`, `logt0` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_green_ampt_surrogate.py` |

#### 0216. van Genuchten Retention

$\begin{aligned} y ={}& \mathrm{theta\_r} \\ &{} + \frac{\mathrm{theta\_s} - \mathrm{theta\_r}}{{\left(1 + {\left(\exp\left(\mathrm{logalpha}\right)\,x\right)}^{\exp\left(\mathrm{logn}\right)}\right)}^{\exp\left(\mathrm{logm}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; van Genuchten Retention` |
| Parameters shown in results | `theta_r`, `theta_s`, `logalpha`, `logn`, `logm` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_van_genuchten_retention.py` |

#### 0217. Brooks-Corey Retention

$\begin{aligned} y ={}& \mathrm{theta\_r} \\ &{} + \left(\mathrm{theta\_s} - \mathrm{theta\_r}\right)\,{\left(1 + \frac{x}{\exp\left(\mathrm{logpsi}\right)}\right)}^{-\exp\left(\mathrm{loglambda}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; Brooks-Corey Retention` |
| Parameters shown in results | `theta_r`, `theta_s`, `logpsi`, `loglambda` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_brooks_corey_retention.py` |

#### 0218. Gardner Conductivity

$y=\mathrm{base} + \mathrm{ks}\,\exp\left(-\exp\left(\mathrm{logalpha}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; Gardner Conductivity` |
| Parameters shown in results | `base`, `ks`, `logalpha` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_gardner_conductivity.py` |

#### 0219. Mualem Conductivity Surrogate

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{ks}}{{\left(1 + {\left(\exp\left(\mathrm{logalpha}\right)\,x\right)}^{\exp\left(\mathrm{logn}\right)}\right)}^{\exp\left(\mathrm{logp}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; Mualem Conductivity Surrogate` |
| Parameters shown in results | `base`, `ks`, `logalpha`, `logn`, `logp` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_mualem_surrogate.py` |

#### 0220. Threshold Sediment Transport

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{coeff}\,{\max\left(x - \mathrm{critical}, 0\right)}^{\exp\left(\mathrm{logpower}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; Threshold Sediment Transport` |
| Parameters shown in results | `base`, `coeff`, `critical`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= critical |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_threshold_sediment_transport.py` |

#### 0221. Exponential Wave Attenuation

$y=\mathrm{base} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; Exponential Wave Attenuation` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_wave_attenuation.py` |

#### 0222. Hydraulic Resistance Transition

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{coeff}\,{x}^{\exp\left(\mathrm{logpower}\right)}}{1 + \exp\left(\mathrm{logc}\right)\,x} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Geotechnical and Hydraulic; Hydraulic Resistance Transition` |
| Parameters shown in results | `base`, `coeff`, `logpower`, `logc` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_geotechnical_and_hydraulic_hydraulic_resistance.py` |

## Family 23: Thermal and Reaction Engineering

**Identifier:** `thermal_and_reaction_engineering`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Temperature dependence, vapor pressure, heat transfer, shift factors, and reaction conversion models.

#### 0223. Arrhenius with Offset

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{preexp}\,\exp\left(\frac{-\mathrm{activation}}{x + \exp\left(\mathrm{logshift}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; Arrhenius with Offset` |
| Parameters shown in results | `base`, `preexp`, `activation`, `logshift` |
| Parameter count | 4 |
| Valid input domain | x + shift > 0 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_arrhenius_offset.py` |

#### 0224. Modified Arrhenius

$y=\mathrm{base} + \mathrm{preexp}\,{x}^{\mathrm{power}}\,\exp\left(\frac{-\mathrm{activation}}{x}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; Modified Arrhenius` |
| Parameters shown in results | `base`, `preexp`, `power`, `activation` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_modified_arrhenius.py` |

#### 0225. Antoine-Type Vapor Pressure

$y=\mathrm{base} + \exp\left(\mathrm{acoef} - \frac{\mathrm{bcoef}}{x + \mathrm{ccoef}}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; Antoine-Type Vapor Pressure` |
| Parameters shown in results | `base`, `acoef`, `bcoef`, `ccoef` |
| Parameter count | 4 |
| Valid input domain | x + ccoef > 0 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_antoine_exponential.py` |

#### 0226. Clausius-Clapeyron

$y=\mathrm{base} + \mathrm{preexp}\,\exp\left(\frac{-\mathrm{latent}}{x}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; Clausius-Clapeyron` |
| Parameters shown in results | `base`, `preexp`, `latent` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_clausius_clapeyron.py` |

#### 0227. Eyring-Type Rate

$y=\mathrm{base} + \mathrm{preexp}\,x\,\exp\left(\frac{-\mathrm{barrier}}{x}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; Eyring-Type Rate` |
| Parameters shown in results | `base`, `preexp`, `barrier` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_eyring_rate.py` |

#### 0228. Newton Cooling

$\begin{aligned} y ={}& \mathrm{ambient} \\ &{} + \left(\mathrm{initial} - \mathrm{ambient}\right)\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; Newton Cooling` |
| Parameters shown in results | `ambient`, `initial`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_newton_cooling.py` |

#### 0229. Newton Heating

$\begin{aligned} y ={}& \mathrm{initial} \\ &{} + \left(\mathrm{ambient} - \mathrm{initial}\right)\,\left(1 - \exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; Newton Heating` |
| Parameters shown in results | `initial`, `ambient`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_newton_heating.py` |

#### 0230. WLF Shift Factor

$\begin{aligned} y ={}& \mathrm{base} \\ &{} - \frac{\mathrm{c1}\,\left(x - \mathrm{reference}\right)}{\mathrm{c2} + x - \mathrm{reference}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; WLF Shift Factor` |
| Parameters shown in results | `base`, `c1`, `reference`, `c2` |
| Parameter count | 4 |
| Valid input domain | c2+x-reference != 0 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_wlf_shift.py` |

#### 0231. Langmuir-Hinshelwood Rate

$y=\mathrm{base} + \frac{\mathrm{rate}\,x}{{\left(1 + \exp\left(\mathrm{logk}\right)\,x\right)}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; Langmuir-Hinshelwood Rate` |
| Parameters shown in results | `base`, `rate`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_langmuir_hinshelwood.py` |

#### 0232. Autocatalytic Unit-Interval Rate

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{rate}\,{x}^{\exp\left(\mathrm{loga}\right)}\,{\left(1 - x\right)}^{\exp\left(\mathrm{logb}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; Autocatalytic Unit-Interval Rate` |
| Parameters shown in results | `base`, `rate`, `loga`, `logb` |
| Parameter count | 4 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_autocatalytic_unit.py` |

#### 0233. Avrami Conversion

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\left({\left(\exp\left(\mathrm{logk}\right)\,x\right)}^{\exp\left(\mathrm{logn}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; Avrami Conversion` |
| Parameters shown in results | `base`, `amp`, `logk`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_avrami_conversion.py` |

#### 0234. Reversible First-Order Transient

$\begin{aligned} y ={}& \mathrm{equilibrium} \\ &{} + \left(\mathrm{initial} - \mathrm{equilibrium}\right)\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Thermal and Reaction Engineering; Reversible First-Order Transient` |
| Parameters shown in results | `equilibrium`, `initial`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_thermal_and_reaction_engineering_reversible_first_order.py` |

## Family 24: Finance and Economic Growth

**Identifier:** `finance_and_economic_growth`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Growth, adoption, diffusion, learning, demand, discounting, and mean-reversion curves.

#### 0235. Linear Growth with Offset

$y=\mathrm{base} + \mathrm{slope}\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Linear Growth with Offset` |
| Parameters shown in results | `base`, `slope` |
| Parameter count | 2 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_linear_growth.py` |

#### 0236. Exponential Growth

$y=\mathrm{base} + \mathrm{amp}\,\exp\left(\mathrm{growth}\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Exponential Growth` |
| Parameters shown in results | `base`, `amp`, `growth` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_exponential_growth.py` |

#### 0237. Exponential Mean Reversion

$\begin{aligned} y ={}& \mathrm{level} \\ &{} + \left(\mathrm{initial} - \mathrm{level}\right)\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Exponential Mean Reversion` |
| Parameters shown in results | `level`, `initial`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_mean_reversion.py` |

#### 0238. Logistic Adoption

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{market}}{1 + \exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Logistic Adoption` |
| Parameters shown in results | `base`, `market`, `logk`, `x0` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_logistic_adoption.py` |

#### 0239. Gompertz Adoption

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{market}\,\exp\left(-\exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Gompertz Adoption` |
| Parameters shown in results | `base`, `market`, `logk`, `x0` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_gompertz_adoption.py` |

#### 0240. Bass Diffusion Cumulative

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{market}\,\left(1 - \exp\left(-\left(\exp\left(\mathrm{logp}\right) + \exp\left(\mathrm{logq}\right)\right)\,x\right)\right)}{1 + \frac{\exp\left(\mathrm{logq}\right)}{\exp\left(\mathrm{logp}\right)}\,\exp\left(-\left(\exp\left(\mathrm{logp}\right) + \exp\left(\mathrm{logq}\right)\right)\,x\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Bass Diffusion Cumulative` |
| Parameters shown in results | `base`, `market`, `logp`, `logq` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_bass_diffusion.py` |

#### 0241. Learning Curve

$y=\mathrm{base} + \mathrm{initial}\,{x}^{-\exp\left(\mathrm{logb}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Learning Curve` |
| Parameters shown in results | `base`, `initial`, `logb` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_learning_curve.py` |

#### 0242. Isoelastic Demand

$y=\mathrm{base} + \mathrm{scale}\,{x}^{-\exp\left(\mathrm{logeta}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Isoelastic Demand` |
| Parameters shown in results | `base`, `scale`, `logeta` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_isoelastic_demand.py` |

#### 0243. Generalized Engel Saturation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{x}^{\exp\left(\mathrm{logn}\right)}}{{\exp\left(\mathrm{logk}\right)}^{\exp\left(\mathrm{logn}\right)} + {x}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Generalized Engel Saturation` |
| Parameters shown in results | `base`, `amp`, `logk`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_engel_saturation.py` |

#### 0244. Investment S-Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Investment S-Curve` |
| Parameters shown in results | `base`, `amp`, `logk`, `x0` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_investment_s_curve.py` |

#### 0245. Hyperbolic Discounting

$y=\mathrm{base} + \frac{\mathrm{value}}{1 + \exp\left(\mathrm{logk}\right)\,x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Hyperbolic Discounting` |
| Parameters shown in results | `base`, `value`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_hyperbolic_discount.py` |

#### 0246. Stretched-Exponential Discounting

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{value}\,\exp\left(-\left({\left(\exp\left(\mathrm{logk}\right)\,x\right)}^{\exp\left(\mathrm{logp}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Finance and Economic Growth; Stretched-Exponential Discounting` |
| Parameters shown in results | `base`, `value`, `logk`, `logp` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_finance_and_economic_growth_stretched_discount.py` |

## Family 25: Spectral and Wave Packets

**Identifier:** `spectral_and_wave_packets`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Localized oscillations, wavelets, chirps, harmonics, beating, and spectral-line models.

#### 0247. Gaussian Wave Packet

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right)\,\cos\left(\mathrm{omega}\,\left(x - \mathrm{center}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Gaussian Wave Packet` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth`, `omega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_spectral_and_wave_packets_gaussian_wave_packet.py` |

#### 0248. Sech Wave Packet

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\cosh\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}\,\cos\left(\mathrm{omega}\,\left(x - \mathrm{center}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Sech Wave Packet` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth`, `omega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_spectral_and_wave_packets_sech_wave_packet.py` |

#### 0249. Ricker Wavelet

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right)\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Ricker Wavelet` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_spectral_and_wave_packets_ricker_wavelet.py` |

#### 0250. Morlet Wavelet

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\cos\left(\mathrm{omega}\,\left(x - \mathrm{center}\right)\right)\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Morlet Wavelet` |
| Parameters shown in results | `base`, `amp`, `omega`, `center`, `logwidth` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_spectral_and_wave_packets_morlet_wavelet.py` |

#### 0251. Sinc Pulse

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\sin\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}{\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)} + 1e-08} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Sinc Pulse` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_spectral_and_wave_packets_sinc_pulse.py` |

#### 0252. Exponentially Damped Cosine

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logdamp}\right)\,\left\lvert x - \mathrm{center} \right\rvert\right)\,\cos\left(\mathrm{omega}\,\left(x - \mathrm{center}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Exponentially Damped Cosine` |
| Parameters shown in results | `base`, `amp`, `logdamp`, `center`, `omega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_spectral_and_wave_packets_damped_cosine_packet.py` |

#### 0253. Gaussian Linear Chirp

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right)\,\cos\left(\frac{1}{\exp\left(\mathrm{logwidth}\right)}\,\left(x - \mathrm{center}\right) + \mathrm{chirp}\,{\left(x - \mathrm{center}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Gaussian Linear Chirp` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth`, `chirp` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_spectral_and_wave_packets_gaussian_linear_chirp.py` |

#### 0254. Quadratic Chirp

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\cos\left(\mathrm{omega}\,x + \mathrm{chirp2}\,{x}^{2} + \mathrm{chirp3}\,{x}^{3}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Quadratic Chirp` |
| Parameters shown in results | `base`, `amp`, `omega`, `chirp2`, `chirp3` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_spectral_and_wave_packets_quadratic_chirp.py` |

#### 0255. Three-Harmonic Fourier

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{a1}\,\cos\left(\mathrm{omega}\,x\right) \\ &{} + \mathrm{a2}\,\cos\left(2\,\mathrm{omega}\,x\right) \\ &{} + \mathrm{a3}\,\cos\left(3\,\mathrm{omega}\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Three-Harmonic Fourier` |
| Parameters shown in results | `base`, `a1`, `a2`, `a3`, `omega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_spectral_and_wave_packets_three_harmonic_fourier.py` |

#### 0256. Decaying Beat Signal

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logdamp}\right)\,\left\lvert x \right\rvert\right)\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x\right)\,\cos\left(\left(\exp\left(\mathrm{logomega}\right) + \exp\left(\mathrm{logdomega}\right)\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Decaying Beat Signal` |
| Parameters shown in results | `base`, `amp`, `logdamp`, `logomega`, `logdomega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Carrier frequencies are positive and ordered. |
| Python file | `ext_spectral_and_wave_packets_decaying_beat.py` |

#### 0257. Lorentzian Spectral Line

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Lorentzian Spectral Line` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_spectral_and_wave_packets_lorentzian_spectral_line.py` |

#### 0258. Generalized Spectral Line

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left\lvert \frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)} \right\rvert}^{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Spectral and Wave Packets; Generalized Spectral Line` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_spectral_and_wave_packets_generalized_spectral_line.py` |

## Family 26: Asymmetric Sigmoids

**Identifier:** `asymmetric_sigmoids`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Richards, Gompertz, Weibull, skewed, double, and generalized asymmetric transition models.

#### 0259. Richards Asymmetric Logistic

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 + \exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)\right)}^{\exp\left(\mathrm{lognu}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Richards Asymmetric Logistic` |
| Parameters shown in results | `base`, `amp`, `logk`, `x0`, `lognu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_asymmetric_sigmoids_richards_asymmetric.py` |

#### 0260. Generalized Gompertz Asymmetric

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\exp\left(-\exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)\right)}^{\exp\left(\mathrm{lognu}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Generalized Gompertz Asymmetric` |
| Parameters shown in results | `base`, `amp`, `logk`, `x0`, `lognu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_asymmetric_sigmoids_generalized_gompertz_asymmetric.py` |

#### 0261. Weibull Sigmoid

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\left({\left(\frac{\max\left(x - \mathrm{x0}, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Weibull Sigmoid` |
| Parameters shown in results | `base`, `amp`, `x0`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= x0 |
| Notes | — |
| Python file | `ext_asymmetric_sigmoids_weibull_sigmoid.py` |

#### 0262. Five-Parameter Log-Logistic

$\begin{aligned} y ={}& \mathrm{bottom} \\ &{} + \frac{\mathrm{top} - \mathrm{bottom}}{{\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logec50}\right)}\right)}^{\exp\left(\mathrm{loghill}\right)}\right)}^{\exp\left(\mathrm{logasym}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Five-Parameter Log-Logistic` |
| Parameters shown in results | `bottom`, `top`, `logec50`, `loghill`, `logasym` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_asymmetric_sigmoids_loglogistic_5p.py` |

#### 0263. Asymmetric Error-Function Transition

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(1 + \mathrm{erf}\left(\frac{x - \mathrm{x0}}{\exp\left(\mathrm{logwidth}\right)\,\left(1 + \exp\left(\mathrm{skew}\,\left(x - \mathrm{x0}\right)\right)\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Asymmetric Error-Function Transition` |
| Parameters shown in results | `base`, `amp`, `x0`, `logwidth`, `skew` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_asymmetric_sigmoids_asymmetric_erf.py` |

#### 0264. Skew Logistic Product

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\frac{\mathrm{amp}}{1 + \exp\left(-\exp\left(\mathrm{logk1}\right)\,\left(x - \mathrm{x0}\right)\right)}}{1 + \exp\left(-\exp\left(\mathrm{logk2}\right)\,\left(x - \mathrm{x0}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Skew Logistic Product` |
| Parameters shown in results | `base`, `amp`, `logk1`, `logk2`, `x0` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_asymmetric_sigmoids_skew_logistic.py` |

#### 0265. Double Logistic Window

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\frac{\mathrm{amp}}{1 + \exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \left(\mathrm{center} - \exp\left(\mathrm{loghalfwidth}\right)\right)\right)\right)}}{1 + \exp\left(\exp\left(\mathrm{logk}\right)\,\left(x - \left(\mathrm{center} + \exp\left(\mathrm{loghalfwidth}\right)\right)\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Double Logistic Window` |
| Parameters shown in results | `base`, `amp`, `logk`, `center`, `loghalfwidth` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Window edges are ordered around the fitted centre. |
| Python file | `ext_asymmetric_sigmoids_double_logistic_window.py` |

#### 0266. Sum of Two Logistics

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp1}}{1 + \exp\left(-\left(\frac{4}{\exp\left(\mathrm{logseparation}\right)}\right)\,\left(x - \left(\mathrm{center} - 0.5\,\exp\left(\mathrm{logseparation}\right)\right)\right)\right)} \\ &{} + \frac{\mathrm{amp2}}{1 + \exp\left(-\left(\frac{4}{\exp\left(\mathrm{logseparation}\right)}\right)\,\left(x - \left(\mathrm{center} + 0.5\,\exp\left(\mathrm{logseparation}\right)\right)\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Sum of Two Logistics` |
| Parameters shown in results | `base`, `amp1`, `center`, `amp2`, `logseparation` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Transition locations are ordered by a positive separation. |
| Python file | `ext_asymmetric_sigmoids_sum_two_logistics.py` |

#### 0267. Powered Tanh Transition

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(0.5\,\left(1 + \tanh\left(\frac{x - \mathrm{x0}}{\exp\left(\mathrm{logwidth}\right)}\right)\right)\right)}^{\exp\left(\mathrm{logshape}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Powered Tanh Transition` |
| Parameters shown in results | `base`, `amp`, `x0`, `logwidth`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_asymmetric_sigmoids_powered_tanh.py` |

#### 0268. Stretched Logistic

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 + \exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)\right)}^{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Stretched Logistic` |
| Parameters shown in results | `base`, `amp`, `logk`, `x0`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_asymmetric_sigmoids_stretched_logistic.py` |

#### 0269. Generalized Arctangent Sigmoid

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(0.5 + \frac{\arctan\left({\left(\frac{x - \mathrm{x0}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{3} + \frac{\mathrm{shape}\,\left(x - \mathrm{x0}\right)}{\exp\left(\mathrm{logwidth}\right)}\right)}{\pi}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Generalized Arctangent Sigmoid` |
| Parameters shown in results | `base`, `amp`, `x0`, `logwidth`, `shape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_asymmetric_sigmoids_generalized_arctangent.py` |

#### 0270. Beta-Ratio Sigmoid

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{x}^{\exp\left(\mathrm{loga}\right)}}{{x}^{\exp\left(\mathrm{loga}\right)} + {\left(1 - x\right)}^{\exp\left(\mathrm{logb}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Asymmetric Sigmoids; Beta-Ratio Sigmoid` |
| Parameters shown in results | `base`, `amp`, `loga`, `logb` |
| Parameter count | 4 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_asymmetric_sigmoids_beta_ratio_sigmoid.py` |

## Family 27: Multi-Peak Mixtures

**Identifier:** `multi_peak_mixtures`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Two- and three-component peak mixtures with Gaussian, Lorentzian, lognormal, Gumbel, and sech profiles.

#### 0271. Double Gaussian Peaks

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp1}\,\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{center} - 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{\frac{\exp\left(\mathrm{logseparation}\right)}{2.354820045}}\right)}^{2}\right) \\ &{} + \mathrm{amp2}\,\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{center} + 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{\frac{\exp\left(\mathrm{logseparation}\right)}{2.354820045}}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Double Gaussian Peaks` |
| Parameters shown in results | `base`, `amp1`, `center`, `amp2`, `logseparation` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Component locations are ordered by a positive separation. |
| Python file | `ext_multi_peak_mixtures_double_gaussian.py` |

#### 0272. Triple Gaussian Peaks

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp1}\,\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{center} - \exp\left(\mathrm{logseparation}\right)\right)}{\frac{\exp\left(\mathrm{logseparation}\right)}{2.354820045}}\right)}^{2}\right) \\ &{} + \mathrm{amp2}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\frac{\exp\left(\mathrm{logseparation}\right)}{2.354820045}}\right)}^{2}\right) \\ &{} + 0.5\,\left(\mathrm{amp1} + \mathrm{amp2}\right)\,\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{center} + \exp\left(\mathrm{logseparation}\right)\right)}{\frac{\exp\left(\mathrm{logseparation}\right)}{2.354820045}}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Triple Gaussian Peaks` |
| Parameters shown in results | `base`, `amp1`, `center`, `amp2`, `logseparation` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Component locations are ordered by a positive separation. |
| Python file | `ext_multi_peak_mixtures_triple_gaussian.py` |

#### 0273. Double Lorentzian Peaks

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp1}}{1 + {\left(\frac{x - \left(\mathrm{center} - 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{0.5\,\exp\left(\mathrm{logseparation}\right)}\right)}^{2}} \\ &{} + \frac{\mathrm{amp2}}{1 + {\left(\frac{x - \left(\mathrm{center} + 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{0.5\,\exp\left(\mathrm{logseparation}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Double Lorentzian Peaks` |
| Parameters shown in results | `base`, `amp1`, `center`, `amp2`, `logseparation` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Component locations are ordered by a positive separation. |
| Python file | `ext_multi_peak_mixtures_double_lorentzian.py` |

#### 0274. Gaussian plus Lorentzian

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{ampg}\,\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{center} - 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{\frac{\exp\left(\mathrm{logseparation}\right)}{2.354820045}}\right)}^{2}\right) \\ &{} + \frac{\mathrm{ampl}}{1 + {\left(\frac{x - \left(\mathrm{center} + 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{0.5\,\exp\left(\mathrm{logseparation}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Gaussian plus Lorentzian` |
| Parameters shown in results | `base`, `ampg`, `center`, `ampl`, `logseparation` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Component locations are ordered by a positive separation. |
| Python file | `ext_multi_peak_mixtures_gaussian_lorentzian.py` |

#### 0275. Gaussian Peak with Shoulder

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{main}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right) \\ &{} + \mathrm{shoulder}\,\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{mu} + 2\,\exp\left(\mathrm{logsigma}\right)\right)}{\exp\left(\mathrm{logsigma} + 0.69314718056\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Gaussian Peak with Shoulder` |
| Parameters shown in results | `base`, `main`, `mu`, `logsigma`, `shoulder` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_multi_peak_mixtures_gaussian_shoulder.py` |

#### 0276. Symmetric Paired Gaussian

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{center} - \mathrm{separation}\right)}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right) \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{center} + \mathrm{separation}\right)}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Symmetric Paired Gaussian` |
| Parameters shown in results | `base`, `amp`, `center`, `separation`, `logsigma` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_multi_peak_mixtures_paired_symmetric_gaussian.py` |

#### 0277. Double Lognormal Peaks

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp1}\,\exp\left(-0.5\,{\left(\frac{\ln\left(x\right) - \mathrm{logmu1}}{\exp\left(\mathrm{logsigma1}\right)}\right)}^{2}\right)}{x} \\ &{} + \frac{\mathrm{amp2}\,\exp\left(-0.5\,{\left(\frac{\ln\left(x\right) - \left(\mathrm{logmu1} + 0.69314718056\right)}{\exp\left(\mathrm{logsigma1}\right)}\right)}^{2}\right)}{x} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Double Lognormal Peaks` |
| Parameters shown in results | `base`, `amp1`, `logmu1`, `logsigma1`, `amp2` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_multi_peak_mixtures_double_lognormal.py` |

#### 0278. Gaussian with Exponential Tail

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right) \\ &{} + \mathrm{tail}\,\exp\left(-\exp\left(-\mathrm{logsigma}\right)\,\max\left(x - \mathrm{mu}, 0\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Gaussian with Exponential Tail` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma`, `tail` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_multi_peak_mixtures_gaussian_exponential_tail.py` |

#### 0279. Double Gumbel Peaks

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp1}\,\exp\left(-\left(\frac{x - \left(\mathrm{center} - 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{0.5\,\exp\left(\mathrm{logseparation}\right)}\right) - \exp\left(-\left(\frac{x - \left(\mathrm{center} - 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{0.5\,\exp\left(\mathrm{logseparation}\right)}\right)\right)\right) \\ &{} + \mathrm{amp2}\,\exp\left(-\left(\frac{x - \left(\mathrm{center} + 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{0.5\,\exp\left(\mathrm{logseparation}\right)}\right) - \exp\left(-\left(\frac{x - \left(\mathrm{center} + 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{0.5\,\exp\left(\mathrm{logseparation}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Double Gumbel Peaks` |
| Parameters shown in results | `base`, `amp1`, `center`, `amp2`, `logseparation` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Component locations are ordered by a positive separation. |
| Python file | `ext_multi_peak_mixtures_double_gumbel.py` |

#### 0280. Double Sech-Squared Peaks

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp1}}{{\cosh\left(\frac{x - \left(\mathrm{center} - 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{0.5\,\exp\left(\mathrm{logseparation}\right)}\right)}^{2}} \\ &{} + \frac{\mathrm{amp2}}{{\cosh\left(\frac{x - \left(\mathrm{center} + 0.5\,\exp\left(\mathrm{logseparation}\right)\right)}{0.5\,\exp\left(\mathrm{logseparation}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Double Sech-Squared Peaks` |
| Parameters shown in results | `base`, `amp1`, `center`, `amp2`, `logseparation` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Component locations are ordered by a positive separation. |
| Python file | `ext_multi_peak_mixtures_double_sech_squared.py` |

#### 0281. Narrow plus Broad Gaussian

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{narrow}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{lognarrow}\right)}\right)}^{2}\right) \\ &{} + \mathrm{broad}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{lognarrow} + 1.09861228867\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Narrow plus Broad Gaussian` |
| Parameters shown in results | `base`, `narrow`, `broad`, `mu`, `lognarrow` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_multi_peak_mixtures_narrow_broad_gaussian.py` |

#### 0282. Gaussian Peak on Linear Background

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{slope}\,x \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Multi-Peak Mixtures; Gaussian Peak on Linear Background` |
| Parameters shown in results | `base`, `slope`, `amp`, `mu`, `logsigma` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_multi_peak_mixtures_gaussian_linear_background.py` |

## Family 28: Threshold and Activation

**Identifier:** `threshold_and_activation`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Hard and smooth thresholds, onset laws, capped ramps, dead zones, and activated responses.

#### 0283. Threshold Power Law

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{coeff}\,{\max\left(x - \mathrm{threshold}, 0\right)}^{\exp\left(\mathrm{logpower}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Threshold Power Law` |
| Parameters shown in results | `base`, `coeff`, `threshold`, `logpower` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_threshold_power.py` |

#### 0284. Softplus Activation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\ln\left(1 + \exp\left(\exp\left(\mathrm{logsharp}\right)\,\left(x - \mathrm{threshold}\right)\right)\right)}{\exp\left(\mathrm{logsharp}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Softplus Activation` |
| Parameters shown in results | `base`, `amp`, `threshold`, `logsharp` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_softplus_activation.py` |

#### 0285. Threshold Exponential Rise

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\exp\left(\mathrm{logk}\right)\,\max\left(x - \mathrm{threshold}, 0\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Threshold Exponential Rise` |
| Parameters shown in results | `base`, `amp`, `logk`, `threshold` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_threshold_exponential_rise.py` |

#### 0286. Threshold Exponential Decay

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logk}\right)\,\max\left(x - \mathrm{threshold}, 0\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Threshold Exponential Decay` |
| Parameters shown in results | `base`, `amp`, `logk`, `threshold` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_threshold_exponential_decay.py` |

#### 0287. Threshold Rational Saturation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\max\left(x - \mathrm{threshold}, 0\right)}{\exp\left(\mathrm{logk}\right) + \max\left(x - \mathrm{threshold}, 0\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Threshold Rational Saturation` |
| Parameters shown in results | `base`, `amp`, `threshold`, `logk` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_threshold_rational_saturation.py` |

#### 0288. Threshold Hill Activation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\max\left(x - \mathrm{threshold}, 0\right)}^{\exp\left(\mathrm{logn}\right)}}{{\exp\left(\mathrm{logk}\right)}^{\exp\left(\mathrm{logn}\right)} + {\max\left(x - \mathrm{threshold}, 0\right)}^{\exp\left(\mathrm{logn}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Threshold Hill Activation` |
| Parameters shown in results | `base`, `amp`, `threshold`, `logk`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_threshold_hill.py` |

#### 0289. Smooth Dead-Zone Magnitude

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{slope}\,\left(\sqrt{{\left(x - \mathrm{center}\right)}^{2} + {\exp\left(\mathrm{logwidth}\right)}^{2}} - \exp\left(\mathrm{logwidth}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Smooth Dead-Zone Magnitude` |
| Parameters shown in results | `base`, `slope`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_smooth_dead_zone.py` |

#### 0290. Smooth Hinge Activation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{slope}\,0.5\,\left(x - \mathrm{threshold} + \sqrt{{\left(x - \mathrm{threshold}\right)}^{2} + {\exp\left(\mathrm{logwidth}\right)}^{2}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Smooth Hinge Activation` |
| Parameters shown in results | `base`, `slope`, `threshold`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_smooth_hinge_activation.py` |

#### 0291. Ramp to Plateau

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{slope}\,\min\left(\max\left(x - \mathrm{threshold}, 0\right), \exp\left(\mathrm{loglength}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Ramp to Plateau` |
| Parameters shown in results | `base`, `slope`, `threshold`, `loglength` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_ramp_plateau.py` |

#### 0292. Onset-Decay Pulse

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\max\left(x - \mathrm{threshold}, 0\right)\,\exp\left(-\exp\left(\mathrm{logk}\right)\,\max\left(x - \mathrm{threshold}, 0\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Onset-Decay Pulse` |
| Parameters shown in results | `base`, `amp`, `threshold`, `logk` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_onset_decay_pulse.py` |

#### 0293. Threshold Logarithm

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\ln\left(1 + \frac{\max\left(x - \mathrm{threshold}, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Threshold Logarithm` |
| Parameters shown in results | `base`, `amp`, `threshold`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_threshold_logarithm.py` |

#### 0294. Threshold-Centered Sigmoid

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{threshold}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Threshold and Activation; Threshold-Centered Sigmoid` |
| Parameters shown in results | `base`, `amp`, `logk`, `threshold` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_threshold_and_activation_threshold_sigmoid.py` |

## Family 29: Kernel and Basis Models

**Identifier:** `kernel_and_basis_functions`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Gaussian, Laplacian, Cauchy, rational-quadratic, Matern, periodic, sinc, and compact kernels.

#### 0295. Gaussian Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Gaussian Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_gaussian_kernel.py` |

#### 0296. Smooth Laplacian Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-\sqrt{{\left(x - \mathrm{center}\right)}^{2} + {\exp\left(\mathrm{logsoft}\right)}^{2}}}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Smooth Laplacian Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logsoft`, `logscale` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_laplacian_kernel.py` |

#### 0297. Cauchy Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Cauchy Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_cauchy_kernel.py` |

#### 0298. Rational-Quadratic Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \frac{{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}}{2\,\exp\left(\mathrm{logalpha}\right)}\right)}^{-\exp\left(\mathrm{logalpha}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Rational-Quadratic Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale`, `logalpha` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_rational_quadratic_kernel.py` |

#### 0299. Matern One-Half Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Matern One-Half Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_matern_half.py` |

#### 0300. Matern Three-Halves Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \frac{\sqrt{3}\,\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logscale}\right)}\right)\,\exp\left(\frac{-\sqrt{3}\,\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Matern Three-Halves Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_matern_three_halves.py` |

#### 0301. Matern Five-Halves Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \frac{\sqrt{5}\,\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logscale}\right)} + \frac{5\,{\left(x - \mathrm{center}\right)}^{2}}{3\,{\exp\left(\mathrm{logscale}\right)}^{2}}\right)\,\exp\left(\frac{-\sqrt{5}\,\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Matern Five-Halves Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_matern_five_halves.py` |

#### 0302. Periodic Gaussian Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-2\,{\sin\left(\frac{\pi\,\left(x - \mathrm{center}\right)}{\exp\left(\mathrm{logperiod}\right)}\right)}^{2}}{{\exp\left(\mathrm{logscale}\right)}^{2}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Periodic Gaussian Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logperiod`, `logscale` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_periodic_kernel.py` |

#### 0303. Cosine Kernel

$y=\mathrm{base} + \mathrm{amp}\,\cos\left(\mathrm{omega}\,\left(x - \mathrm{center}\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Cosine Kernel` |
| Parameters shown in results | `base`, `amp`, `omega`, `center` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_cosine_kernel.py` |

#### 0304. Sinc Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\sin\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)}{\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)} + 1e-08} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Sinc Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_sinc_kernel.py` |

#### 0305. Generalized Exponential Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left\lvert \frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)} \right\rvert}^{\exp\left(\mathrm{logshape}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Generalized Exponential Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_generalized_exponential_kernel.py` |

#### 0306. Wendland Compact Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\max\left(1 - \frac{\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logradius}\right)}, 0\right)}^{4}\,\left(1 + \frac{4\,\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logradius}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Kernel and Basis Models; Wendland Compact Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logradius` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_kernel_and_basis_functions_wendland_compact_kernel.py` |

## Family 30: Orthogonal Polynomial Series

**Identifier:** `orthogonal_polynomial_series`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Chebyshev, Legendre, Hermite, and Bernstein regression bases.

#### 0307. Chebyshev Series through T2

$\begin{aligned} y ={}& \mathrm{a0} \\ &{} + \mathrm{a1}\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)} \\ &{} + \mathrm{a2}\,\left(2\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2} - 1\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Chebyshev Series through T2` |
| Parameters shown in results | `a0`, `a1`, `a2`, `center`, `logscale` |
| Parameter count | 5 |
| Valid input domain | exp(logscale) > 0 |
| Notes | — |
| Python file | `ext_orthogonal_polynomial_series_chebyshev_quadratic.py` |

#### 0308. Chebyshev Series through T3

$\begin{aligned} y ={}& \mathrm{a0} \\ &{} + \mathrm{a1}\,\frac{x}{\exp\left(\mathrm{logscale}\right)} \\ &{} + \mathrm{a2}\,\left(2\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{2} - 1\right) \\ &{} + \mathrm{a3}\,\left(4\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{3} - 3\,\frac{x}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Chebyshev Series through T3` |
| Parameters shown in results | `a0`, `a1`, `a2`, `a3`, `logscale` |
| Parameter count | 5 |
| Valid input domain | exp(logscale) > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_orthogonal_polynomial_series_chebyshev_cubic.py` |

#### 0309. Chebyshev Series through T4

$\begin{aligned} y ={}& \mathrm{a0} \\ &{} + \mathrm{a1}\,x \\ &{} + \mathrm{a2}\,\left(2\,{x}^{2} - 1\right) \\ &{} + \mathrm{a3}\,\left(4\,{x}^{3} - 3\,x\right) \\ &{} + \mathrm{a4}\,\left(8\,{x}^{4} - 8\,{x}^{2} + 1\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Chebyshev Series through T4` |
| Parameters shown in results | `a0`, `a1`, `a2`, `a3`, `a4` |
| Parameter count | 5 |
| Valid input domain | exp(logscale) > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_orthogonal_polynomial_series_chebyshev_quartic.py` |

#### 0310. Chebyshev Series through T5

$\begin{aligned} y ={}& \mathrm{a1}\,x \\ &{} + \mathrm{a2}\,\left(2\,{x}^{2} - 1\right) \\ &{} + \mathrm{a3}\,\left(4\,{x}^{3} - 3\,x\right) \\ &{} + \mathrm{a4}\,\left(8\,{x}^{4} - 8\,{x}^{2} + 1\right) \\ &{} + \mathrm{a5}\,\left(16\,{x}^{5} - 20\,{x}^{3} + 5\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Chebyshev Series through T5` |
| Parameters shown in results | `a1`, `a2`, `a3`, `a4`, `a5` |
| Parameter count | 5 |
| Valid input domain | exp(logscale) > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_orthogonal_polynomial_series_chebyshev_quintic.py` |

#### 0311. Legendre Series through P2

$\begin{aligned} y ={}& \mathrm{a0} \\ &{} + \mathrm{a1}\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)} \\ &{} + \frac{\mathrm{a2}\,\left(3\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2} - 1\right)}{2} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Legendre Series through P2` |
| Parameters shown in results | `a0`, `a1`, `a2`, `center`, `logscale` |
| Parameter count | 5 |
| Valid input domain | exp(logscale) > 0 |
| Notes | — |
| Python file | `ext_orthogonal_polynomial_series_legendre_quadratic.py` |

#### 0312. Legendre Series through P3

$\begin{aligned} y ={}& \mathrm{a0} \\ &{} + \mathrm{a1}\,\frac{x}{\exp\left(\mathrm{logscale}\right)} \\ &{} + \frac{\mathrm{a2}\,\left(3\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{2} - 1\right)}{2} \\ &{} + \frac{\mathrm{a3}\,\left(5\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{3} - 3\,\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}{2} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Legendre Series through P3` |
| Parameters shown in results | `a0`, `a1`, `a2`, `a3`, `logscale` |
| Parameter count | 5 |
| Valid input domain | exp(logscale) > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_orthogonal_polynomial_series_legendre_cubic.py` |

#### 0313. Legendre Series through P4

$\begin{aligned} y ={}& \mathrm{a0} \\ &{} + \mathrm{a1}\,x \\ &{} + \frac{\mathrm{a2}\,\left(3\,{x}^{2} - 1\right)}{2} \\ &{} + \frac{\mathrm{a3}\,\left(5\,{x}^{3} - 3\,x\right)}{2} \\ &{} + \frac{\mathrm{a4}\,\left(35\,{x}^{4} - 30\,{x}^{2} + 3\right)}{8} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Legendre Series through P4` |
| Parameters shown in results | `a0`, `a1`, `a2`, `a3`, `a4` |
| Parameter count | 5 |
| Valid input domain | exp(logscale) > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_orthogonal_polynomial_series_legendre_quartic.py` |

#### 0314. Legendre Series through P5

$\begin{aligned} y ={}& \mathrm{a1}\,x \\ &{} + \frac{\mathrm{a2}\,\left(3\,{x}^{2} - 1\right)}{2} \\ &{} + \frac{\mathrm{a3}\,\left(5\,{x}^{3} - 3\,x\right)}{2} \\ &{} + \frac{\mathrm{a4}\,\left(35\,{x}^{4} - 30\,{x}^{2} + 3\right)}{8} \\ &{} + \frac{\mathrm{a5}\,\left(63\,{x}^{5} - 70\,{x}^{3} + 15\,x\right)}{8} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Legendre Series through P5` |
| Parameters shown in results | `a1`, `a2`, `a3`, `a4`, `a5` |
| Parameter count | 5 |
| Valid input domain | exp(logscale) > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_orthogonal_polynomial_series_legendre_quintic.py` |

#### 0315. Probabilists Hermite Series through He2

$\begin{aligned} y ={}& \mathrm{a0} \\ &{} + \mathrm{a1}\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)} \\ &{} + \mathrm{a2}\,\left({\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2} - 1\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Probabilists Hermite Series through He2` |
| Parameters shown in results | `a0`, `a1`, `a2`, `center`, `logscale` |
| Parameter count | 5 |
| Valid input domain | exp(logscale) > 0 |
| Notes | — |
| Python file | `ext_orthogonal_polynomial_series_hermite_quadratic.py` |

#### 0316. Probabilists Hermite Series through He3

$\begin{aligned} y ={}& \mathrm{a0} \\ &{} + \mathrm{a1}\,\frac{x}{\exp\left(\mathrm{logscale}\right)} \\ &{} + \mathrm{a2}\,\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{2} - 1\right) \\ &{} + \mathrm{a3}\,\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{3} - 3\,\frac{x}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Probabilists Hermite Series through He3` |
| Parameters shown in results | `a0`, `a1`, `a2`, `a3`, `logscale` |
| Parameter count | 5 |
| Valid input domain | exp(logscale) > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_orthogonal_polynomial_series_hermite_cubic.py` |

#### 0317. Cubic Bernstein Polynomial

$\begin{aligned} y ={}& \mathrm{b0}\,{\left(1 - x\right)}^{3} \\ &{} + 3\,\mathrm{b1}\,x\,{\left(1 - x\right)}^{2} \\ &{} + 3\,\mathrm{b2}\,{x}^{2}\,\left(1 - x\right) \\ &{} + \mathrm{b3}\,{x}^{3} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Cubic Bernstein Polynomial` |
| Parameters shown in results | `b0`, `b1`, `b2`, `b3` |
| Parameter count | 4 |
| Valid input domain | 0 <= x <= 1 |
| Notes | — |
| Python file | `ext_orthogonal_polynomial_series_bernstein_cubic.py` |

#### 0318. Quartic Bernstein Polynomial

$\begin{aligned} y ={}& \mathrm{b0}\,{\left(1 - x\right)}^{4} \\ &{} + 4\,\mathrm{b1}\,x\,{\left(1 - x\right)}^{3} \\ &{} + 6\,\mathrm{b2}\,{x}^{2}\,{\left(1 - x\right)}^{2} \\ &{} + 4\,\mathrm{b3}\,{x}^{3}\,\left(1 - x\right) \\ &{} + \mathrm{b4}\,{x}^{4} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Orthogonal Polynomial Series; Quartic Bernstein Polynomial` |
| Parameters shown in results | `b0`, `b1`, `b2`, `b3`, `b4` |
| Parameter count | 5 |
| Valid input domain | 0 <= x <= 1 |
| Notes | — |
| Python file | `ext_orthogonal_polynomial_series_bernstein_quartic.py` |

## Family 31: Transformed Response and Elasticity

**Identifier:** `transformed_response_and_elasticity`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Box-Cox, generalized-log, elasticity, and smooth signed transforms.

#### 0319. Shifted Box-Cox Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left({\left(x + \mathrm{shift}\right)}^{\mathrm{power}} - 1\right)}{\mathrm{power}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Shifted Box-Cox Response` |
| Parameters shown in results | `base`, `amp`, `shift`, `power` |
| Parameter count | 4 |
| Valid input domain | x + shift > 0; power != 0 |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_shifted_box_cox.py` |

#### 0320. Generalized Symmetric Logarithm

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{q} - {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-q}\right)}{2\,q} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Generalized Symmetric Logarithm` |
| Parameters shown in results | `base`, `amp`, `logscale`, `q` |
| Parameter count | 4 |
| Valid input domain | x > 0; q != 0 |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_generalized_logarithm.py` |

#### 0321. Inverse-Hyperbolic-Sine Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\mathrm{asinh}\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Inverse-Hyperbolic-Sine Response` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_inverse_hyperbolic_sine.py` |

#### 0322. Log-Cosh Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\ln\left(\cosh\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Log-Cosh Response` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_log_cosh.py` |

#### 0323. Signed Soft-Power Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(x - \mathrm{center}\right)\,{\left({\left(x - \mathrm{center}\right)}^{2} + \exp\left(2\,\mathrm{logsoft}\right)\right)}^{\frac{\mathrm{power} - 1}{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Signed Soft-Power Response` |
| Parameters shown in results | `base`, `amp`, `center`, `logsoft`, `power` |
| Parameter count | 5 |
| Valid input domain | all real x; exp(logsoft) > 0 |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_signed_soft_power.py` |

#### 0324. Elasticity with Exponential Attenuation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{scale}\,{x}^{\mathrm{elasticity}}\,\exp\left(-\exp\left(\mathrm{logdecay}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Elasticity with Exponential Attenuation` |
| Parameters shown in results | `base`, `scale`, `elasticity`, `logdecay` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_elasticity_decay.py` |

#### 0325. Cubic Translog Response

$y=\mathrm{base} + a\,\ln\left(x\right) + b\,{\ln\left(x\right)}^{2} + c\,{\ln\left(x\right)}^{3}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Cubic Translog Response` |
| Parameters shown in results | `base`, `a`, `b`, `c` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_cubic_translog.py` |

#### 0326. Log-Power Saturation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\ln\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logpower}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Log-Power Saturation` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_log_power_saturation.py` |

#### 0327. Square-Root Logarithmic Hybrid

$y=\mathrm{base} + \mathrm{amp}\,\sqrt{\ln\left(1 + \frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Square-Root Logarithmic Hybrid` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_root_log_hybrid.py` |

#### 0328. Exponential Box-Cox Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{\mathrm{rate}\,\left({\left(x + \mathrm{shift}\right)}^{\mathrm{power}} - 1\right)}{\mathrm{power}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Exponential Box-Cox Response` |
| Parameters shown in results | `base`, `amp`, `rate`, `shift`, `power` |
| Parameter count | 5 |
| Valid input domain | x + shift > 0; power != 0 |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_exponential_box_cox.py` |

#### 0329. Reciprocal Box-Cox Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \frac{{\left(x + \mathrm{shift}\right)}^{\mathrm{power}} - 1}{\mathrm{power}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Reciprocal Box-Cox Response` |
| Parameters shown in results | `base`, `amp`, `shift`, `power` |
| Parameter count | 4 |
| Valid input domain | x + shift > 0; denominator nonzero |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_reciprocal_box_cox.py` |

#### 0330. Symmetric Power Transform

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left({\left(x + \mathrm{shift}\right)}^{\mathrm{power}} - {\left(x + \mathrm{shift}\right)}^{-\mathrm{power}}\right)}{2\,\mathrm{power}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Transformed Response and Elasticity; Symmetric Power Transform` |
| Parameters shown in results | `base`, `amp`, `shift`, `power` |
| Parameter count | 4 |
| Valid input domain | x + shift > 0; power != 0 |
| Notes | — |
| Python file | `ext_transformed_response_and_elasticity_symmetric_power_transform.py` |

## Family 32: Pharmacokinetic Profiles

**Identifier:** `pharmacokinetic_profiles`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Absorption, transit-compartment, infusion, recirculation, and clearance profiles.

#### 0331. Oral One-Compartment Bateman Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{scale}\,\left(\exp\left(-\exp\left(\mathrm{logke}\right)\,x\right) - \exp\left(-\left(\exp\left(\mathrm{logke}\right) + \exp\left(\mathrm{logdelta}\right)\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Oral One-Compartment Bateman Profile` |
| Parameters shown in results | `base`, `scale`, `logke`, `logdelta` |
| Parameter count | 4 |
| Valid input domain | x >= 0; ka and ke positive and distinct |
| Notes | The absorption rate exceeds the elimination rate. |
| Python file | `ext_pharmacokinetic_profiles_oral_one_compartment.py` |

#### 0332. Lagged Oral Absorption Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{scale}\,\left(\exp\left(-\exp\left(\mathrm{logke}\right)\,\max\left(x - \mathrm{lag}, 0\right)\right) - \exp\left(-\exp\left(\mathrm{logka}\right)\,\max\left(x - \mathrm{lag}, 0\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Lagged Oral Absorption Profile` |
| Parameters shown in results | `base`, `scale`, `logke`, `logka`, `lag` |
| Parameter count | 5 |
| Valid input domain | x >= lag |
| Notes | — |
| Python file | `ext_pharmacokinetic_profiles_oral_with_lag.py` |

#### 0333. Gamma Transit Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Gamma Transit Profile` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_pharmacokinetic_profiles_gamma_transit.py` |

#### 0334. Erlang Transit Profile, Order 2

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{x}{\exp\left(\mathrm{logtau}\right)}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Erlang Transit Profile, Order 2` |
| Parameters shown in results | `base`, `amp`, `logtau` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_pharmacokinetic_profiles_erlang_transit_2.py` |

#### 0335. Erlang Transit Profile, Order 3

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{2}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Erlang Transit Profile, Order 3` |
| Parameters shown in results | `base`, `amp`, `logtau` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_pharmacokinetic_profiles_erlang_transit_3.py` |

#### 0336. Erlang Transit Profile, Order 4

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{3}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Erlang Transit Profile, Order 4` |
| Parameters shown in results | `base`, `amp`, `logtau` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_pharmacokinetic_profiles_erlang_transit_4.py` |

#### 0337. Weibull Absorption Density

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logshape}\right) - 1}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Weibull Absorption Density` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_pharmacokinetic_profiles_weibull_absorption_density.py` |

#### 0338. Effect-Compartment Rise and Elimination

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{effect}\,\left(1 - \exp\left(-\exp\left(\mathrm{logke0}\right)\,x\right)\right)\,\exp\left(-\exp\left(\mathrm{logkel}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Effect-Compartment Rise and Elimination` |
| Parameters shown in results | `base`, `effect`, `logke0`, `logkel` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_pharmacokinetic_profiles_effect_compartment.py` |

#### 0339. Finite Infusion with Elimination

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\exp\left(\mathrm{logk}\right)\,\min\left(x, \mathrm{tstop}\right)\right)\right)\,\exp\left(-\exp\left(\mathrm{logk}\right)\,\max\left(x - \mathrm{tstop}, 0\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Finite Infusion with Elimination` |
| Parameters shown in results | `base`, `amp`, `logk`, `tstop` |
| Parameter count | 4 |
| Valid input domain | x >= 0; tstop >= 0 |
| Notes | — |
| Python file | `ext_pharmacokinetic_profiles_finite_infusion.py` |

#### 0340. Dual Absorption Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{a1}\,\left(\exp\left(-\exp\left(\mathrm{logke}\right)\,x\right) - \exp\left(-\exp\left(\mathrm{logka1}\right)\,x\right)\right) \\ &{} + \mathrm{a2}\,\left(\exp\left(-\exp\left(\mathrm{logke}\right)\,x\right) - \exp\left(-\exp\left(\mathrm{logka1} + 0.69314718056\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Dual Absorption Profile` |
| Parameters shown in results | `base`, `a1`, `a2`, `logke`, `logka1` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_pharmacokinetic_profiles_dual_absorption.py` |

#### 0341. Enterohepatic Recirculation Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{primary}\,\left(\exp\left(-\exp\left(\mathrm{logke}\right)\,x\right) - \exp\left(-\exp\left(\mathrm{logke} + 0.69314718056\right)\,x\right)\right) \\ &{} + \mathrm{secondary}\,\max\left(x - \mathrm{lag}, 0\right)\,\exp\left(-\exp\left(\mathrm{logke}\right)\,\max\left(x - \mathrm{lag}, 0\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Enterohepatic Recirculation Profile` |
| Parameters shown in results | `base`, `primary`, `secondary`, `logke`, `lag` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_pharmacokinetic_profiles_enterohepatic_recirculation.py` |

#### 0342. Time-Varying Clearance Decay

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-\exp\left(\mathrm{logk}\right)\,x}{1 + \mathrm{shape}\,x}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Pharmacokinetic Profiles; Time-Varying Clearance Decay` |
| Parameters shown in results | `base`, `amp`, `logk`, `shape` |
| Parameter count | 4 |
| Valid input domain | x >= 0; 1 + shape*x > 0 |
| Notes | — |
| Python file | `ext_pharmacokinetic_profiles_time_varying_clearance.py` |

## Family 33: Epidemic and Adoption Curves

**Identifier:** `epidemic_and_adoption_curves`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Incidence waves, cumulative outbreaks, Bass diffusion, and seasonal adoption profiles.

#### 0343. Logistic Incidence Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)}{{\left(1 + \exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Logistic Incidence Curve` |
| Parameters shown in results | `base`, `amp`, `logk`, `x0` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_epidemic_and_adoption_curves_logistic_incidence.py` |

#### 0344. Gompertz Incidence Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right) - \exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Gompertz Incidence Curve` |
| Parameters shown in results | `base`, `amp`, `logk`, `x0` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_epidemic_and_adoption_curves_gompertz_incidence.py` |

#### 0345. Richards Incidence Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(\mathrm{lognu}\right)\,\exp\left(\mathrm{logk}\right)\,\exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)}{{\left(1 + \exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)\right)}^{\exp\left(\mathrm{lognu}\right) + 1}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Richards Incidence Curve` |
| Parameters shown in results | `base`, `amp`, `logk`, `lognu`, `x0` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_epidemic_and_adoption_curves_richards_incidence.py` |

#### 0346. Shifted Gamma Epidemic Wave

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{\max\left(x - \mathrm{lag}, 0\right)}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\,\exp\left(\frac{-\max\left(x - \mathrm{lag}, 0\right)}{\exp\left(\mathrm{logtau}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Shifted Gamma Epidemic Wave` |
| Parameters shown in results | `base`, `amp`, `lag`, `logtau`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= lag |
| Notes | — |
| Python file | `ext_epidemic_and_adoption_curves_gamma_epidemic_wave.py` |

#### 0347. Shifted Lognormal Epidemic Wave

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{\ln\left(\max\left(x - \mathrm{lag}, 1e-08\right)\right) - \mathrm{logmedian}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\max\left(x - \mathrm{lag}, 1e-08\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Shifted Lognormal Epidemic Wave` |
| Parameters shown in results | `base`, `amp`, `lag`, `logmedian`, `logsigma` |
| Parameter count | 5 |
| Valid input domain | x > lag |
| Notes | — |
| Python file | `ext_epidemic_and_adoption_curves_shifted_lognormal_wave.py` |

#### 0348. Skew-Normal Epidemic Wave

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right)\,\left(1 + \mathrm{erf}\left(\frac{\mathrm{skew}\,\left(x - \mathrm{center}\right)}{\sqrt{2}\,\exp\left(\mathrm{logwidth}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Skew-Normal Epidemic Wave` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth`, `skew` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_epidemic_and_adoption_curves_skew_epidemic_wave.py` |

#### 0349. Two-Wave Logistic Cumulative Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{pop1}}{1 + \exp\left(-\left(\frac{4}{\exp\left(\mathrm{logseparation}\right)}\right)\,\left(x - \left(\mathrm{center} - 0.5\,\exp\left(\mathrm{logseparation}\right)\right)\right)\right)} \\ &{} + \frac{\mathrm{pop2}}{1 + \exp\left(-\left(\frac{4}{\exp\left(\mathrm{logseparation}\right)}\right)\,\left(x - \left(\mathrm{center} + 0.5\,\exp\left(\mathrm{logseparation}\right)\right)\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Two-Wave Logistic Cumulative Curve` |
| Parameters shown in results | `base`, `pop1`, `center`, `pop2`, `logseparation` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | Wave locations are ordered by a positive separation. |
| Python file | `ext_epidemic_and_adoption_curves_double_logistic_cumulative.py` |

#### 0350. Two-Wave Gompertz Cumulative Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{pop1}\,\exp\left(-\exp\left(-\left(\frac{4}{\exp\left(\mathrm{logseparation}\right)}\right)\,\left(x - \left(\mathrm{center} - 0.5\,\exp\left(\mathrm{logseparation}\right)\right)\right)\right)\right) \\ &{} + \mathrm{pop2}\,\exp\left(-\exp\left(-\left(\frac{4}{\exp\left(\mathrm{logseparation}\right)}\right)\,\left(x - \left(\mathrm{center} + 0.5\,\exp\left(\mathrm{logseparation}\right)\right)\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Two-Wave Gompertz Cumulative Curve` |
| Parameters shown in results | `base`, `pop1`, `center`, `pop2`, `logseparation` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | Wave locations are ordered by a positive separation. |
| Python file | `ext_epidemic_and_adoption_curves_double_gompertz_cumulative.py` |

#### 0351. Bass Diffusion Adoption Rate

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{market}\,{\left(\exp\left(\mathrm{logp}\right) + \exp\left(\mathrm{logq}\right)\right)}^{2}\,\exp\left(-\left(\exp\left(\mathrm{logp}\right) + \exp\left(\mathrm{logq}\right)\right)\,x\right)}{\exp\left(\mathrm{logp}\right)\,{\left(1 + \frac{\exp\left(\mathrm{logq}\right)}{\exp\left(\mathrm{logp}\right)}\,\exp\left(-\left(\exp\left(\mathrm{logp}\right) + \exp\left(\mathrm{logq}\right)\right)\,x\right)\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Bass Diffusion Adoption Rate` |
| Parameters shown in results | `base`, `market`, `logp`, `logq` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_epidemic_and_adoption_curves_bass_adoption_rate.py` |

#### 0352. Lagged Weibull Adoption

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{market}\,\left(1 - \exp\left(-\left({\left(\frac{\max\left(x - \mathrm{lag}, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Lagged Weibull Adoption` |
| Parameters shown in results | `base`, `market`, `lag`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= lag |
| Notes | — |
| Python file | `ext_epidemic_and_adoption_curves_weibull_adoption_with_lag.py` |

#### 0353. Delayed Power-Law Epidemic Decay

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{\max\left(x - \mathrm{lag}, 0\right)}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Delayed Power-Law Epidemic Decay` |
| Parameters shown in results | `base`, `amp`, `lag`, `logtau`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= lag |
| Notes | — |
| Python file | `ext_epidemic_and_adoption_curves_delayed_power_decay.py` |

#### 0354. Seasonal Epidemic Trend

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{scale}\,\exp\left(\mathrm{growth}\,x\right)\,\left(1 + \tanh\left(\mathrm{rawseason}\right)\,\sin\left(\exp\left(\mathrm{logomega}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Epidemic and Adoption Curves; Seasonal Epidemic Trend` |
| Parameters shown in results | `base`, `scale`, `growth`, `rawseason`, `logomega` |
| Parameter count | 5 |
| Valid input domain | all real x;;season&#124; preferably < 1 |
| Notes | Seasonal modulation is bounded and frequency is positive. |
| Python file | `ext_epidemic_and_adoption_curves_seasonal_epidemic_trend.py` |

## Family 34: Soil Water and Hydrology

**Identifier:** `soil_water_and_hydrology`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Water-retention, infiltration, runoff, rating, recession, and hydrograph models.

#### 0355. van Genuchten Water-Retention Curve

$\begin{aligned} y ={}& \mathrm{theta\_r} \\ &{} + \frac{\mathrm{theta\_s} - \mathrm{theta\_r}}{{\left(1 + {\left(\exp\left(\mathrm{logalpha}\right)\,x\right)}^{1 + \exp\left(\mathrm{logn}\right)}\right)}^{1 - \frac{1}{1 + \exp\left(\mathrm{logn}\right)}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; van Genuchten Water-Retention Curve` |
| Parameters shown in results | `theta_r`, `theta_s`, `logalpha`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0; theta_s usually > theta_r |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_van_genuchten_retention.py` |

#### 0356. Smooth Brooks-Corey Retention Curve

$\begin{aligned} y ={}& \mathrm{theta\_r} \\ &{} + \frac{\mathrm{theta\_s} - \mathrm{theta\_r}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logentry}\right)}\right)}^{\exp\left(\mathrm{loglambda}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; Smooth Brooks-Corey Retention Curve` |
| Parameters shown in results | `theta_r`, `theta_s`, `logentry`, `loglambda` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_brooks_corey_smooth.py` |

#### 0357. Kosugi Lognormal Retention Curve

$\begin{aligned} y ={}& \mathrm{theta\_r} \\ &{} + \left(\mathrm{theta\_s} - \mathrm{theta\_r}\right)\,0.5\,\mathrm{erfc}\left(\frac{\ln\left(x\right) - \mathrm{logmedian}}{\sqrt{2}\,\exp\left(\mathrm{logsigma}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; Kosugi Lognormal Retention Curve` |
| Parameters shown in results | `theta_r`, `theta_s`, `logmedian`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_kosugi_retention.py` |

#### 0358. Simplified Fredlund-Xing Retention Curve

$\begin{aligned} y ={}& \mathrm{theta\_r} \\ &{} + \frac{\mathrm{theta\_s} - \mathrm{theta\_r}}{{\ln\left(\exp\left(1\right) + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logn}\right)}\right)}^{\exp\left(\mathrm{logm}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; Simplified Fredlund-Xing Retention Curve` |
| Parameters shown in results | `theta_r`, `theta_s`, `logscale`, `logn`, `logm` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_fredlund_xing_simplified.py` |

#### 0359. Horton Infiltration Capacity

$\begin{aligned} y ={}& \mathrm{final} \\ &{} + \left(\mathrm{initial} - \mathrm{final}\right)\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; Horton Infiltration Capacity` |
| Parameters shown in results | `final`, `initial`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_horton_infiltration.py` |

#### 0360. Philip Cumulative Infiltration

$y=\mathrm{offset} + \mathrm{sorptivity}\,\sqrt{x} + \mathrm{conductivity}\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; Philip Cumulative Infiltration` |
| Parameters shown in results | `offset`, `sorptivity`, `conductivity` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_philip_cumulative_infiltration.py` |

#### 0361. Smooth Green-Ampt Cumulative Infiltration

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \mathrm{conductivity}\,x \\ &{} + \mathrm{suction}\,\ln\left(1 + \frac{x}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; Smooth Green-Ampt Cumulative Infiltration` |
| Parameters shown in results | `offset`, `conductivity`, `suction`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_green_ampt_smooth.py` |

#### 0362. SCS-Type Runoff Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{{\max\left(x - \mathrm{threshold}, 0\right)}^{2}}{\max\left(x - \mathrm{threshold}, 0\right) + \exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; SCS-Type Runoff Response` |
| Parameters shown in results | `base`, `threshold`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= threshold |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_scs_runoff.py` |

#### 0363. Stage-Discharge Rating Curve

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \mathrm{coeff}\,{\max\left(x - \mathrm{stage0}, 0\right)}^{\exp\left(\mathrm{logpower}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; Stage-Discharge Rating Curve` |
| Parameters shown in results | `offset`, `coeff`, `stage0`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= stage0 |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_stage_discharge_rating.py` |

#### 0364. Nonlinear Reservoir Recession

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{initial}}{{\left(1 + \exp\left(\mathrm{logk}\right)\,x\right)}^{\exp\left(\mathrm{logpower}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; Nonlinear Reservoir Recession` |
| Parameters shown in results | `base`, `initial`, `logk`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_reservoir_recession.py` |

#### 0365. Nash Unit-Hydrograph Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; Nash Unit-Hydrograph Profile` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_nash_unit_hydrograph.py` |

#### 0366. Log-Pearson-Type Hydrograph Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{\ln\left(x\right) - \mathrm{logmedian}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{{x}^{\mathrm{skew}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Soil Water and Hydrology; Log-Pearson-Type Hydrograph Peak` |
| Parameters shown in results | `base`, `amp`, `logmedian`, `logsigma`, `skew` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_soil_water_and_hydrology_log_pearson_hydrograph.py` |

## Family 35: Coastal and Ocean Engineering

**Identifier:** `coastal_and_ocean_engineering`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Wave spectra, exceedance, attenuation, overtopping, sediment transport, and directional spreading.

#### 0367. Pierson-Moskowitz-Type Spectrum

$y=\mathrm{base} + \mathrm{alpha}\,{x}^{-5}\,\exp\left(-\mathrm{beta}\,{x}^{-4}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; Pierson-Moskowitz-Type Spectrum` |
| Parameters shown in results | `base`, `alpha`, `beta` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_coastal_and_ocean_engineering_pierson_moskowitz_spectrum.py` |

#### 0368. Bretschneider-Type Spectrum

$y=\mathrm{base} + \mathrm{scale}\,{x}^{-5}\,\exp\left(\frac{-\mathrm{shape}}{{x}^{4}}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; Bretschneider-Type Spectrum` |
| Parameters shown in results | `base`, `scale`, `shape` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_coastal_and_ocean_engineering_bretschneider_spectrum.py` |

#### 0369. JONSWAP-Like Enhanced Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{alpha}\,{x}^{-5}\,\exp\left(-\left(1.25\,{\mathrm{peak}}^{4}\right)\,{x}^{-4}\right)\,\exp\left(\mathrm{loggamma}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{peak}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; JONSWAP-Like Enhanced Spectrum` |
| Parameters shown in results | `base`, `alpha`, `loggamma`, `peak`, `logwidth` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_coastal_and_ocean_engineering_jonswap_like_spectrum.py` |

#### 0370. Rayleigh Wave-Height Exceedance

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; Rayleigh Wave-Height Exceedance` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_coastal_and_ocean_engineering_rayleigh_exceedance.py` |

#### 0371. Weibull Wave-Height Exceedance

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; Weibull Wave-Height Exceedance` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_coastal_and_ocean_engineering_weibull_wave_exceedance.py` |

#### 0372. Power-Exponential Overtopping Relation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{scale}\,\exp\left(-\exp\left(\mathrm{logdecay}\right)\,{x}^{\exp\left(\mathrm{logpower}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; Power-Exponential Overtopping Relation` |
| Parameters shown in results | `base`, `scale`, `logdecay`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_coastal_and_ocean_engineering_overtopping_power_exponential.py` |

#### 0373. Wave Attenuation with Geometric Spreading

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)}{\sqrt{1 + \exp\left(\mathrm{logspread}\right)\,x}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; Wave Attenuation with Geometric Spreading` |
| Parameters shown in results | `base`, `amp`, `logk`, `logspread` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_coastal_and_ocean_engineering_wave_attenuation_spreading.py` |

#### 0374. Hyperbolic Depth-Transition Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\tanh\left(\exp\left(\mathrm{logk}\right)\,x\right)}^{\exp\left(\mathrm{logpower}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; Hyperbolic Depth-Transition Curve` |
| Parameters shown in results | `base`, `amp`, `logk`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_coastal_and_ocean_engineering_depth_transition.py` |

#### 0375. Threshold Sediment-Transport Saturation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{coeff}\,{\max\left(x - \mathrm{threshold}, 0\right)}^{\exp\left(\mathrm{logpower}\right)}}{1 + \exp\left(\mathrm{logdrag}\right)\,\max\left(x - \mathrm{threshold}, 0\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; Threshold Sediment-Transport Saturation` |
| Parameters shown in results | `base`, `coeff`, `threshold`, `logpower`, `logdrag` |
| Parameter count | 5 |
| Valid input domain | x >= threshold; denominator positive |
| Notes | The saturation-drag coefficient is positive. |
| Python file | `ext_coastal_and_ocean_engineering_sediment_transport_saturation.py` |

#### 0376. Armour-Damage Accumulation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{capacity}\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; Armour-Damage Accumulation` |
| Parameters shown in results | `base`, `capacity`, `logtau`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_coastal_and_ocean_engineering_armour_damage_accumulation.py` |

#### 0377. Damped Wave-Setup Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x + \mathrm{phase}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; Damped Wave-Setup Profile` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logomega`, `phase` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Frequency is represented by a positive transformed parameter. |
| Python file | `ext_coastal_and_ocean_engineering_wave_setup_profile.py` |

#### 0378. Directional Cosine-Power Spreading

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\max\left(\cos\left(x - \mathrm{center}\right), 0\right)}^{\exp\left(\mathrm{logpower}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Coastal and Ocean Engineering; Directional Cosine-Power Spreading` |
| Parameters shown in results | `base`, `amp`, `center`, `logpower` |
| Parameter count | 4 |
| Valid input domain | all real x; angular x usually in radians |
| Notes | — |
| Python file | `ext_coastal_and_ocean_engineering_directional_cosine_spreading.py` |

## Family 36: Viscoelastic Relaxation and Creep

**Identifier:** `viscoelastic_relaxation_and_creep`  
**Classification:** General scientific/engineering family  
**Models:** 12  
**Scope:** Classical, fractional, dielectric-analogue, and multi-element relaxation and creep responses.

#### 0379. Maxwell Stress Relaxation

$y=\mathrm{equilibrium} + \mathrm{modulus}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Maxwell Stress Relaxation` |
| Parameters shown in results | `equilibrium`, `modulus`, `logtau` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_viscoelastic_relaxation_and_creep_maxwell_relaxation.py` |

#### 0380. Kelvin-Voigt Creep Compliance

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \mathrm{compliance}\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Kelvin-Voigt Creep Compliance` |
| Parameters shown in results | `offset`, `compliance`, `logtau` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_viscoelastic_relaxation_and_creep_kelvin_voigt_creep.py` |

#### 0381. Standard Linear Solid Relaxation

$\begin{aligned} y ={}& \mathrm{equilibrium} \\ &{} + \mathrm{fast}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logtau1}\right)}\right) \\ &{} + \mathrm{slow}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logtau2}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Standard Linear Solid Relaxation` |
| Parameters shown in results | `equilibrium`, `fast`, `slow`, `logtau1`, `logtau2` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_viscoelastic_relaxation_and_creep_standard_linear_solid_relaxation.py` |

#### 0382. Standard Linear Solid Creep

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \mathrm{instant} \\ &{} + \mathrm{delayed}\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Standard Linear Solid Creep` |
| Parameters shown in results | `offset`, `instant`, `delayed`, `logtau` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_viscoelastic_relaxation_and_creep_standard_linear_solid_creep.py` |

#### 0383. Burgers Creep Compliance

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \mathrm{instant} \\ &{} + \mathrm{viscous}\,x \\ &{} + \mathrm{delayed}\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Burgers Creep Compliance` |
| Parameters shown in results | `offset`, `instant`, `viscous`, `delayed`, `logtau` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_viscoelastic_relaxation_and_creep_burgers_creep.py` |

#### 0384. Andrade Creep Law

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \mathrm{elastic} \\ &{} + \mathrm{primary}\,{x}^{\exp\left(\mathrm{logpower}\right)} \\ &{} + \mathrm{secondary}\,x \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Andrade Creep Law` |
| Parameters shown in results | `offset`, `elastic`, `primary`, `logpower`, `secondary` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_viscoelastic_relaxation_and_creep_andrade_creep.py` |

#### 0385. Fractional Maxwell Relaxation

$\begin{aligned} y ={}& \mathrm{equilibrium} \\ &{} + \frac{\mathrm{modulus}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logalpha}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Fractional Maxwell Relaxation` |
| Parameters shown in results | `equilibrium`, `modulus`, `logtau`, `logalpha` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_viscoelastic_relaxation_and_creep_fractional_maxwell.py` |

#### 0386. Cole-Cole Storage Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{delta}\,\left(1 + {\left(x\,\exp\left(\mathrm{logtau}\right)\right)}^{\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}\,\cos\left(\frac{\pi\,\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}{2}\right)\right)}{1 + 2\,{\left(x\,\exp\left(\mathrm{logtau}\right)\right)}^{\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}\,\cos\left(\frac{\pi\,\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}{2}\right) + {\left(x\,\exp\left(\mathrm{logtau}\right)\right)}^{2\,\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Cole-Cole Storage Response` |
| Parameters shown in results | `base`, `delta`, `logtau`, `rawalpha` |
| Parameter count | 4 |
| Valid input domain | x >= 0; 0 < alpha < 1 |
| Notes | — |
| Python file | `ext_viscoelastic_relaxation_and_creep_cole_cole_storage.py` |

#### 0387. Cole-Cole Loss Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{delta}\,{\left(x\,\exp\left(\mathrm{logtau}\right)\right)}^{\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}\,\sin\left(\frac{\pi\,\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}{2}\right)}{1 + 2\,{\left(x\,\exp\left(\mathrm{logtau}\right)\right)}^{\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}\,\cos\left(\frac{\pi\,\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}{2}\right) + {\left(x\,\exp\left(\mathrm{logtau}\right)\right)}^{2\,\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Cole-Cole Loss Response` |
| Parameters shown in results | `base`, `delta`, `logtau`, `rawalpha` |
| Parameter count | 4 |
| Valid input domain | x >= 0; 0 < alpha < 1 |
| Notes | — |
| Python file | `ext_viscoelastic_relaxation_and_creep_cole_cole_loss.py` |

#### 0388. Cole-Davidson Magnitude

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 + {\left(x\,\exp\left(\mathrm{logtau}\right)\right)}^{2}\right)}^{\frac{\exp\left(\mathrm{logbeta}\right)}{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Cole-Davidson Magnitude` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logbeta` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_viscoelastic_relaxation_and_creep_cole_davidson_magnitude.py` |

#### 0389. Havriliak-Negami Magnitude

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 + 2\,{\left(x\,\exp\left(\mathrm{logtau}\right)\right)}^{\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}\,\cos\left(\frac{\pi\,\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}{2}\right) + {\left(x\,\exp\left(\mathrm{logtau}\right)\right)}^{2\,\frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}}\right)}^{\frac{\exp\left(\mathrm{logbeta}\right)}{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Havriliak-Negami Magnitude` |
| Parameters shown in results | `base`, `amp`, `logtau`, `rawalpha`, `logbeta` |
| Parameter count | 5 |
| Valid input domain | x >= 0; 0 < alpha < 1 |
| Notes | — |
| Python file | `ext_viscoelastic_relaxation_and_creep_havriliak_negami_magnitude.py` |

#### 0390. Two-Term Kelvin Chain

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \mathrm{j1}\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logtau1}\right)}\right)\right) \\ &{} + \mathrm{j2}\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logtau1}\right)}\right)\right) \\ &{} + \mathrm{viscous}\,x \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Viscoelastic Relaxation and Creep; Two-Term Kelvin Chain` |
| Parameters shown in results | `offset`, `j1`, `j2`, `logtau1`, `viscous` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_viscoelastic_relaxation_and_creep_generalized_kelvin_chain.py` |

## Family 37: Electrochemical and Battery

**Identifier:** `electrochemical_and_battery`  
**Classification:** General scientific/engineering family  
**Models:** 11  
**Scope:** Electrode kinetics, transient current, impedance scaling, and battery charge-discharge relations.

#### 0391. Symmetric Butler-Volmer Current

$y=\mathrm{base} + 2\,\mathrm{i0}\,\sinh\left(\mathrm{alpha}\,\left(x - \mathrm{equilibrium}\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Electrochemical and Battery; Symmetric Butler-Volmer Current` |
| Parameters shown in results | `base`, `i0`, `alpha`, `equilibrium` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_electrochemical_and_battery_symmetric_butler_volmer.py` |

#### 0392. Asymmetric Butler-Volmer Current

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{i0}\,\left(\exp\left(\mathrm{alpha\_a}\,\left(x - \mathrm{equilibrium}\right)\right) - \exp\left(-\mathrm{alpha\_c}\,\left(x - \mathrm{equilibrium}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Electrochemical and Battery; Asymmetric Butler-Volmer Current` |
| Parameters shown in results | `base`, `i0`, `alpha_a`, `alpha_c`, `equilibrium` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_electrochemical_and_battery_asymmetric_butler_volmer.py` |

#### 0393. Anodic Tafel Branch

$y=\mathrm{base} + \mathrm{i0}\,\exp\left(\mathrm{slope}\,\left(x - \mathrm{equilibrium}\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Electrochemical and Battery; Anodic Tafel Branch` |
| Parameters shown in results | `base`, `i0`, `slope`, `equilibrium` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_electrochemical_and_battery_anodic_tafel.py` |

#### 0394. Cathodic Tafel Branch

$y=\mathrm{base} - \mathrm{i0}\,\exp\left(-\mathrm{slope}\,\left(x - \mathrm{equilibrium}\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Electrochemical and Battery; Cathodic Tafel Branch` |
| Parameters shown in results | `base`, `i0`, `slope`, `equilibrium` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_electrochemical_and_battery_cathodic_tafel.py` |

#### 0395. Marcus-Like Electron-Transfer Current

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-\left({\left(x - \mathrm{equilibrium} + \exp\left(\mathrm{logreorg}\right)\right)}^{2}\right)}{4\,\exp\left(\mathrm{logreorg}\right)\,\exp\left(\mathrm{logthermal}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Electrochemical and Battery; Marcus-Like Electron-Transfer Current` |
| Parameters shown in results | `base`, `amp`, `equilibrium`, `logreorg`, `logthermal` |
| Parameter count | 5 |
| Valid input domain | all real x; positive reorganization and thermal scales |
| Notes | — |
| Python file | `ext_electrochemical_and_battery_marcus_like_current.py` |

#### 0396. Cottrell-Type Current Transient

$y=\mathrm{base} + \frac{\mathrm{amp}}{\sqrt{x + \exp\left(\mathrm{logshift}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Electrochemical and Battery; Cottrell-Type Current Transient` |
| Parameters shown in results | `base`, `amp`, `logshift` |
| Parameter count | 3 |
| Valid input domain | x + shift > 0 |
| Notes | — |
| Python file | `ext_electrochemical_and_battery_cottrell_transient.py` |

#### 0397. Warburg Impedance Magnitude

$y=\mathrm{base} + \frac{\mathrm{amp}}{\sqrt{x}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Electrochemical and Battery; Warburg Impedance Magnitude` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_electrochemical_and_battery_warburg_magnitude.py` |

#### 0398. RC Charging Response

$\begin{aligned} y ={}& \mathrm{initial} \\ &{} + \left(\mathrm{final} - \mathrm{initial}\right)\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Electrochemical and Battery; RC Charging Response` |
| Parameters shown in results | `initial`, `final`, `logtau` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_electrochemical_and_battery_rc_charging.py` |

#### 0399. Empirical Battery Discharge Curve

$y=\mathrm{voltage0} - \mathrm{slope}\,x - \mathrm{drop}\,\exp\left(\mathrm{rate}\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Electrochemical and Battery; Empirical Battery Discharge Curve` |
| Parameters shown in results | `voltage0`, `slope`, `drop`, `rate` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_electrochemical_and_battery_battery_discharge_empirical.py` |

#### 0400. Shepherd-Type Discharge Curve

$\begin{aligned} y ={}& \mathrm{voltage0} \\ &{} - \mathrm{slope}\,x \\ &{} - \frac{\mathrm{polarization}\,x}{\mathrm{capacity} - x + \exp\left(\mathrm{logsoft}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Electrochemical and Battery; Shepherd-Type Discharge Curve` |
| Parameters shown in results | `voltage0`, `slope`, `polarization`, `capacity`, `logsoft` |
| Parameter count | 5 |
| Valid input domain | x < capacity + soft |
| Notes | — |
| Python file | `ext_electrochemical_and_battery_shepherd_discharge.py` |

#### 0401. Peukert Capacity Relation

$y=\mathrm{base} + \mathrm{capacity}\,{x}^{-\exp\left(\mathrm{logexponent}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Electrochemical and Battery; Peukert Capacity Relation` |
| Parameters shown in results | `base`, `capacity`, `logexponent` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_electrochemical_and_battery_peukert_capacity.py` |

## Family 38: Chromatography and Separation

**Identifier:** `chromatography_and_separation`  
**Classification:** General scientific/engineering family  
**Models:** 11  
**Scope:** Asymmetric chromatographic peaks, breakthrough curves, residence-time profiles, and plate-height equations.

#### 0402. Exponentially Modified Gaussian Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(\mathrm{lograte}\right)}{2}\,\exp\left(\frac{\exp\left(\mathrm{lograte}\right)}{2}\,\left(2\,\mathrm{mu} + \exp\left(\mathrm{lograte}\right)\,\exp\left(2\,\mathrm{logsigma}\right) - 2\,x\right)\right)\,\mathrm{erfc}\left(\frac{\mathrm{mu} + \exp\left(\mathrm{lograte}\right)\,\exp\left(2\,\mathrm{logsigma}\right) - x}{\sqrt{2}\,\exp\left(\mathrm{logsigma}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Chromatography and Separation; Exponentially Modified Gaussian Peak` |
| Parameters shown in results | `base`, `amp`, `lograte`, `mu`, `logsigma` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_chromatography_and_separation_exponentially_modified_gaussian.py` |

#### 0403. Smooth Bi-Gaussian Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)\,\left(1 + 0.95\,\tanh\left(\mathrm{rawskew}\right)\,\tanh\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Chromatography and Separation; Smooth Bi-Gaussian Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma`, `rawskew` |
| Parameter count | 5 |
| Valid input domain | denominator positive; typically;skew&#124; < 1 |
| Notes | The local width remains positive across the profile. |
| Python file | `ext_chromatography_and_separation_smooth_bigaussian.py` |

#### 0404. Modified Fraser-Suzuki Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\ln\left(2\right)\,{\left(\frac{\ln\left(1 + \exp\left(\frac{\mathrm{skew}\,\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logwidth}\right)}\right)\right)}{\mathrm{skew}} - \frac{\ln\left(2\right)}{\mathrm{skew}}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Chromatography and Separation; Modified Fraser-Suzuki Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logwidth`, `skew` |
| Parameter count | 5 |
| Valid input domain | skew != 0 |
| Notes | — |
| Python file | `ext_chromatography_and_separation_modified_fraser_suzuki.py` |

#### 0405. Tailing Gaussian Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2} - \exp\left(\mathrm{logtail}\right)\,\max\left(x - \mathrm{mu}, 0\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Chromatography and Separation; Tailing Gaussian Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma`, `logtail` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_chromatography_and_separation_tailing_gaussian.py` |

#### 0406. Fronting Gaussian Peak

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2} - \exp\left(\mathrm{logfront}\right)\,\max\left(\mathrm{mu} - x, 0\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Chromatography and Separation; Fronting Gaussian Peak` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma`, `logfront` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_chromatography_and_separation_fronting_gaussian.py` |

#### 0407. van Deemter Plate-Height Curve

$y=a + \frac{b}{x} + c\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Chromatography and Separation; van Deemter Plate-Height Curve` |
| Parameters shown in results | `a`, `b`, `c` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_chromatography_and_separation_van_deemter.py` |

#### 0408. Knox Plate-Height Curve

$y=a + \frac{b}{{x}^{\frac{1}{3}}} + c\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Chromatography and Separation; Knox Plate-Height Curve` |
| Parameters shown in results | `a`, `b`, `c` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_chromatography_and_separation_knox_plate_height.py` |

#### 0409. Golay-Type Plate-Height Curve

$y=a + \frac{b}{x} + c\,x + d\,{x}^{2}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Chromatography and Separation; Golay-Type Plate-Height Curve` |
| Parameters shown in results | `a`, `b`, `c`, `d` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_chromatography_and_separation_golay_plate_height.py` |

#### 0410. Skewed Logistic Breakthrough

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 + \exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)\right)}^{\exp\left(\mathrm{lognu}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Chromatography and Separation; Skewed Logistic Breakthrough` |
| Parameters shown in results | `base`, `amp`, `logk`, `x0`, `lognu` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_chromatography_and_separation_skew_breakthrough.py` |

#### 0411. Error-Function Breakthrough

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(1 + \mathrm{erf}\left(\frac{x - \mathrm{x0}}{\exp\left(\mathrm{logwidth}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Chromatography and Separation; Error-Function Breakthrough` |
| Parameters shown in results | `base`, `amp`, `x0`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_chromatography_and_separation_erf_breakthrough.py` |

#### 0412. Gamma Residence-Time Distribution

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logshape}\right) - 1}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Chromatography and Separation; Gamma Residence-Time Distribution` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_chromatography_and_separation_gamma_residence_time.py` |

## Family 39: Turbulence, Boundary Layer, and Flow

**Identifier:** `turbulence_boundary_layer_and_flow`  
**Classification:** General scientific/engineering family  
**Models:** 11  
**Scope:** Wall laws, boundary layers, wakes, jets, turbulence profiles, and friction correlations.

#### 0413. Log-Law Velocity Profile

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \frac{\mathrm{ustar}}{\mathrm{kappa}}\,\ln\left(1 + \frac{x}{\exp\left(\mathrm{logroughness}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Turbulence, Boundary Layer, and Flow; Log-Law Velocity Profile` |
| Parameters shown in results | `offset`, `ustar`, `kappa`, `logroughness` |
| Parameter count | 4 |
| Valid input domain | x >= 0; kappa nonzero |
| Notes | — |
| Python file | `ext_turbulence_boundary_layer_and_flow_log_law_velocity.py` |

#### 0414. Saturating Power-Law Boundary Layer

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \frac{\mathrm{freestream}\,{\left(\frac{x}{\exp\left(\mathrm{logthickness}\right)}\right)}^{\exp\left(\mathrm{logpower}\right)}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logthickness}\right)}\right)}^{\exp\left(\mathrm{logpower}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Turbulence, Boundary Layer, and Flow; Saturating Power-Law Boundary Layer` |
| Parameters shown in results | `offset`, `freestream`, `logthickness`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_turbulence_boundary_layer_and_flow_power_boundary_layer.py` |

#### 0415. Generalized Exponential Boundary Layer

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \mathrm{freestream}\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logthickness}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Turbulence, Boundary Layer, and Flow; Generalized Exponential Boundary Layer` |
| Parameters shown in results | `offset`, `freestream`, `logthickness`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_turbulence_boundary_layer_and_flow_exponential_boundary_layer.py` |

#### 0416. Error-Function Mixing Layer

$\begin{aligned} y ={}& \mathrm{mid} \\ &{} + \mathrm{amp}\,\mathrm{erf}\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Turbulence, Boundary Layer, and Flow; Error-Function Mixing Layer` |
| Parameters shown in results | `mid`, `amp`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_turbulence_boundary_layer_and_flow_erf_mixing_layer.py` |

#### 0417. Gaussian Wake-Defect Profile

$\begin{aligned} y ={}& \mathrm{freestream} \\ &{} - \mathrm{defect}\,\exp\left(-0.5\,{\left(\frac{x}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Turbulence, Boundary Layer, and Flow; Gaussian Wake-Defect Profile` |
| Parameters shown in results | `freestream`, `defect`, `logwidth` |
| Parameter count | 3 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_turbulence_boundary_layer_and_flow_wake_defect.py` |

#### 0418. Jet Centerline Velocity Decay

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{velocity}}{{\left(1 + \frac{x}{\exp\left(\mathrm{loglength}\right)}\right)}^{\exp\left(\mathrm{logpower}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Turbulence, Boundary Layer, and Flow; Jet Centerline Velocity Decay` |
| Parameters shown in results | `base`, `velocity`, `loglength`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_turbulence_boundary_layer_and_flow_jet_centerline_decay.py` |

#### 0419. Turbulent Kinetic-Energy Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{loga}\right)}\,\exp\left(\frac{-\exp\left(\mathrm{logb}\right)\,x}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Turbulence, Boundary Layer, and Flow; Turbulent Kinetic-Energy Profile` |
| Parameters shown in results | `base`, `amp`, `logscale`, `loga`, `logb` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_turbulence_boundary_layer_and_flow_turbulent_kinetic_energy.py` |

#### 0420. Smooth Viscous-to-Log-Law Blend

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \frac{\mathrm{linear}\,x}{1 + {\left(\frac{x}{\exp\left(\mathrm{logtransition}\right)}\right)}^{\exp\left(\mathrm{logpower}\right)}} \\ &{} + \frac{\mathrm{logamp}\,\ln\left(1 + \frac{x}{\exp\left(\mathrm{logtransition} - 2.30258509299\right)}\right)\,{\left(\frac{x}{\exp\left(\mathrm{logtransition}\right)}\right)}^{\exp\left(\mathrm{logpower}\right)}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logtransition}\right)}\right)}^{\exp\left(\mathrm{logpower}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Turbulence, Boundary Layer, and Flow; Smooth Viscous-to-Log-Law Blend` |
| Parameters shown in results | `offset`, `linear`, `logamp`, `logtransition`, `logpower` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_turbulence_boundary_layer_and_flow_smooth_viscous_log_blend.py` |

#### 0421. Explicit Logarithmic Friction-Factor Approximation

$y=\mathrm{base} + \frac{1}{{\left(a\,\ln\left(x\right) + b\right)}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Turbulence, Boundary Layer, and Flow; Explicit Logarithmic Friction-Factor Approximation` |
| Parameters shown in results | `base`, `a`, `b` |
| Parameter count | 3 |
| Valid input domain | x > 1; denominator nonzero |
| Notes | — |
| Python file | `ext_turbulence_boundary_layer_and_flow_explicit_friction_factor.py` |

#### 0422. Drag-Crisis Sigmoid

$\begin{aligned} y ={}& \mathrm{low} \\ &{} + \frac{\mathrm{high} - \mathrm{low}}{1 + \exp\left(-\exp\left(\mathrm{logk}\right)\,\left(\ln\left(x\right) - \mathrm{logx0}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Turbulence, Boundary Layer, and Flow; Drag-Crisis Sigmoid` |
| Parameters shown in results | `low`, `high`, `logk`, `logx0` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_turbulence_boundary_layer_and_flow_drag_crisis_sigmoid.py` |

#### 0423. Open-Channel Velocity-Defect Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{surface} \\ &{} - \mathrm{defect}\,{\left(1 - x\right)}^{\exp\left(\mathrm{logpower}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Turbulence, Boundary Layer, and Flow; Open-Channel Velocity-Defect Profile` |
| Parameters shown in results | `base`, `surface`, `defect`, `logpower` |
| Parameter count | 4 |
| Valid input domain | 0 <= x <= 1 |
| Notes | — |
| Python file | `ext_turbulence_boundary_layer_and_flow_open_channel_velocity_defect.py` |

## Family 40: Fracture, Damage, and Creep

**Identifier:** `fracture_damage_and_creep`  
**Classification:** General scientific/engineering family  
**Models:** 11  
**Scope:** Fatigue-life, crack-growth, damage-evolution, and creep-deformation regressions.

#### 0424. Threshold Paris Crack-Growth Law

$y=\mathrm{base} + c\,{\max\left(x - \mathrm{threshold}, 0\right)}^{\exp\left(\mathrm{logm}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Fracture, Damage, and Creep; Threshold Paris Crack-Growth Law` |
| Parameters shown in results | `base`, `c`, `threshold`, `logm` |
| Parameter count | 4 |
| Valid input domain | x >= threshold |
| Notes | — |
| Python file | `ext_fracture_damage_and_creep_paris_law_threshold.py` |

#### 0425. Forman Crack-Growth Relation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{c\,{\max\left(x - \mathrm{threshold}, 0\right)}^{\exp\left(\mathrm{logm}\right)}}{1 - \frac{x}{\mathrm{critical}} + \exp\left(-6\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Fracture, Damage, and Creep; Forman Crack-Growth Relation` |
| Parameters shown in results | `base`, `c`, `threshold`, `logm`, `critical` |
| Parameter count | 5 |
| Valid input domain | denominator positive; critical above fitted x range |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_fracture_damage_and_creep_forman_crack_growth.py` |

#### 0426. Basquin Stress-Life Relation

$y=\mathrm{base} + \mathrm{strength}\,{x}^{-\exp\left(\mathrm{logb}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Fracture, Damage, and Creep; Basquin Stress-Life Relation` |
| Parameters shown in results | `base`, `strength`, `logb` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_fracture_damage_and_creep_basquin_fatigue.py` |

#### 0427. Coffin-Manson Strain-Life Relation

$y=\mathrm{base} + \mathrm{ductility}\,{x}^{-\exp\left(\mathrm{logc}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Fracture, Damage, and Creep; Coffin-Manson Strain-Life Relation` |
| Parameters shown in results | `base`, `ductility`, `logc` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_fracture_damage_and_creep_coffin_manson.py` |

#### 0428. Combined Elastic-Plastic Strain-Life Relation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{elastic}\,{x}^{-\exp\left(\mathrm{logb}\right)} \\ &{} + \mathrm{plastic}\,{x}^{-\exp\left(\mathrm{logc}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Fracture, Damage, and Creep; Combined Elastic-Plastic Strain-Life Relation` |
| Parameters shown in results | `base`, `elastic`, `plastic`, `logb`, `logc` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_fracture_damage_and_creep_combined_strain_life.py` |

#### 0429. Norton Creep Law

$y=\mathrm{base} + \mathrm{coeff}\,{x}^{\exp\left(\mathrm{logexponent}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Fracture, Damage, and Creep; Norton Creep Law` |
| Parameters shown in results | `base`, `coeff`, `logexponent` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_fracture_damage_and_creep_norton_creep.py` |

#### 0430. Andrade Creep Strain

$y=\mathrm{base} + \mathrm{primary}\,{x}^{\exp\left(\mathrm{logpower}\right)} + \mathrm{steady}\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Fracture, Damage, and Creep; Andrade Creep Strain` |
| Parameters shown in results | `base`, `primary`, `logpower`, `steady` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_fracture_damage_and_creep_andrade_creep_strain.py` |

#### 0431. Primary-Secondary-Tertiary Creep

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{primary}\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logtau}\right)}\right)\right) \\ &{} + \mathrm{steady}\,x \\ &{} + 0.5\,\mathrm{primary}\,\exp\left(\mathrm{rate}\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Fracture, Damage, and Creep; Primary-Secondary-Tertiary Creep` |
| Parameters shown in results | `base`, `primary`, `logtau`, `steady`, `rate` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_fracture_damage_and_creep_three_stage_creep.py` |

#### 0432. Kachanov-Type Damage Evolution

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\max\left(1 - \frac{x}{\exp\left(\mathrm{loglife}\right)}, 1e-08\right)}^{\exp\left(\mathrm{logpower}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Fracture, Damage, and Creep; Kachanov-Type Damage Evolution` |
| Parameters shown in results | `base`, `amp`, `loglife`, `logpower` |
| Parameter count | 4 |
| Valid input domain | 0 <= x < life |
| Notes | — |
| Python file | `ext_fracture_damage_and_creep_kachanov_damage.py` |

#### 0433. Weibull Damage Evolution

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{loglife}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Fracture, Damage, and Creep; Weibull Damage Evolution` |
| Parameters shown in results | `base`, `amp`, `loglife`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_fracture_damage_and_creep_weibull_damage.py` |

#### 0434. Creep-Rupture Inverse-Power Life

$y=\mathrm{base} + \mathrm{life}\,{x}^{-\exp\left(\mathrm{logexponent}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Fracture, Damage, and Creep; Creep-Rupture Inverse-Power Life` |
| Parameters shown in results | `base`, `life`, `logexponent` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_fracture_damage_and_creep_creep_rupture_inverse_power.py` |

## Family 41: Optical Spectroscopy and Line Shapes

**Identifier:** `optical_spectroscopy_and_lineshapes`  
**Classification:** General scientific/engineering family  
**Models:** 11  
**Scope:** Fano, dispersive, derivative, diffraction, interference, absorption-edge, and asymmetric spectral profiles.

#### 0435. Fano Resonance Line Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\left(q + \frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}}{1 + {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Optical Spectroscopy and Line Shapes; Fano Resonance Line Shape` |
| Parameters shown in results | `base`, `amp`, `q`, `center`, `logwidth` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_optical_spectroscopy_and_lineshapes_fano_resonance.py` |

#### 0436. Dispersive Lorentzian Line Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}}{1 + {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Optical Spectroscopy and Line Shapes; Dispersive Lorentzian Line Shape` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_optical_spectroscopy_and_lineshapes_dispersive_lorentzian.py` |

#### 0437. First Derivative of Gaussian

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(x - \mathrm{center}\right)}{\exp\left(2\,\mathrm{logsigma}\right)}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Optical Spectroscopy and Line Shapes; First Derivative of Gaussian` |
| Parameters shown in results | `base`, `amp`, `center`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_optical_spectroscopy_and_lineshapes_gaussian_derivative.py` |

#### 0438. First Derivative of Lorentzian

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\frac{\mathrm{amp}\,\left(x - \mathrm{center}\right)}{\exp\left(2\,\mathrm{loggamma}\right)}}{{\left(1 + {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{loggamma}\right)}\right)}^{2}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Optical Spectroscopy and Line Shapes; First Derivative of Lorentzian` |
| Parameters shown in results | `base`, `amp`, `center`, `loggamma` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_optical_spectroscopy_and_lineshapes_lorentzian_derivative.py` |

#### 0439. Sinc-Squared Diffraction Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{\sin\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}{\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)} + 1e-08}\right)}^{2} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Optical Spectroscopy and Line Shapes; Sinc-Squared Diffraction Profile` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_optical_spectroscopy_and_lineshapes_sinc_squared_diffraction.py` |

#### 0440. Airy-Like Interference Fringe

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \exp\left(\mathrm{logfinesse}\right)\,{\sin\left(\mathrm{phase} + \mathrm{omega}\,x\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Optical Spectroscopy and Line Shapes; Airy-Like Interference Fringe` |
| Parameters shown in results | `base`, `amp`, `logfinesse`, `phase`, `omega` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_optical_spectroscopy_and_lineshapes_airy_like_fringe.py` |

#### 0441. Beer-Lambert Attenuation with Scatter

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{incident}\,\exp\left(-\exp\left(\mathrm{logabsorb}\right)\,x\right) \\ &{} + \mathrm{scatter}\,x \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Optical Spectroscopy and Line Shapes; Beer-Lambert Attenuation with Scatter` |
| Parameters shown in results | `base`, `incident`, `logabsorb`, `scatter` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_optical_spectroscopy_and_lineshapes_beer_lambert_scatter.py` |

#### 0442. Urbach Exponential Tail

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{x - \mathrm{edge}}{\exp\left(\mathrm{logenergy}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Optical Spectroscopy and Line Shapes; Urbach Exponential Tail` |
| Parameters shown in results | `base`, `amp`, `edge`, `logenergy` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_optical_spectroscopy_and_lineshapes_urbach_tail.py` |

#### 0443. Tauc Direct-Transition Edge

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\sqrt{\max\left(x - \mathrm{edge}, 0\right)}}{x + \exp\left(\mathrm{logsoft}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Optical Spectroscopy and Line Shapes; Tauc Direct-Transition Edge` |
| Parameters shown in results | `base`, `amp`, `edge`, `logsoft` |
| Parameter count | 4 |
| Valid input domain | x >= 0; denominator positive |
| Notes | — |
| Python file | `ext_optical_spectroscopy_and_lineshapes_tauc_direct.py` |

#### 0444. Tauc Indirect-Transition Edge

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\max\left(x - \mathrm{edge}, 0\right)}^{2}}{x + \exp\left(\mathrm{logsoft}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Optical Spectroscopy and Line Shapes; Tauc Indirect-Transition Edge` |
| Parameters shown in results | `base`, `amp`, `edge`, `logsoft` |
| Parameter count | 4 |
| Valid input domain | x >= 0; denominator positive |
| Notes | — |
| Python file | `ext_optical_spectroscopy_and_lineshapes_tauc_indirect.py` |

#### 0445. Doniach-Sunjic-Type Asymmetric Line

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\cos\left(\left(1 - \mathrm{alpha}\right)\,\arctan\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)\right)}{{\left(\exp\left(2\,\mathrm{logwidth}\right) + {\left(x - \mathrm{center}\right)}^{2}\right)}^{\frac{1 - \mathrm{alpha}}{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Optical Spectroscopy and Line Shapes; Doniach-Sunjic-Type Asymmetric Line` |
| Parameters shown in results | `base`, `amp`, `alpha`, `center`, `logwidth` |
| Parameter count | 5 |
| Valid input domain | typically 0 <= alpha < 1 |
| Notes | — |
| Python file | `ext_optical_spectroscopy_and_lineshapes_doniach_sunjic_approx.py` |

## Family 42: Learning, Performance, and Queueing

**Identifier:** `learning_performance_and_queueing`  
**Classification:** General scientific/engineering family  
**Models:** 11  
**Scope:** Learning curves, acquisition and forgetting, utilization delays, throughput, and queue response models.

#### 0446. DeJong Learning Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{initial}\,\left(\mathrm{floor} + \left(1 - \mathrm{floor}\right)\,{x}^{-\exp\left(\mathrm{logb}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Learning, Performance, and Queueing; DeJong Learning Curve` |
| Parameters shown in results | `base`, `initial`, `floor`, `logb` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_learning_performance_and_queueing_de_jong_learning.py` |

#### 0447. Stanford-B Learning Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{initial}\,{\left(x + \exp\left(\mathrm{logmemory}\right)\right)}^{-\exp\left(\mathrm{logb}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Learning, Performance, and Queueing; Stanford-B Learning Curve` |
| Parameters shown in results | `base`, `initial`, `logmemory`, `logb` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_learning_performance_and_queueing_stanford_b_learning.py` |

#### 0448. Power Learning with Plateau

$\begin{aligned} y ={}& \mathrm{plateau} \\ &{} + \left(\mathrm{initial} - \mathrm{plateau}\right)\,{x}^{-\exp\left(\mathrm{logb}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Learning, Performance, and Queueing; Power Learning with Plateau` |
| Parameters shown in results | `plateau`, `initial`, `logb` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_learning_performance_and_queueing_learning_with_plateau.py` |

#### 0449. Learning-Forgetting Balance

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{learn}\,{x}^{-\exp\left(\mathrm{logb}\right)} \\ &{} + \mathrm{forget}\,{x}^{\exp\left(\mathrm{logc}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Learning, Performance, and Queueing; Learning-Forgetting Balance` |
| Parameters shown in results | `base`, `learn`, `forget`, `logb`, `logc` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_learning_performance_and_queueing_learning_forgetting_balance.py` |

#### 0450. Hyperbolic Skill Acquisition

$y=\mathrm{base} + \frac{\mathrm{capacity}\,x}{\exp\left(\mathrm{logtau}\right) + x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Learning, Performance, and Queueing; Hyperbolic Skill Acquisition` |
| Parameters shown in results | `base`, `capacity`, `logtau` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_learning_performance_and_queueing_hyperbolic_skill_acquisition.py` |

#### 0451. Dual-Process Skill Acquisition

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{a1}\,\left(1 - \exp\left(-\exp\left(\mathrm{logk1}\right)\,x\right)\right) \\ &{} + \mathrm{a2}\,\left(1 - \exp\left(-\exp\left(\mathrm{logk2}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Learning, Performance, and Queueing; Dual-Process Skill Acquisition` |
| Parameters shown in results | `base`, `a1`, `a2`, `logk1`, `logk2` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_learning_performance_and_queueing_dual_process_acquisition.py` |

#### 0452. M/M/1 Waiting-Time Hyperbola

$y=\mathrm{base} + \frac{\mathrm{scale}}{\mathrm{capacity} - x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Learning, Performance, and Queueing; M/M/1 Waiting-Time Hyperbola` |
| Parameters shown in results | `base`, `scale`, `capacity` |
| Parameter count | 3 |
| Valid input domain | 0 <= x < capacity |
| Notes | — |
| Python file | `ext_learning_performance_and_queueing_mm1_waiting_time.py` |

#### 0453. Utilization-Delay Curve

$y=\mathrm{base} + \frac{\mathrm{scale}\,x}{1 - x + \exp\left(\mathrm{logsoft}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Learning, Performance, and Queueing; Utilization-Delay Curve` |
| Parameters shown in results | `base`, `scale`, `logsoft` |
| Parameter count | 3 |
| Valid input domain | 0 <= x < 1 + soft |
| Notes | — |
| Python file | `ext_learning_performance_and_queueing_utilization_delay.py` |

#### 0454. Saturating Throughput Curve

$y=\mathrm{base} + \frac{\mathrm{capacity}\,x}{\exp\left(\mathrm{logscale}\right) + x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Learning, Performance, and Queueing; Saturating Throughput Curve` |
| Parameters shown in results | `base`, `capacity`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_learning_performance_and_queueing_saturating_throughput.py` |

#### 0455. Queue-Abandonment Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{arrival}\,\exp\left(-\exp\left(\mathrm{logpatience}\right)\,x\right)}{\exp\left(\mathrm{logservice}\right) + x} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Learning, Performance, and Queueing; Queue-Abandonment Response` |
| Parameters shown in results | `base`, `arrival`, `logpatience`, `logservice` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_learning_performance_and_queueing_queue_abandonment.py` |

#### 0456. Practice-Performance Inverted-U Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{gain}\,{x}^{\exp\left(\mathrm{logpower}\right)}\,\exp\left(-\exp\left(\mathrm{logdecay}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Learning, Performance, and Queueing; Practice-Performance Inverted-U Curve` |
| Parameters shown in results | `base`, `gain`, `logpower`, `logdecay` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_learning_performance_and_queueing_practice_inverted_u.py` |

## Family 43: Atmospheric and Environmental

**Identifier:** `atmospheric_and_environmental`  
**Classification:** General scientific/engineering family  
**Models:** 11  
**Scope:** Plume, deposition, scavenging, biodegradation, seasonal, photosynthetic, aerosol, and soil-gas profiles.

#### 0457. Gaussian-Plume Centerline Decay

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{source}}{x + \exp\left(\mathrm{logshift}\right)}\,\exp\left(-\exp\left(\mathrm{logdecay}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Atmospheric and Environmental; Gaussian-Plume Centerline Decay` |
| Parameters shown in results | `base`, `source`, `logshift`, `logdecay` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_atmospheric_and_environmental_gaussian_plume_centerline.py` |

#### 0458. Gaussian-Plume Crosswind Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\exp\left(\mathrm{logwidth}\right)}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Atmospheric and Environmental; Gaussian-Plume Crosswind Profile` |
| Parameters shown in results | `base`, `amp`, `logwidth`, `center` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_atmospheric_and_environmental_gaussian_plume_crosswind.py` |

#### 0459. Dry-Deposition Attenuation

$y=\mathrm{base} + \mathrm{initial}\,\exp\left(-\exp\left(\mathrm{lograte}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Atmospheric and Environmental; Dry-Deposition Attenuation` |
| Parameters shown in results | `base`, `initial`, `lograte` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | Uses the identifiable net attenuation rate. |
| Python file | `ext_atmospheric_and_environmental_dry_deposition.py` |

#### 0460. Wet-Scavenging Attenuation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{initial}\,\exp\left(-\exp\left(\mathrm{logwashout}\right)\,{x}^{\exp\left(\mathrm{logpower}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Atmospheric and Environmental; Wet-Scavenging Attenuation` |
| Parameters shown in results | `base`, `initial`, `logwashout`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_atmospheric_and_environmental_wet_scavenging.py` |

#### 0461. Monod Biodegradation with Decay

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{rate}\,x}{\exp\left(\mathrm{loghalf}\right) + x}\,\exp\left(-\exp\left(\mathrm{logdecay}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Atmospheric and Environmental; Monod Biodegradation with Decay` |
| Parameters shown in results | `base`, `rate`, `loghalf`, `logdecay` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_atmospheric_and_environmental_monod_biodegradation.py` |

#### 0462. Continuous Source with First-Order Decay

$\begin{aligned} y ={}& \mathrm{background} \\ &{} + \frac{\mathrm{source}}{\exp\left(\mathrm{logk}\right)}\,\left(1 - \exp\left(-\exp\left(\mathrm{logk}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Atmospheric and Environmental; Continuous Source with First-Order Decay` |
| Parameters shown in results | `background`, `source`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_atmospheric_and_environmental_source_decay.py` |

#### 0463. Seasonal Linear Environmental Trend

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{trend}\,x \\ &{} + \mathrm{amp}\,\sin\left(\exp\left(\mathrm{logomega}\right)\,x + \mathrm{phase}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Atmospheric and Environmental; Seasonal Linear Environmental Trend` |
| Parameters shown in results | `base`, `trend`, `amp`, `logomega`, `phase` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | Frequency is represented by a positive transformed parameter. |
| Python file | `ext_atmospheric_and_environmental_seasonal_linear_trend.py` |

#### 0464. Seasonal Exponential Environmental Trend

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{scale}\,\exp\left(\mathrm{growth}\,x\right)\,\left(1 + \tanh\left(\mathrm{rawseason}\right)\,\sin\left(\exp\left(\mathrm{logomega}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Atmospheric and Environmental; Seasonal Exponential Environmental Trend` |
| Parameters shown in results | `base`, `scale`, `growth`, `rawseason`, `logomega` |
| Parameter count | 5 |
| Valid input domain | all real x;;season&#124; preferably < 1 |
| Notes | Seasonal modulation is bounded and frequency is positive. |
| Python file | `ext_atmospheric_and_environmental_seasonal_exponential_trend.py` |

#### 0465. Nonrectangular-Hyperbola Carbon Uptake

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{alpha}\,x + \mathrm{capacity} - \sqrt{\max\left({\left(\mathrm{alpha}\,x + \mathrm{capacity}\right)}^{2} - 4\,\frac{1}{1 + \exp\left(-\mathrm{rawtheta}\right)}\,\mathrm{alpha}\,x\,\mathrm{capacity}, 1e-12\right)}}{2\,\frac{1}{1 + \exp\left(-\mathrm{rawtheta}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Atmospheric and Environmental; Nonrectangular-Hyperbola Carbon Uptake` |
| Parameters shown in results | `base`, `alpha`, `capacity`, `rawtheta` |
| Parameter count | 4 |
| Valid input domain | x >= 0; 0 < theta < 1 |
| Notes | — |
| Python file | `ext_atmospheric_and_environmental_nonrectangular_photosynthesis.py` |

#### 0466. Aerosol Lognormal Number Distribution

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{\ln\left(x\right) - \mathrm{logmedian}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{x} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Atmospheric and Environmental; Aerosol Lognormal Number Distribution` |
| Parameters shown in results | `base`, `amp`, `logmedian`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_atmospheric_and_environmental_aerosol_lognormal.py` |

#### 0467. Soil-Gas Diffusion Profile

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{surface}\,\cosh\left(\frac{\mathrm{depth} - x}{\exp\left(\mathrm{logscale}\right)}\right)}{\cosh\left(\frac{\mathrm{depth}}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Atmospheric and Environmental; Soil-Gas Diffusion Profile` |
| Parameters shown in results | `base`, `surface`, `depth`, `logscale` |
| Parameter count | 4 |
| Valid input domain | 0 <= x <= depth |
| Notes | — |
| Python file | `ext_atmospheric_and_environmental_soil_gas_diffusion.py` |

## Family 44: Particle Size and Mineral Processing

**Identifier:** `particle_size_and_mineral_processing`  
**Classification:** General scientific/engineering family  
**Models:** 11  
**Scope:** Particle-size distributions, grinding kinetics, energy-size relations, and separator efficiency curves.

#### 0468. Rosin-Rammler Cumulative Passing

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Particle Size and Mineral Processing; Rosin-Rammler Cumulative Passing` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_particle_size_and_mineral_processing_rosin_rammler_passing.py` |

#### 0469. Rosin-Rammler Cumulative Retained

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Particle Size and Mineral Processing; Rosin-Rammler Cumulative Retained` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_particle_size_and_mineral_processing_rosin_rammler_retained.py` |

#### 0470. Gates-Gaudin-Schuhmann-Type Passing

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{logtop}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logtop}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Particle Size and Mineral Processing; Gates-Gaudin-Schuhmann-Type Passing` |
| Parameters shown in results | `base`, `amp`, `logtop`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_particle_size_and_mineral_processing_gates_gaudin_schuhmann.py` |

#### 0471. Gaudin-Meloy-Type Passing

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(1 - \min\left(\frac{x}{\exp\left(\mathrm{logtop}\right)}, 0.999999\right)\right)}^{\exp\left(\mathrm{logshape}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Particle Size and Mineral Processing; Gaudin-Meloy-Type Passing` |
| Parameters shown in results | `base`, `amp`, `logtop`, `logshape` |
| Parameter count | 4 |
| Valid input domain | 0 <= x < top size |
| Notes | — |
| Python file | `ext_particle_size_and_mineral_processing_gaudin_meloy.py` |

#### 0472. Lognormal Particle-Size CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(1 + \mathrm{erf}\left(\frac{\ln\left(x\right) - \mathrm{logmedian}}{\sqrt{2}\,\exp\left(\mathrm{logsigma}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Particle Size and Mineral Processing; Lognormal Particle-Size CDF` |
| Parameters shown in results | `base`, `amp`, `logmedian`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_particle_size_and_mineral_processing_lognormal_particle_cdf.py` |

#### 0473. Logistic Particle-Size CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \exp\left(-\mathrm{slope}\,\left(\ln\left(x\right) - \mathrm{logmedian}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Particle Size and Mineral Processing; Logistic Particle-Size CDF` |
| Parameters shown in results | `base`, `amp`, `slope`, `logmedian` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_particle_size_and_mineral_processing_logistic_particle_cdf.py` |

#### 0474. First-Order Grinding Disappearance

$y=\mathrm{base} + \mathrm{initial}\,\exp\left(-\exp\left(\mathrm{lograte}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Particle Size and Mineral Processing; First-Order Grinding Disappearance` |
| Parameters shown in results | `base`, `initial`, `lograte` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_particle_size_and_mineral_processing_grinding_disappearance.py` |

#### 0475. Austin-Type Breakage Accumulation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\left({\left(\exp\left(\mathrm{lograte}\right)\,x\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Particle Size and Mineral Processing; Austin-Type Breakage Accumulation` |
| Parameters shown in results | `base`, `amp`, `lograte`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_particle_size_and_mineral_processing_austin_breakage.py` |

#### 0476. Bond-Type Energy-Size Relation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{work}\,\left(\frac{1}{\sqrt{\exp\left(\mathrm{logproduct}\right)}} - \frac{1}{\sqrt{x + \exp\left(\mathrm{logshift}\right)}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Particle Size and Mineral Processing; Bond-Type Energy-Size Relation` |
| Parameters shown in results | `base`, `work`, `logproduct`, `logshift` |
| Parameter count | 4 |
| Valid input domain | x >= 0; product size positive |
| Notes | — |
| Python file | `ext_particle_size_and_mineral_processing_bond_energy_size.py` |

#### 0477. Tromp Separation-Efficiency Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{\exp\left(\mathrm{logcut}\right)}{x}\right)}^{\exp\left(\mathrm{logsharp}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Particle Size and Mineral Processing; Tromp Separation-Efficiency Curve` |
| Parameters shown in results | `base`, `amp`, `logcut`, `logsharp` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_particle_size_and_mineral_processing_tromp_efficiency.py` |

#### 0478. Asymmetric Tromp Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 + {\left(\frac{\exp\left(\mathrm{logcut}\right)}{x}\right)}^{\exp\left(\mathrm{logsharp}\right)}\right)}^{\exp\left(\mathrm{logasym}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Particle Size and Mineral Processing; Asymmetric Tromp Curve` |
| Parameters shown in results | `base`, `amp`, `logcut`, `logsharp`, `logasym` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_particle_size_and_mineral_processing_asymmetric_tromp.py` |

## Family 45: Neural Activation and Soft Nonlinearity

**Identifier:** `neural_activation_and_soft_nonlinearity`  
**Classification:** General scientific/engineering family  
**Models:** 11  
**Scope:** Smooth activation, clipping, shrinkage, and saturating nonlinear regression models.

#### 0479. Softsign Activation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}}{1 + \left\lvert \frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)} \right\rvert} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Neural Activation and Soft Nonlinearity; Softsign Activation` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_neural_activation_and_soft_nonlinearity_softsign.py` |

#### 0480. Swish Activation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}}{1 + \exp\left(-\mathrm{beta}\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Neural Activation and Soft Nonlinearity; Swish Activation` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale`, `beta` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_neural_activation_and_soft_nonlinearity_swish.py` |

#### 0481. Mish Activation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\,\tanh\left(\frac{\ln\left(1 + \exp\left(\mathrm{beta}\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}{\mathrm{beta}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Neural Activation and Soft Nonlinearity; Mish Activation` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale`, `beta` |
| Parameter count | 5 |
| Valid input domain | all real x; beta nonzero |
| Notes | — |
| Python file | `ext_neural_activation_and_soft_nonlinearity_mish.py` |

#### 0482. GELU Tanh Approximation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\,\left(1 + \tanh\left(\sqrt{\frac{2}{\pi}}\,\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)} + 0.044715\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)}^{3}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Neural Activation and Soft Nonlinearity; GELU Tanh Approximation` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_neural_activation_and_soft_nonlinearity_gelu_tanh.py` |

#### 0483. Exponential Linear Unit

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\max\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}, 0\right) + \mathrm{alpha}\,\left(\exp\left(\min\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}, 0\right)\right) - 1\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Neural Activation and Soft Nonlinearity; Exponential Linear Unit` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale`, `alpha` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_neural_activation_and_soft_nonlinearity_elu.py` |

#### 0484. Bent Identity Activation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{\sqrt{{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2} + 1} - 1}{2} + \frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Neural Activation and Soft Nonlinearity; Bent Identity Activation` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_neural_activation_and_soft_nonlinearity_bent_identity.py` |

#### 0485. Soft-Clipping Tanh Activation

$\begin{aligned} y ={}& \mathrm{mid} \\ &{} + \mathrm{amp}\,\tanh\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Neural Activation and Soft Nonlinearity; Soft-Clipping Tanh Activation` |
| Parameters shown in results | `mid`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_neural_activation_and_soft_nonlinearity_soft_clipping.py` |

#### 0486. Smooth Soft-Threshold Activation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(x - \mathrm{center} - \mathrm{threshold} + \sqrt{{\left(x - \mathrm{center} - \mathrm{threshold}\right)}^{2} + \exp\left(2\,\mathrm{logsoft}\right)}\right) \\ &{} - \mathrm{amp}\,0.5\,\left(-\left(x - \mathrm{center}\right) - \mathrm{threshold} + \sqrt{{\left(-\left(x - \mathrm{center}\right) - \mathrm{threshold}\right)}^{2} + \exp\left(2\,\mathrm{logsoft}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Neural Activation and Soft Nonlinearity; Smooth Soft-Threshold Activation` |
| Parameters shown in results | `base`, `amp`, `center`, `threshold`, `logsoft` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_neural_activation_and_soft_nonlinearity_smooth_soft_threshold.py` |

#### 0487. Log-Sigmoid Activation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} - \mathrm{amp}\,\ln\left(1 + \exp\left(-\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Neural Activation and Soft Nonlinearity; Log-Sigmoid Activation` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_neural_activation_and_soft_nonlinearity_log_sigmoid.py` |

#### 0488. GELU Error-Function Form

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\,\left(1 + \mathrm{erf}\left(\frac{\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}}{\sqrt{2}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Neural Activation and Soft Nonlinearity; GELU Error-Function Form` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_neural_activation_and_soft_nonlinearity_gelu_erf.py` |

#### 0489. Rational Saturating Activation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}}{\sqrt{1 + {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Neural Activation and Soft Nonlinearity; Rational Saturating Activation` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_neural_activation_and_soft_nonlinearity_rational_activation.py` |

## Family 46: Frequency Response and Resonance

**Identifier:** `frequency_response_and_resonance`  
**Classification:** General scientific/engineering family  
**Models:** 11  
**Scope:** Mechanical and electrical resonance, Debye relaxation, filters, notch, and multi-resonance responses.

#### 0490. Damped-Oscillator Amplitude Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\sqrt{{\left(1 - {\left(\frac{x}{\exp\left(\mathrm{logf0}\right)}\right)}^{2}\right)}^{2} + {\left(\frac{2\,\exp\left(\mathrm{logzeta}\right)\,x}{\exp\left(\mathrm{logf0}\right)}\right)}^{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Frequency Response and Resonance; Damped-Oscillator Amplitude Response` |
| Parameters shown in results | `base`, `amp`, `logf0`, `logzeta` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_frequency_response_and_resonance_damped_oscillator_amplitude.py` |

#### 0491. Damped-Oscillator Power Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 - {\left(\frac{x}{\exp\left(\mathrm{logf0}\right)}\right)}^{2}\right)}^{2} + {\left(\frac{2\,\exp\left(\mathrm{logzeta}\right)\,x}{\exp\left(\mathrm{logf0}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Frequency Response and Resonance; Damped-Oscillator Power Response` |
| Parameters shown in results | `base`, `amp`, `logf0`, `logzeta` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_frequency_response_and_resonance_damped_oscillator_power.py` |

#### 0492. Lorentz-Oscillator Absorption

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(\mathrm{logdamp}\right)\,x}{{\left(\exp\left(2\,\mathrm{logf0}\right) - {x}^{2}\right)}^{2} + {\left(\exp\left(\mathrm{logdamp}\right)\,x\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Frequency Response and Resonance; Lorentz-Oscillator Absorption` |
| Parameters shown in results | `base`, `amp`, `logdamp`, `logf0` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_frequency_response_and_resonance_lorentz_oscillator_absorption.py` |

#### 0493. Debye Relaxation Magnitude

$y=\mathrm{base} + \frac{\mathrm{amp}}{\sqrt{1 + {\left(x\,\exp\left(\mathrm{logtau}\right)\right)}^{2}}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Frequency Response and Resonance; Debye Relaxation Magnitude` |
| Parameters shown in results | `base`, `amp`, `logtau` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_frequency_response_and_resonance_debye_magnitude.py` |

#### 0494. Debye Relaxation Loss

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,x\,\exp\left(\mathrm{logtau}\right)}{1 + {\left(x\,\exp\left(\mathrm{logtau}\right)\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Frequency Response and Resonance; Debye Relaxation Loss` |
| Parameters shown in results | `base`, `amp`, `logtau` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_frequency_response_and_resonance_debye_loss.py` |

#### 0495. Nth-Order Low-Pass Magnitude

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{gain}}{\sqrt{1 + {\left(\frac{x}{\exp\left(\mathrm{logcutoff}\right)}\right)}^{2\,\exp\left(\mathrm{logorder}\right)}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Frequency Response and Resonance; Nth-Order Low-Pass Magnitude` |
| Parameters shown in results | `base`, `gain`, `logcutoff`, `logorder` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_frequency_response_and_resonance_low_pass_order_n.py` |

#### 0496. Nth-Order High-Pass Magnitude

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{gain}\,{\left(\frac{x}{\exp\left(\mathrm{logcutoff}\right)}\right)}^{\exp\left(\mathrm{logorder}\right)}}{\sqrt{1 + {\left(\frac{x}{\exp\left(\mathrm{logcutoff}\right)}\right)}^{2\,\exp\left(\mathrm{logorder}\right)}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Frequency Response and Resonance; Nth-Order High-Pass Magnitude` |
| Parameters shown in results | `base`, `gain`, `logcutoff`, `logorder` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_frequency_response_and_resonance_high_pass_order_n.py` |

#### 0497. Generalized Band-Pass Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{gain}\,{\left(\frac{x}{\exp\left(\mathrm{logcutoff}\right)}\right)}^{\exp\left(\mathrm{logorder}\right)}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logcutoff}\right)}\right)}^{2\,\exp\left(\mathrm{logorder}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Frequency Response and Resonance; Generalized Band-Pass Response` |
| Parameters shown in results | `base`, `gain`, `logcutoff`, `logorder` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_frequency_response_and_resonance_band_pass_response.py` |

#### 0498. Second-Order Notch Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{gain}\,\sqrt{\frac{{\left(1 - {\left(\frac{x}{\exp\left(\mathrm{logf0}\right)}\right)}^{2}\right)}^{2} + {\left(\frac{2\,\exp\left(\mathrm{logzero}\right)\,x}{\exp\left(\mathrm{logf0}\right)}\right)}^{2}}{{\left(1 - {\left(\frac{x}{\exp\left(\mathrm{logf0}\right)}\right)}^{2}\right)}^{2} + {\left(\frac{2\,\exp\left(\mathrm{logpole}\right)\,x}{\exp\left(\mathrm{logf0}\right)}\right)}^{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Frequency Response and Resonance; Second-Order Notch Response` |
| Parameters shown in results | `base`, `gain`, `logf0`, `logzero`, `logpole` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_frequency_response_and_resonance_notch_response.py` |

#### 0499. Dispersive Resonance Response

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(1 - \frac{q\,\left(x - \mathrm{center}\right)}{\exp\left(\mathrm{logwidth}\right)}\right)}{1 + {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Frequency Response and Resonance; Dispersive Resonance Response` |
| Parameters shown in results | `base`, `amp`, `q`, `center`, `logwidth` |
| Parameter count | 5 |
| Valid input domain | all real x |
| Notes | — |
| Python file | `ext_frequency_response_and_resonance_dispersive_resonance.py` |

#### 0500. Two-Resonance Power Sum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{a1}}{{\left(1 - {\left(\frac{x}{\exp\left(\mathrm{logf1}\right)}\right)}^{2}\right)}^{2} + {\left(\frac{2\,\exp\left(\mathrm{logz1}\right)\,x}{\exp\left(\mathrm{logf1}\right)}\right)}^{2}} \\ &{} + \frac{\mathrm{a2}}{{\left(1 - {\left(\frac{x}{\exp\left(\mathrm{logf1} + 0.69314718056\right)}\right)}^{2}\right)}^{2} + {\left(\frac{2\,\exp\left(\mathrm{logz1}\right)\,x}{\exp\left(\mathrm{logf1} + 0.69314718056\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Frequency Response and Resonance; Two-Resonance Power Sum` |
| Parameters shown in results | `base`, `a1`, `a2`, `logf1`, `logz1` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_frequency_response_and_resonance_two_resonance_power.py` |

## Family 47: Statistical Density Kernels

**Identifier:** `statistical_density_kernels`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Scaled continuous probability-density and density-kernel regression curves.

#### 0501. Normal PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Normal PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_density_kernels_normal_pdf.py` |

#### 0502. Logistic PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}{\exp\left(\mathrm{logscale}\right)\,{\left(1 + \exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Logistic PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_density_kernels_logistic_pdf.py` |

#### 0503. Cauchy PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\pi\,\exp\left(\mathrm{loggamma}\right)\,\left(1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{loggamma}\right)}\right)}^{2}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Cauchy PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `loggamma` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_density_kernels_cauchy_pdf.py` |

#### 0504. Laplace PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert\right)}{2\,\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Laplace PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_density_kernels_laplace_pdf.py` |

#### 0505. Hyperbolic Secant PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{2\,\exp\left(\mathrm{logscale}\right)\,\cosh\left(0.5\,\pi\,\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Hyperbolic Secant PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_density_kernels_hyperbolic_secant_pdf.py` |

#### 0506. Gumbel Maximum PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} + \exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right)\right)}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Gumbel Maximum PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_density_kernels_gumbel_max_pdf.py` |

#### 0507. Gumbel Minimum PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} - \exp\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Gumbel Minimum PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_density_kernels_gumbel_min_pdf.py` |

#### 0508. Shifted Exponential PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,0.5\,\left(1 + \tanh\left(\frac{x - \mathrm{x0}}{0.02\,\exp\left(\mathrm{logscale}\right) + 1e-12}\right)\right)\,\exp\left(\frac{-\max\left(x - \mathrm{x0}, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right)}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Shifted Exponential PDF` |
| Parameters shown in results | `base`, `amp`, `x0`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_density_kernels_shifted_exponential_pdf.py` |

#### 0509. Shifted Rayleigh PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,0.5\,\left(1 + \tanh\left(\frac{x - \mathrm{x0}}{0.02\,\exp\left(\mathrm{logscale}\right) + 1e-12}\right)\right)\,\max\left(x - \mathrm{x0}, 0\right)\,\exp\left(-0.5\,{\left(\frac{\max\left(x - \mathrm{x0}, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)}{{\exp\left(\mathrm{logscale}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Shifted Rayleigh PDF` |
| Parameters shown in results | `base`, `amp`, `x0`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_density_kernels_shifted_rayleigh_pdf.py` |

#### 0510. Shifted Weibull PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,0.5\,\left(1 + \tanh\left(\frac{x - \mathrm{x0}}{0.02\,\exp\left(\mathrm{logscale}\right) + 1e-12}\right)\right)\,\exp\left(\mathrm{logshape}\right)\,{\left(\frac{\max\left(x - \mathrm{x0}, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right) - 1}\,\exp\left(-\left({\left(\frac{\max\left(x - \mathrm{x0}, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Shifted Weibull PDF` |
| Parameters shown in results | `base`, `amp`, `x0`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_density_kernels_shifted_weibull_pdf.py` |

#### 0511. Lognormal PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{\ln\left(\max\left(x, 1e-12\right)\right) - \mathrm{logmu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\max\left(x, 1e-12\right)\,\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Lognormal PDF` |
| Parameters shown in results | `base`, `amp`, `logmu`, `logsigma` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_density_kernels_lognormal_pdf.py` |

#### 0512. Log-Logistic PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{\exp\left(\mathrm{logshape}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right) - 1}}{{\left(1 + {\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Log-Logistic PDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_density_kernels_loglogistic_pdf.py` |

#### 0513. Lomax PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(\mathrm{logshape}\right)\,{\left(1 + \frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logshape}\right) - 1}}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Lomax PDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_density_kernels_lomax_pdf.py` |

#### 0514. Shifted Pareto Type I PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,0.5\,\left(1 + \tanh\left(\frac{x - \mathrm{x0}}{0.02\,\exp\left(\mathrm{logxm}\right) + 1e-12}\right)\right)\,\exp\left(\mathrm{logshape}\right)\,{\exp\left(\mathrm{logxm}\right)}^{\exp\left(\mathrm{logshape}\right)}}{{\max\left(x - \mathrm{x0} + \exp\left(\mathrm{logxm}\right), 1e-12\right)}^{\exp\left(\mathrm{logshape}\right) + 1}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Shifted Pareto Type I PDF` |
| Parameters shown in results | `base`, `amp`, `x0`, `logxm`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_density_kernels_shifted_pareto_pdf.py` |

#### 0515. Burr XII PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{\exp\left(\mathrm{logc}\right)\,\exp\left(\mathrm{logk}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logc}\right) - 1}\,{\left(1 + {\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logc}\right)}\right)}^{-\exp\left(\mathrm{logk}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Burr XII PDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logc`, `logk` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_density_kernels_burr_xii_pdf.py` |

#### 0516. Gompertz PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\mathrm{logb}\right)\,\exp\left(\mathrm{logeta}\right)\,\exp\left(\exp\left(\mathrm{logb}\right)\,x\right)\,\exp\left(-\exp\left(\mathrm{logeta}\right)\,\left(\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) - 1\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Gompertz PDF` |
| Parameters shown in results | `base`, `amp`, `logb`, `logeta` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_density_kernels_gompertz_pdf.py` |

#### 0517. Maxwell PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\sqrt{\frac{2}{\pi}}\,{x}^{2}\,\exp\left(-0.5\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)}{{\exp\left(\mathrm{logscale}\right)}^{3}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Maxwell PDF` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_density_kernels_maxwell_pdf.py` |

#### 0518. Levy PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\sqrt{\frac{\exp\left(\mathrm{logc}\right)}{2\,\pi}}\,\exp\left(\frac{-\exp\left(\mathrm{logc}\right)}{2\,\max\left(x - \mathrm{mu}, 1e-12\right)}\right)}{{\max\left(x - \mathrm{mu}, 1e-12\right)}^{1.5}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Levy PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logc` |
| Parameter count | 4 |
| Valid input domain | x > mu |
| Notes | — |
| Python file | `ext_statistical_density_kernels_levy_pdf.py` |

#### 0519. Inverse Gaussian PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\sqrt{\frac{\exp\left(\mathrm{loglambda}\right)}{2\,\pi\,{x}^{3}}}\,\exp\left(\frac{-\exp\left(\mathrm{loglambda}\right)\,{\left(x - \exp\left(\mathrm{logmu}\right)\right)}^{2}}{2\,{\exp\left(\mathrm{logmu}\right)}^{2}\,x}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Inverse Gaussian PDF` |
| Parameters shown in results | `base`, `amp`, `logmu`, `loglambda` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_density_kernels_inverse_gaussian_pdf.py` |

#### 0520. Generalized Normal Density Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\left({\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert}^{\exp\left(\mathrm{logshape}\right)}\right)\right)}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Density Kernels; Generalized Normal Density Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Scaled generalized-normal kernel; amplitude absorbs the shape-dependent normalising constant. |
| Python file | `ext_statistical_density_kernels_generalized_normal_kernel.py` |

## Family 48: Statistical CDF and Survival Extensions

**Identifier:** `statistical_cdf_survival_extensions`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Additional scaled cumulative-distribution and survival regression models.

#### 0521. Laplace CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(0.5 + 0.5\,\tanh\left(\frac{\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}}{1e-06}\right)\,\left(1 - \exp\left(-\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Laplace CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_laplace_cdf.py` |

#### 0522. Laplace Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(0.5 - 0.5\,\tanh\left(\frac{\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}}{1e-06}\right)\,\left(1 - \exp\left(-\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Laplace Survival` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_laplace_survival.py` |

#### 0523. Rayleigh CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-0.5\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Rayleigh CDF` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_rayleigh_cdf.py` |

#### 0524. Rayleigh Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Rayleigh Survival` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_rayleigh_survival.py` |

#### 0525. Half-Normal CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\mathrm{erf}\left(\frac{x}{\sqrt{2}\,\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Half-Normal CDF` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_half_normal_cdf.py` |

#### 0526. Half-Normal Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\mathrm{erfc}\left(\frac{x}{\sqrt{2}\,\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Half-Normal Survival` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_half_normal_survival.py` |

#### 0527. Shifted Exponential CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(1 + \tanh\left(\frac{x - \mathrm{x0}}{0.02\,\exp\left(\mathrm{logscale}\right) + 1e-12}\right)\right)\,\left(1 - \exp\left(\frac{-\max\left(x - \mathrm{x0}, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Shifted Exponential CDF` |
| Parameters shown in results | `base`, `amp`, `x0`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_shifted_exponential_cdf.py` |

#### 0528. Shifted Exponential Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - 0.5\,\left(1 + \tanh\left(\frac{x - \mathrm{x0}}{0.02\,\exp\left(\mathrm{logscale}\right) + 1e-12}\right)\right) + 0.5\,\left(1 + \tanh\left(\frac{x - \mathrm{x0}}{0.02\,\exp\left(\mathrm{logscale}\right) + 1e-12}\right)\right)\,\exp\left(\frac{-\max\left(x - \mathrm{x0}, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Shifted Exponential Survival` |
| Parameters shown in results | `base`, `amp`, `x0`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_shifted_exponential_survival.py` |

#### 0529. Gompertz CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\exp\left(\mathrm{logeta}\right)\,\left(\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) - 1\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Gompertz CDF` |
| Parameters shown in results | `base`, `amp`, `logb`, `logeta` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_gompertz_cdf.py` |

#### 0530. Gompertz Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logeta}\right)\,\left(\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) - 1\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Gompertz Survival` |
| Parameters shown in results | `base`, `amp`, `logb`, `logeta` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_gompertz_survival.py` |

#### 0531. Frechet CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logshape}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Frechet CDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_frechet_cdf.py` |

#### 0532. Frechet Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Frechet Survival` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_frechet_survival.py` |

#### 0533. Generalized Pareto CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(1 + \frac{\exp\left(\mathrm{logshape}\right)\,x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\frac{-1}{\exp\left(\mathrm{logshape}\right)}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Generalized Pareto CDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_generalized_pareto_cdf.py` |

#### 0534. Generalized Pareto Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \frac{\exp\left(\mathrm{logshape}\right)\,x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\frac{-1}{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Generalized Pareto Survival` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_generalized_pareto_survival.py` |

#### 0535. Dagum CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logshape}\right)}\right)}^{-\exp\left(\mathrm{logp}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Dagum CDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape`, `logp` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_dagum_cdf.py` |

#### 0536. Dagum Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logshape}\right)}\right)}^{-\exp\left(\mathrm{logp}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Dagum Survival` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape`, `logp` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_dagum_survival.py` |

#### 0537. Kumaraswamy CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(1 - {x}^{\exp\left(\mathrm{logalpha}\right)}\right)}^{\exp\left(\mathrm{logbeta}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Kumaraswamy CDF` |
| Parameters shown in results | `base`, `amp`, `logalpha`, `logbeta` |
| Parameter count | 4 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_kumaraswamy_cdf.py` |

#### 0538. Kumaraswamy Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 - {x}^{\exp\left(\mathrm{logalpha}\right)}\right)}^{\exp\left(\mathrm{logbeta}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Kumaraswamy Survival` |
| Parameters shown in results | `base`, `amp`, `logalpha`, `logbeta` |
| Parameter count | 4 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_kumaraswamy_survival.py` |

#### 0539. Arcsine CDF

$y=\mathrm{base} + \mathrm{amp}\,\frac{2}{\pi}\,\arcsin\left(\sqrt{x}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Arcsine CDF` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_arcsine_cdf.py` |

#### 0540. Log-Cauchy CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(0.5 + \frac{\arctan\left(\frac{\ln\left(x\right) - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}{\pi}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical CDF and Survival Extensions; Log-Cauchy CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_cdf_survival_extensions_log_cauchy_cdf.py` |

## Family 49: Statistical Hazard and Cumulative Hazard

**Identifier:** `statistical_hazard_models`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Parametric hazard-rate and cumulative-hazard regression models.

#### 0541. Exponential Hazard

$y=\mathrm{base} + \exp\left(\mathrm{lograte}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Exponential Hazard` |
| Parameters shown in results | `base`, `lograte` |
| Parameter count | 2 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_hazard_models_exponential_hazard.py` |

#### 0542. Weibull Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\exp\left(\mathrm{logshape}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Weibull Hazard` |
| Parameters shown in results | `base`, `logscale`, `logshape` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_weibull_hazard.py` |

#### 0543. Gompertz Hazard

$y=\mathrm{base} + \exp\left(\mathrm{logeta}\right)\,\exp\left(\exp\left(\mathrm{logb}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Gompertz Hazard` |
| Parameters shown in results | `base`, `logeta`, `logb` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_gompertz_hazard.py` |

#### 0544. Makeham Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{logc}\right) \\ &{} + \exp\left(\mathrm{logeta}\right)\,\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Makeham Hazard` |
| Parameters shown in results | `base`, `logc`, `logeta`, `logb` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_makeham_hazard.py` |

#### 0545. Log-Logistic Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\frac{\exp\left(\mathrm{logshape}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right) - 1}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Log-Logistic Hazard` |
| Parameters shown in results | `base`, `logscale`, `logshape` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_loglogistic_hazard.py` |

#### 0546. Lomax Hazard

$y=\mathrm{base} + \frac{\exp\left(\mathrm{logshape}\right)}{\exp\left(\mathrm{logscale}\right) + x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Lomax Hazard` |
| Parameters shown in results | `base`, `logscale`, `logshape` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_lomax_hazard.py` |

#### 0547. Linear Softplus Hazard

$y=\mathrm{base} + \ln\left(1 + \exp\left(a + b\,x\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Linear Softplus Hazard` |
| Parameters shown in results | `base`, `a`, `b` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_hazard_models_linear_softplus_hazard.py` |

#### 0548. Quadratic Softplus Hazard

$y=\mathrm{base} + \ln\left(1 + \exp\left(a + b\,x + c\,{x}^{2}\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Quadratic Softplus Hazard` |
| Parameters shown in results | `base`, `a`, `b`, `c` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_hazard_models_quadratic_softplus_hazard.py` |

#### 0549. Power Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{\max\left(x, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logpower}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Power Hazard` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_power_hazard.py` |

#### 0550. Bathtub Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\exp\left(\frac{-x}{\exp\left(\mathrm{logs1}\right)}\right) \\ &{} + \exp\left(\mathrm{logb}\right)\,\exp\left(\frac{x}{\exp\left(\mathrm{logs2}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Bathtub Hazard` |
| Parameters shown in results | `base`, `loga`, `logb`, `logs1`, `logs2` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_bathtub_hazard.py` |

#### 0551. Siler Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\exp\left(-\exp\left(\mathrm{logb}\right)\,x\right) \\ &{} + \exp\left(-18\right) \\ &{} + \exp\left(\mathrm{logd}\right)\,\exp\left(\exp\left(\mathrm{loge}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Siler Hazard` |
| Parameters shown in results | `base`, `loga`, `logb`, `logd`, `loge` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_hazard_models_siler_hazard.py` |

#### 0552. Perks Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\exp\left(\mathrm{loga}\right)\,\exp\left(\exp\left(\mathrm{logb}\right)\,x\right)}{1 + \exp\left(\mathrm{logc}\right)\,\exp\left(\exp\left(\mathrm{logb}\right)\,x\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Perks Hazard` |
| Parameters shown in results | `base`, `loga`, `logb`, `logc` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_perks_hazard.py` |

#### 0553. Kannisto Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\exp\left(\mathrm{loga}\right)\,\exp\left(\exp\left(\mathrm{logb}\right)\,x\right)}{1 + \exp\left(\mathrm{loga}\right)\,\exp\left(\exp\left(\mathrm{logb}\right)\,x\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Kannisto Hazard` |
| Parameters shown in results | `base`, `loga`, `logb` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_kannisto_hazard.py` |

#### 0554. Logistic Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \exp\left(\frac{-\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Logistic Hazard` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_hazard_models_logistic_hazard.py` |

#### 0555. Lognormal Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\frac{\exp\left(-0.5\,{\left(\frac{\ln\left(x\right) - \mathrm{logmu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{x\,\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}}}{\max\left(0.5\,\mathrm{erfc}\left(\frac{\frac{\ln\left(x\right) - \mathrm{logmu}}{\exp\left(\mathrm{logsigma}\right)}}{\sqrt{2}}\right), 1e-12\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Lognormal Hazard` |
| Parameters shown in results | `base`, `logmu`, `logsigma` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_lognormal_hazard.py` |

#### 0556. Weibull Cumulative Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Weibull Cumulative Hazard` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_weibull_cumulative_hazard.py` |

#### 0557. Gompertz Cumulative Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\mathrm{logeta}\right)\,\left(\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) - 1\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Gompertz Cumulative Hazard` |
| Parameters shown in results | `base`, `amp`, `logeta`, `logb` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_gompertz_cumulative_hazard.py` |

#### 0558. Log-Logistic Cumulative Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\ln\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Log-Logistic Cumulative Hazard` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_loglogistic_cumulative_hazard.py` |

#### 0559. Makeham Cumulative Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\exp\left(\mathrm{logc}\right)\,x + \frac{\exp\left(\mathrm{logeta}\right)\,\left(\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) - 1\right)}{\exp\left(\mathrm{logb}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Makeham Cumulative Hazard` |
| Parameters shown in results | `base`, `amp`, `logc`, `logeta`, `logb` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_makeham_cumulative_hazard.py` |

#### 0560. Lomax Cumulative Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\mathrm{logshape}\right)\,\ln\left(1 + \frac{x}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Hazard and Cumulative Hazard; Lomax Cumulative Hazard` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_hazard_models_lomax_cumulative_hazard.py` |

## Family 50: Statistical Count Mean and Dispersion

**Identifier:** `statistical_count_mean_dispersion`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Generalised-count mean and variance regression models.

#### 0561. Poisson Log-Linear Mean

$y=\mathrm{base} + \exp\left(a + b\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Poisson Log-Linear Mean` |
| Parameters shown in results | `base`, `a`, `b` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_poisson_loglinear_mean.py` |

#### 0562. Poisson Log-Quadratic Mean

$y=\mathrm{base} + \exp\left(a + b\,x + c\,{x}^{2}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Poisson Log-Quadratic Mean` |
| Parameters shown in results | `base`, `a`, `b`, `c` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_poisson_logquadratic_mean.py` |

#### 0563. Poisson Log-Cubic Mean

$y=\mathrm{base} + \exp\left(a + b\,x + c\,{x}^{2} + d\,{x}^{3}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Poisson Log-Cubic Mean` |
| Parameters shown in results | `base`, `a`, `b`, `c`, `d` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_poisson_logcubic_mean.py` |

#### 0564. Poisson Square-Root Link Mean

$y=\mathrm{base} + {\left(a + b\,x\right)}^{2}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Poisson Square-Root Link Mean` |
| Parameters shown in results | `base`, `a`, `b` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_poisson_square_root_link.py` |

#### 0565. Poisson Softplus Mean

$y=\mathrm{base} + \ln\left(1 + \exp\left(a + b\,x\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Poisson Softplus Mean` |
| Parameters shown in results | `base`, `a`, `b` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_poisson_softplus_mean.py` |

#### 0566. Negative Binomial Log Mean

$y=\mathrm{base} + \exp\left(a + b\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Negative Binomial Log Mean` |
| Parameters shown in results | `base`, `a`, `b` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | Mean model for negative-binomial regression; dispersion is estimated separately by a likelihood-based model. |
| Python file | `ext_statistical_count_mean_dispersion_negative_binomial_log_mean.py` |

#### 0567. Negative Binomial Variance Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(a + b\,x\right) \\ &{} + \exp\left(\mathrm{logalpha}\right)\,{\exp\left(a + b\,x\right)}^{2} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Negative Binomial Variance Curve` |
| Parameters shown in results | `base`, `a`, `b`, `logalpha` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_negative_binomial_variance.py` |

#### 0568. Quasi-Poisson Variance Curve

$y=\mathrm{base} + \exp\left(\mathrm{logphi}\right)\,\exp\left(a + b\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Quasi-Poisson Variance Curve` |
| Parameters shown in results | `base`, `a`, `b`, `logphi` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_quasi_poisson_variance.py` |

#### 0569. COM-Poisson Variance Proxy

$y=\mathrm{base} + \frac{\exp\left(a + b\,x\right)}{\exp\left(\mathrm{lognu}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; COM-Poisson Variance Proxy` |
| Parameters shown in results | `base`, `a`, `b`, `lognu` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_com_poisson_variance_proxy.py` |

#### 0570. Geometric Log-Link Mean

$y=\mathrm{base} + \exp\left(a + b\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Geometric Log-Link Mean` |
| Parameters shown in results | `base`, `a`, `b` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | Mean curve suitable for geometric-count regression. |
| Python file | `ext_statistical_count_mean_dispersion_geometric_log_mean.py` |

#### 0571. Binomial Logit Mean

$y=\mathrm{base} + \frac{\exp\left(\mathrm{logn}\right)}{1 + \exp\left(-\left(a + b\,x\right)\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Binomial Logit Mean` |
| Parameters shown in results | `base`, `logn`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_binomial_logit_mean.py` |

#### 0572. Binomial Probit Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{logn}\right)\,0.5\,\left(1 + \mathrm{erf}\left(\frac{a + b\,x}{\sqrt{2}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Binomial Probit Mean` |
| Parameters shown in results | `base`, `logn`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_binomial_probit_mean.py` |

#### 0573. Binomial Complementary Log-Log Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{logn}\right)\,\left(1 - \exp\left(-\exp\left(a + b\,x\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Binomial Complementary Log-Log Mean` |
| Parameters shown in results | `base`, `logn`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_binomial_cloglog_mean.py` |

#### 0574. Binomial Variance Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{logn}\right)\,\frac{1}{1 + \exp\left(-\left(a + b\,x\right)\right)}\,\left(1 - \frac{1}{1 + \exp\left(-\left(a + b\,x\right)\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Binomial Variance Curve` |
| Parameters shown in results | `base`, `logn`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_binomial_variance_curve.py` |

#### 0575. Beta-Binomial Variance Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{logn}\right)\,\frac{1}{1 + \exp\left(-\left(a + b\,x\right)\right)}\,\left(1 - \frac{1}{1 + \exp\left(-\left(a + b\,x\right)\right)}\right)\,\left(1 + \left(\exp\left(\mathrm{logn}\right) - 1\right)\,\frac{1}{1 + \exp\left(-\mathrm{rawrho}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Beta-Binomial Variance Curve` |
| Parameters shown in results | `base`, `logn`, `a`, `b`, `rawrho` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_beta_binomial_variance.py` |

#### 0576. Saturating Count Mean

$y=\mathrm{base} + \frac{\exp\left(\mathrm{logvmax}\right)\,x}{\exp\left(\mathrm{logkm}\right) + x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Saturating Count Mean` |
| Parameters shown in results | `base`, `logvmax`, `logkm` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_saturating_count_mean.py` |

#### 0577. Hill Count Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\exp\left(\mathrm{logvmax}\right)\,{x}^{\exp\left(\mathrm{logh}\right)}}{{\exp\left(\mathrm{logk}\right)}^{\exp\left(\mathrm{logh}\right)} + {x}^{\exp\left(\mathrm{logh}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Hill Count Mean` |
| Parameters shown in results | `base`, `logvmax`, `logk`, `logh` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_hill_count_mean.py` |

#### 0578. Periodic Poisson Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(a + b\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x + \mathrm{phase}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Periodic Poisson Mean` |
| Parameters shown in results | `base`, `a`, `b`, `logomega`, `phase` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_periodic_poisson_mean.py` |

#### 0579. Seasonal Harmonic Count Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(a + b\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x\right) + c\,\sin\left(\exp\left(\mathrm{logomega}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Seasonal Harmonic Count Mean` |
| Parameters shown in results | `base`, `a`, `b`, `c`, `logomega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_seasonal_harmonic_count_mean.py` |

#### 0580. Smooth-Onset Count Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(a + b\,x\right)\,\frac{1}{1 + \exp\left(\frac{-\left(x - \mathrm{x0}\right)}{\exp\left(\mathrm{logwidth}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Count Mean and Dispersion; Smooth-Onset Count Mean` |
| Parameters shown in results | `base`, `a`, `b`, `x0`, `logwidth` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_count_mean_dispersion_onset_count_mean.py` |

## Family 51: Statistical GLM Inverse Links

**Identifier:** `statistical_glm_inverse_links`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Inverse-link response curves used in generalised linear and related regression models.

#### 0581. Identity Inverse Link

$y=a + b\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Identity Inverse Link` |
| Parameters shown in results | `a`, `b` |
| Parameter count | 2 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_identity_inverse_link.py` |

#### 0582. Log Inverse Link

$y=\mathrm{base} + \exp\left(a + b\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Log Inverse Link` |
| Parameters shown in results | `base`, `a`, `b` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_log_inverse_link.py` |

#### 0583. Reciprocal Inverse Link

$y=\mathrm{base} + \frac{1}{\exp\left(\mathrm{logeps}\right) + \exp\left(a + b\,x\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Reciprocal Inverse Link` |
| Parameters shown in results | `base`, `logeps`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_inverse_inverse_link.py` |

#### 0584. Inverse-Square Inverse Link

$y=\mathrm{base} + \frac{1}{\sqrt{\exp\left(\mathrm{logeps}\right) + \exp\left(a + b\,x\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Inverse-Square Inverse Link` |
| Parameters shown in results | `base`, `logeps`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_inverse_square_inverse_link.py` |

#### 0585. Square-Root Inverse Link

$y=\mathrm{base} + {\left(a + b\,x\right)}^{2}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Square-Root Inverse Link` |
| Parameters shown in results | `base`, `a`, `b` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_square_root_inverse_link.py` |

#### 0586. Logit Inverse Link

$y=\mathrm{lower} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(-\left(a + b\,x\right)\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Logit Inverse Link` |
| Parameters shown in results | `lower`, `upper`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_logit_inverse_link.py` |

#### 0587. Probit Inverse Link

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,0.5\,\left(1 + \mathrm{erf}\left(\frac{a + b\,x}{\sqrt{2}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Probit Inverse Link` |
| Parameters shown in results | `lower`, `upper`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_probit_inverse_link.py` |

#### 0588. Complementary Log-Log Inverse Link

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\left(1 - \exp\left(-\exp\left(a + b\,x\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Complementary Log-Log Inverse Link` |
| Parameters shown in results | `lower`, `upper`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_cloglog_inverse_link.py` |

#### 0589. Log-Log Inverse Link

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\exp\left(-\exp\left(-\left(a + b\,x\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Log-Log Inverse Link` |
| Parameters shown in results | `lower`, `upper`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_loglog_inverse_link.py` |

#### 0590. Cauchit Inverse Link

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\left(0.5 + \frac{\arctan\left(a + b\,x\right)}{\pi}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Cauchit Inverse Link` |
| Parameters shown in results | `lower`, `upper`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_cauchit_inverse_link.py` |

#### 0591. Scobit Inverse Link

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{{\left(1 + \exp\left(-\left(a + b\,x\right)\right)\right)}^{\exp\left(\mathrm{logp}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Scobit Inverse Link` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `logp` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_scobit_inverse_link.py` |

#### 0592. Power-Logit Inverse Link

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,{\left(\frac{1}{1 + \exp\left(-\left(a + b\,x\right)\right)}\right)}^{\exp\left(\mathrm{logp}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Power-Logit Inverse Link` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `logp` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_power_logit_inverse_link.py` |

#### 0593. Aranda-Ordaz Inverse Link

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\left(1 - {\left(1 + \exp\left(\mathrm{logalpha}\right)\,\exp\left(a + b\,x\right)\right)}^{\frac{-1}{\exp\left(\mathrm{logalpha}\right)}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Aranda-Ordaz Inverse Link` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `logalpha` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_aranda_ordaz_inverse_link.py` |

#### 0594. Softplus Inverse Link

$y=\mathrm{base} + \exp\left(\mathrm{logscale}\right)\,\ln\left(1 + \exp\left(a + b\,x\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Softplus Inverse Link` |
| Parameters shown in results | `base`, `logscale`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_softplus_inverse_link.py` |

#### 0595. Softsign Bounded Link

$y=\mathrm{mid} + \frac{\mathrm{amp}\,\left(a + b\,x\right)}{1 + \left\lvert a + b\,x \right\rvert}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Softsign Bounded Link` |
| Parameters shown in results | `mid`, `amp`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_softsign_bounded_link.py` |

#### 0596. Hyperbolic-Tangent Bounded Link

$y=\mathrm{mid} + \mathrm{amp}\,\tanh\left(a + b\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Hyperbolic-Tangent Bounded Link` |
| Parameters shown in results | `mid`, `amp`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_tanh_bounded_link.py` |

#### 0597. Box-Cox Inverse Link

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{logscale}\right)\,{\max\left(1 + \exp\left(\mathrm{loglambda}\right)\,\left(a + b\,x\right), 1e-12\right)}^{\frac{1}{\exp\left(\mathrm{loglambda}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Box-Cox Inverse Link` |
| Parameters shown in results | `base`, `logscale`, `loglambda`, `a`, `b` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_boxcox_inverse_link.py` |

#### 0598. Shifted Exponential Inverse Link

$y=\mathrm{shift} + \exp\left(a + b\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Shifted Exponential Inverse Link` |
| Parameters shown in results | `shift`, `a`, `b` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_shifted_exponential_inverse_link.py` |

#### 0599. Odds-Power Inverse Link

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(-\exp\left(\mathrm{logp}\right)\,\left(a + b\,x\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Odds-Power Inverse Link` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `logp` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_odds_power_inverse_link.py` |

#### 0600. Generalized Extreme-Value Inverse Link

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\exp\left(-\left({\max\left(1 + \exp\left(\mathrm{logxi}\right)\,\left(a + b\,x\right), 1e-12\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical GLM Inverse Links; Generalized Extreme-Value Inverse Link` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `logxi` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_glm_inverse_links_gev_inverse_link.py` |

## Family 52: Statistical Robust Influence and Weight Curves

**Identifier:** `statistical_robust_influence`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Robust M-estimation influence, score, and weight curves represented as regression models.

#### 0601. Smooth Huber Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\mathrm{logc}\right)\,\tanh\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logc}\right)\,\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Smooth Huber Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logc` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_huber_psi_smooth.py` |

#### 0602. Pseudo-Huber Loss

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\exp\left(\mathrm{logc}\right)}^{2}\,\left(\sqrt{1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logc}\right)\,\exp\left(\mathrm{logscale}\right)}\right)}^{2}} - 1\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Pseudo-Huber Loss` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logc` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_pseudo_huber_loss.py` |

#### 0603. Pseudo-Huber Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logc}\right)\,\exp\left(\mathrm{logscale}\right)}}{\sqrt{1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logc}\right)\,\exp\left(\mathrm{logscale}\right)}\right)}^{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Pseudo-Huber Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logc` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_pseudo_huber_psi.py` |

#### 0604. Cauchy Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}}{1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Cauchy Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_cauchy_psi.py` |

#### 0605. Welsch Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Welsch Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_welsch_psi.py` |

#### 0606. Geman-McClure Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}}{{\left(1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Geman-McClure Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_geman_mcclure_psi.py` |

#### 0607. Fair Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}}{1 + \frac{\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert}{\exp\left(\mathrm{logc}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Fair Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logc` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_fair_psi.py` |

#### 0608. Logistic Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\tanh\left(0.5\,\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Logistic Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_logistic_psi.py` |

#### 0609. Arctangent Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\arctan\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Arctangent Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_arctangent_psi.py` |

#### 0610. Andrews Sine Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\sin\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\,\exp\left(-0.02\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Andrews Sine Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | Smoothly damped Andrews-type sine influence. |
| Python file | `ext_statistical_robust_influence_andrews_sine_psi.py` |

#### 0611. Smooth Tukey Bisquare Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\,{\max\left(1 - {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}, 0\right)}^{2} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Smooth Tukey Bisquare Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_tukey_bisquare_psi_smooth.py` |

#### 0612. Smooth Hampel Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\mathrm{logc1}\right)\,\tanh\left(\frac{\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}}{\exp\left(\mathrm{logc1}\right)}\right)\,\exp\left(\frac{-\max\left(\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert - 1, 0\right)}{1}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Smooth Hampel Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logc1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_robust_influence_hampel_three_part_smooth.py` |

#### 0613. Huber Weight

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\sqrt{1 + {\left(\frac{\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert}{\exp\left(\mathrm{logc}\right)}\right)}^{\exp\left(0.69314718056\right)}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Huber Weight` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logc` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_robust_influence_huber_weight.py` |

#### 0614. Cauchy Weight

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Cauchy Weight` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_cauchy_weight.py` |

#### 0615. Welsch Weight

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Welsch Weight` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_welsch_weight.py` |

#### 0616. Tukey Bisquare Weight

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\max\left(1 - {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}, 0\right)}^{2} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Tukey Bisquare Weight` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_tukey_bisquare_weight.py` |

#### 0617. Student-t Weight

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(\exp\left(\mathrm{lognu}\right) + 1\right)}{\exp\left(\mathrm{lognu}\right) + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Student-t Weight` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `lognu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_student_t_weight.py` |

#### 0618. Smooth Trimmed Weight

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + \exp\left(\frac{\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert - \exp\left(\mathrm{logc}\right)}{\exp\left(\mathrm{logc} - 2.30258509299\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Smooth Trimmed Weight` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logc` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_robust_influence_trimmed_weight_smooth.py` |

#### 0619. Asymmetric Huber Influence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(1\,\max\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}, 0\right) - 1\,\max\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right), 0\right)\right)}{\sqrt{1 + {\left(\frac{\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert}{\exp\left(\mathrm{logc}\right)}\right)}^{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Asymmetric Huber Influence` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logc` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_robust_influence_asymmetric_huber_psi.py` |

#### 0620. Soft L1 Loss

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\sqrt{1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}} - 1\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Robust Influence and Weight Curves; Soft L1 Loss` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_robust_influence_soft_l1_loss.py` |

## Family 53: Statistical Kernel Models

**Identifier:** `statistical_kernel_functions`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Kernel-density, local-regression, and covariance-style basis models.

#### 0621. Gaussian Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Gaussian Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_gaussian_kernel.py` |

#### 0622. Epanechnikov Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.75\,\max\left(1 - {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}\right)}^{2}, 0\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Epanechnikov Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_epanechnikov_kernel.py` |

#### 0623. Biweight Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{15}{16}\,{\max\left(1 - {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}\right)}^{2}, 0\right)}^{2} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Biweight Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_biweight_kernel.py` |

#### 0624. Triweight Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{35}{32}\,{\max\left(1 - {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}\right)}^{2}, 0\right)}^{3} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Triweight Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_triweight_kernel.py` |

#### 0625. Tricube Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{70}{81}\,{\max\left(1 - {\left\lvert \frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)} \right\rvert}^{3}, 0\right)}^{3} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Tricube Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_tricube_kernel.py` |

#### 0626. Triangular Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\max\left(1 - \left\lvert \frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)} \right\rvert, 0\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Triangular Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_triangular_kernel.py` |

#### 0627. Smooth Uniform Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,0.5}{1 + \exp\left(\frac{\left\lvert \frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)} \right\rvert - 1}{\exp\left(\mathrm{logedge}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Smooth Uniform Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth`, `logedge` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_uniform_smooth_kernel.py` |

#### 0628. Cosine Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{\pi}{4}\,\cos\left(0.5\,\pi\,\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}\right)\,{\max\left(1 - \left\lvert \frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)} \right\rvert, 0\right)}^{0.02} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Cosine Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_cosine_kernel.py` |

#### 0629. Logistic Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\exp\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}\right) + 2 + \exp\left(-\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Logistic Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_logistic_kernel.py` |

#### 0630. Sigmoid Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{2}{\pi}}{\cosh\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Sigmoid Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_sigmoid_kernel.py` |

#### 0631. Silverman Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\exp\left(\frac{-\left\lvert \frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)} \right\rvert}{\sqrt{2}}\right)\,\sin\left(\frac{\left\lvert \frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)} \right\rvert}{\sqrt{2}} + \frac{\pi}{4}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Silverman Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_silverman_kernel.py` |

#### 0632. Laplace Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\exp\left(-\left\lvert \frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)} \right\rvert\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Laplace Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_laplace_kernel.py` |

#### 0633. Cauchy Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\pi\,\left(1 + {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}\right)}^{2}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Cauchy Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_cauchy_kernel.py` |

#### 0634. One-Sided Exponential Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(1 + \tanh\left(\frac{\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}}{0.02}\right)\right)\,\exp\left(-\max\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}, 0\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; One-Sided Exponential Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_exponential_one_sided_kernel.py` |

#### 0635. Gamma-Shape Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(1 + \tanh\left(\frac{\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}}{0.02}\right)\right)\,{\max\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}, 1e-12\right)}^{\exp\left(\mathrm{logshape}\right) - 1}\,\exp\left(-\max\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}, 0\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Gamma-Shape Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_gamma_shape_kernel.py` |

#### 0636. Beta-Shape Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\max\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}, 1e-12\right)}^{\exp\left(\mathrm{logalpha}\right) - 1}\,{\max\left(1 - \frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}, 1e-12\right)}^{1 - 1}\,0.25\,\left(1 + \tanh\left(\frac{\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}}{0.02}\right)\right)\,\left(1 + \tanh\left(\frac{1 - \frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}}{0.02}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Beta-Shape Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth`, `logalpha` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_kernel_functions_beta_shape_kernel.py` |

#### 0637. Sinc-Squared Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{\sin\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)} + 1e-09\right)}{\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)} + 1e-09 + 1e-12}\right)}^{2} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Sinc-Squared Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_sinc_squared_kernel.py` |

#### 0638. Fejer Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{\sin\left(0.5\,\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)} + 1e-09\right)\right)}{\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\sin\left(0.5\,\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)} + 1e-09\right)\right) + 1e-12}\right)}^{2} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Fejer Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_fejer_kernel.py` |

#### 0639. Von Mises Angular Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\exp\left(\mathrm{logkappa}\right)\,\cos\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logperiod}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Von Mises Angular Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logperiod`, `logkappa` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_von_mises_kernel.py` |

#### 0640. Rational Quadratic Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \frac{{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logbandwidth}\right)}\right)}^{2}}{2\,\exp\left(\mathrm{logalpha}\right)}\right)}^{-\exp\left(\mathrm{logalpha}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Kernel Models; Rational Quadratic Kernel` |
| Parameters shown in results | `base`, `amp`, `center`, `logbandwidth`, `logalpha` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_kernel_functions_rational_quadratic_kernel.py` |

## Family 54: Statistical Skew and Heavy-Tail Curves

**Identifier:** `statistical_skew_heavy_tail`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Asymmetric, leptokurtic, and heavy-tail density-kernel regression models.

#### 0641. Skew-Normal Density

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)\,\left(1 + \mathrm{erf}\left(\frac{\mathrm{alpha}\,\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}}{\sqrt{2}}\right)\right)}{\exp\left(\mathrm{logscale}\right)\,\sqrt{2\,\pi}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Skew-Normal Density` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `alpha` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_skew_heavy_tail_skew_normal_density.py` |

#### 0642. Skew-Logistic Density

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{\exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}{\exp\left(\mathrm{logscale}\right)\,{\left(1 + \exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right)}^{2}}\,\frac{2}{1 + \exp\left(-\mathrm{alpha}\,\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Skew-Logistic Density` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `alpha` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_skew_heavy_tail_skew_logistic_density.py` |

#### 0643. Skew-Cauchy Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(1 + \mathrm{alpha}\,\tanh\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}{\exp\left(\mathrm{logscale}\right)\,\pi\,\left(1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Skew-Cauchy Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `alpha` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_skew_heavy_tail_skew_cauchy_kernel.py` |

#### 0644. Asymmetric Laplace Density

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logrho}\right)\,\max\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}, 0\right) - \frac{\max\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right), 0\right)}{\exp\left(\mathrm{logrho}\right)}\right)}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Asymmetric Laplace Density` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logrho` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_skew_heavy_tail_asymmetric_laplace_density.py` |

#### 0645. Split-Normal Density

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{\max\left(x - \mathrm{mu}, 0\right)}{\exp\left(\mathrm{logright}\right)} - \frac{\max\left(-\left(x - \mathrm{mu}\right), 0\right)}{\exp\left(\mathrm{logleft}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logleft}\right) + \exp\left(\mathrm{logright}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Split-Normal Density` |
| Parameters shown in results | `base`, `amp`, `mu`, `logleft`, `logright` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_skew_heavy_tail_split_normal_density.py` |

#### 0646. Split Student-t Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\left(1 + \frac{{\left(\frac{\max\left(x - \mathrm{mu}, 0\right)}{\exp\left(\mathrm{logleft}\right)} - \frac{\max\left(\mathrm{mu} - x, 0\right)}{\exp\left(\mathrm{logleft}\right)}\right)}^{2}}{\exp\left(\mathrm{lognu}\right)}\right)}^{\frac{-\left(\exp\left(\mathrm{lognu}\right) + 1\right)}{2}}}{\exp\left(\mathrm{logleft}\right) + \exp\left(\mathrm{logleft}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Split Student-t Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logleft`, `lognu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_skew_heavy_tail_split_student_kernel.py` |

#### 0647. Generalized Normal Density Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\left({\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert}^{\exp\left(\mathrm{logshape}\right)}\right)\right)}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Generalized Normal Density Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_skew_heavy_tail_generalized_normal_density.py` |

#### 0648. Sinh-Arcsinh Normal Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\cosh\left(1\,\mathrm{asinh}\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right) - \mathrm{epsilon}\right)\,\exp\left(-0.5\,{\sinh\left(1\,\mathrm{asinh}\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right) - \mathrm{epsilon}\right)}^{2}\right)}{\exp\left(\mathrm{logscale}\right)\,\sqrt{2\,\pi}\,\sqrt{1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Sinh-Arcsinh Normal Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `epsilon` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_skew_heavy_tail_sinh_arcsinh_normal.py` |

#### 0649. Johnson SU Density

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,1\,\exp\left(-0.5\,{\left(\mathrm{gamma} + 1\,\mathrm{asinh}\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}^{2}\right)}{\exp\left(\mathrm{logscale}\right)\,\sqrt{2\,\pi}\,\sqrt{1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Johnson SU Density` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `gamma` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_skew_heavy_tail_johnson_su_density.py` |

#### 0650. Log-Cauchy Density

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\pi\,\exp\left(\mathrm{logscale}\right)\,x\,\left(1 + {\left(\frac{\ln\left(x\right) - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Log-Cauchy Density` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_skew_heavy_tail_log_cauchy_density.py` |

#### 0651. Log-Laplace Density

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\left\lvert \frac{\ln\left(x\right) - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert\right)}{2\,\exp\left(\mathrm{logscale}\right)\,x} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Log-Laplace Density` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_skew_heavy_tail_log_laplace_density.py` |

#### 0652. Student-t Density Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\left(1 + \frac{{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}}{\exp\left(\mathrm{lognu}\right)}\right)}^{\frac{-\left(\exp\left(\mathrm{lognu}\right) + 1\right)}{2}}}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Student-t Density Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `lognu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_skew_heavy_tail_student_t_kernel.py` |

#### 0653. Pearson VII Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\left(1 + \frac{{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}}{\exp\left(\mathrm{logm}\right)}\right)}^{-\exp\left(\mathrm{logm}\right)}}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Pearson VII Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logm` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_skew_heavy_tail_pearson_vii_kernel.py` |

#### 0654. Generalized Cauchy Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\left(1 + {\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert}^{\exp\left(\mathrm{logalpha}\right)}\right)}^{-\exp\left(\mathrm{logalpha}\right)}}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Generalized Cauchy Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logalpha` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_skew_heavy_tail_generalized_cauchy_kernel.py` |

#### 0655. Hyperbolic Density Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left(\exp\left(\mathrm{logalpha}\right) + \left\lvert \mathrm{beta} \right\rvert\right)\,\sqrt{{1}^{2} + {\left(x - \mathrm{mu}\right)}^{2}} + \mathrm{beta}\,\left(x - \mathrm{mu}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Hyperbolic Density Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logalpha`, `beta` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_skew_heavy_tail_hyperbolic_kernel.py` |

#### 0656. Normal-Inverse-Gaussian Kernel Proxy

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(\exp\left(\mathrm{logdelta}\right)\,\sqrt{\max\left({\exp\left(\mathrm{logalpha}\right)}^{2} - {\left(\exp\left(\mathrm{logalpha}\right)\,\tanh\left(0\right)\right)}^{2}, 1e-12\right)} + \exp\left(\mathrm{logalpha}\right)\,\tanh\left(0\right)\,\left(x - \mathrm{mu}\right) - \exp\left(\mathrm{logalpha}\right)\,\sqrt{{\exp\left(\mathrm{logdelta}\right)}^{2} + {\left(x - \mathrm{mu}\right)}^{2}}\right)}{\sqrt{{\exp\left(\mathrm{logdelta}\right)}^{2} + {\left(x - \mathrm{mu}\right)}^{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Normal-Inverse-Gaussian Kernel Proxy` |
| Parameters shown in results | `base`, `amp`, `mu`, `logalpha`, `logdelta` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_skew_heavy_tail_normal_inverse_gaussian_kernel.py` |

#### 0657. Variance-Gamma Kernel Proxy

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\mathrm{beta}\,\left(x - \mathrm{mu}\right)\right)\,\exp\left(-\left(1 + \left\lvert \mathrm{beta} \right\rvert\right)\,\sqrt{{\left(x - \mathrm{mu}\right)}^{2} + {1}^{2}}\right)\,{\left({\left(x - \mathrm{mu}\right)}^{2} + {1}^{2}\right)}^{\frac{\mathrm{nu} - 0.5}{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Variance-Gamma Kernel Proxy` |
| Parameters shown in results | `base`, `amp`, `mu`, `beta`, `nu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_skew_heavy_tail_variance_gamma_kernel.py` |

#### 0658. Stable Heavy-Tail Proxy

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\exp\left(\mathrm{logscale}\right)\,{\left(1 + {\left\lvert \frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} \right\rvert}^{\exp\left(\mathrm{logalpha}\right)}\right)}^{1}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Stable Heavy-Tail Proxy` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logalpha` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_skew_heavy_tail_stable_tail_proxy.py` |

#### 0659. Slash Distribution Proxy

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(1 - \exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} + 1e-08\right)}^{2}\right)\right)}{\exp\left(\mathrm{logscale}\right)\,\left({\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} + 1e-08\right)}^{2} + 1e-12\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Slash Distribution Proxy` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_skew_heavy_tail_slash_distribution_proxy.py` |

#### 0660. Asymmetric Power-Exponential Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left(\frac{\max\left(x - \mathrm{mu}, 0\right)}{\exp\left(\mathrm{logleft}\right)} + \frac{\max\left(-\left(x - \mathrm{mu}\right), 0\right)}{\exp\left(\mathrm{logleft}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Skew and Heavy-Tail Curves; Asymmetric Power-Exponential Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logleft`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_skew_heavy_tail_asymmetric_power_exponential.py` |

## Family 55: Statistical Mixture Density Curves

**Identifier:** `statistical_mixture_densities`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Two- and three-component statistical mixture regression models.

#### 0661. Two-Normal Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logs1}\right)\,\sqrt{2\,\pi}} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logs1}\right)\,\sqrt{2\,\pi}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Two-Normal Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_two_normal_mixture.py` |

#### 0662. Normal-Logistic Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logs1}\right)\,\sqrt{2\,\pi}} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{\exp\left(-\left(\frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)\right)}{\exp\left(\mathrm{logs1}\right)\,{\left(1 + \exp\left(-\left(\frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)\right)\right)}^{2}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Normal-Logistic Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_normal_logistic_mixture.py` |

#### 0663. Normal-Cauchy Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logs1}\right)\,\sqrt{2\,\pi}} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{1}{\pi\,\exp\left(\mathrm{logs1}\right)\,\left(1 + {\left(\frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Normal-Cauchy Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_normal_cauchy_mixture.py` |

#### 0664. Two-Laplace Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-\left\lvert \frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)} \right\rvert\right)}{2\,\exp\left(\mathrm{logs1}\right)} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{\exp\left(-\left\lvert \frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)} \right\rvert\right)}{2\,\exp\left(\mathrm{logs1}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Two-Laplace Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_two_laplace_mixture.py` |

#### 0665. Normal-Laplace Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logs1}\right)\,\sqrt{2\,\pi}} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{\exp\left(-\left\lvert \frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)} \right\rvert\right)}{2\,\exp\left(\mathrm{logs1}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Normal-Laplace Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_normal_laplace_mixture.py` |

#### 0666. Logistic-Cauchy Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)\right)}{\exp\left(\mathrm{logs1}\right)\,{\left(1 + \exp\left(-\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)\right)\right)}^{2}} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{1}{\pi\,\exp\left(\mathrm{logs1}\right)\,\left(1 + {\left(\frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Logistic-Cauchy Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_logistic_cauchy_mixture.py` |

#### 0667. Two-Lognormal Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-0.5\,{\left(\frac{\ln\left(x\right) - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}{x\,\exp\left(\mathrm{logs1}\right)\,\sqrt{2\,\pi}} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{\exp\left(-0.5\,{\left(\frac{\ln\left(x\right) - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}{x\,\exp\left(\mathrm{logs1}\right)\,\sqrt{2\,\pi}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Two-Lognormal Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_two_lognormal_mixture.py` |

#### 0668. Two-Weibull Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(\mathrm{logk1}\right)}{\exp\left(\mathrm{logs1}\right)}\,{\left(\frac{x}{\exp\left(\mathrm{logs1}\right)}\right)}^{\exp\left(\mathrm{logk1}\right) - 1}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logs1}\right)}\right)}^{\exp\left(\mathrm{logk1}\right)}\right)\right) + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{\exp\left(\mathrm{logk1}\right)}{\exp\left(\mathrm{logs1}\right)}\,{\left(\frac{x}{\exp\left(\mathrm{logs1}\right)}\right)}^{\exp\left(\mathrm{logk1}\right) - 1}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logs1}\right)}\right)}^{\exp\left(\mathrm{logk1}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Two-Weibull Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `logs1`, `logk1` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_two_weibull_mixture.py` |

#### 0669. Two-Exponential Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logs1}\right)}\right)}{\exp\left(\mathrm{logs1}\right)} + \frac{\left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\exp\left(\frac{-x}{\exp\left(\mathrm{logs2}\right)}\right)}{\exp\left(\mathrm{logs2}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Two-Exponential Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `logs1`, `logs2` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_mixture_densities_two_exponential_mixture.py` |

#### 0670. Two-Gumbel Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)} + \exp\left(-\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)\right)\right)\right)}{\exp\left(\mathrm{logs1}\right)} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{\exp\left(-\left(\frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)} + \exp\left(-\left(\frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)\right)\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Two-Gumbel Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_two_gumbel_mixture.py` |

#### 0671. Two-Logistic Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)\right)}{\exp\left(\mathrm{logs1}\right)\,{\left(1 + \exp\left(-\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)\right)\right)}^{2}} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{\exp\left(-\left(\frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)\right)}{\exp\left(\mathrm{logs1}\right)\,{\left(1 + \exp\left(-\left(\frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)\right)\right)}^{2}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Two-Logistic Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_two_logistic_mixture.py` |

#### 0672. Two-Rayleigh Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{x\,\exp\left(-0.5\,{\left(\frac{x}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}{{\exp\left(\mathrm{logs1}\right)}^{2}} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{x\,\exp\left(-0.5\,{\left(\frac{x}{\exp\left(\mathrm{logs2}\right)}\right)}^{2}\right)}{{\exp\left(\mathrm{logs2}\right)}^{2}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Two-Rayleigh Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `logs1`, `logs2` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_mixture_densities_two_rayleigh_mixture.py` |

#### 0673. Two-Cauchy Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{1}{\pi\,\exp\left(\mathrm{logs1}\right)\,\left(1 + {\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{1}{\pi\,\exp\left(\mathrm{logs1}\right)\,\left(1 + {\left(\frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Two-Cauchy Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_two_cauchy_mixture.py` |

#### 0674. Two Generalized-Normal Kernels

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{\frac{1}{1 + \exp\left(-0\right)}\,\exp\left(-\left({\left\lvert \frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)} \right\rvert}^{\exp\left(\mathrm{logp1}\right)}\right)\right)}{\exp\left(\mathrm{logs1}\right)} + \frac{\left(1 - \frac{1}{1 + \exp\left(-0\right)}\right)\,\exp\left(-\left({\left\lvert \frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1} + 0.69314718056\right)} \right\rvert}^{\exp\left(\mathrm{logp1}\right)}\right)\right)}{\exp\left(\mathrm{logs1} + 0.69314718056\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Two Generalized-Normal Kernels` |
| Parameters shown in results | `base`, `amp`, `mu1`, `logs1`, `logp1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_generalized_normal_mixture.py` |

#### 0675. Symmetric Bimodal Normal

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(\frac{\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{center} - \exp\left(\mathrm{logseparation}\right)\right)}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}} + \frac{\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{center} + \exp\left(\mathrm{logseparation}\right)\right)}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Symmetric Bimodal Normal` |
| Parameters shown in results | `base`, `amp`, `center`, `logseparation`, `logsigma` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_mixture_densities_symmetric_bimodal_normal.py` |

#### 0676. Three-Normal Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{\exp\left(\mathrm{raw1}\right)}{1 + \exp\left(\mathrm{raw1}\right) + 1}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logs1}\right)\,\sqrt{2\,\pi}} + \frac{1}{1 + \exp\left(\mathrm{raw1}\right) + 1}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logs1}\right)\,\sqrt{2\,\pi}} + \frac{1}{1 + \exp\left(\mathrm{raw1}\right) + 1}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{mu1} + 4\,\exp\left(\mathrm{logs1}\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logs1}\right)\,\sqrt{2\,\pi}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Three-Normal Mixture` |
| Parameters shown in results | `base`, `amp`, `raw1`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_three_normal_mixture.py` |

#### 0677. Normal Plus Uniform Background

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}} + \frac{1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}}{\exp\left(\mathrm{logsigma} + 1.60943791243\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Normal Plus Uniform Background` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu`, `logsigma` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_normal_plus_uniform_background.py` |

#### 0678. Contaminated Normal

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\left(1 - \frac{1}{1 + \exp\left(-\mathrm{raweps}\right)}\right)\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}} + \frac{1}{1 + \exp\left(-\mathrm{raweps}\right)}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\left(1 + \exp\left(0.69314718056\right)\right)\,\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\left(1 + \exp\left(0.69314718056\right)\right)\,\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Contaminated Normal` |
| Parameters shown in results | `base`, `amp`, `raweps`, `mu`, `logsigma` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_contaminated_normal.py` |

#### 0679. Smooth Spike-and-Slab Mixture

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logspike}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logspike}\right)\,\sqrt{2\,\pi}} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logspike} + 1.60943791243\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logspike} + 1.60943791243\right)\,\sqrt{2\,\pi}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Smooth Spike-and-Slab Mixture` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu`, `logspike` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_spike_and_slab_smooth.py` |

#### 0680. Shifted Scale-Contaminated Normal

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\left(1 - \frac{1}{1 + \exp\left(-\mathrm{raweps}\right)}\right)\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}} + \frac{1}{1 + \exp\left(-\mathrm{raweps}\right)}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \left(\mathrm{mu} + 2\,\exp\left(\mathrm{logsigma}\right)\right)}{\left(1 + \exp\left(0.69314718056\right)\right)\,\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\left(1 + \exp\left(0.69314718056\right)\right)\,\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Mixture Density Curves; Shifted Scale-Contaminated Normal` |
| Parameters shown in results | `base`, `amp`, `raweps`, `mu`, `logsigma` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_mixture_densities_normal_location_scale_contamination.py` |

## Family 56: Statistical Order-Statistic Curves

**Identifier:** `statistical_order_statistics`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** CDF and density models for sample maxima and minima.

#### 0681. Normal Maximum Order CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(0.5\,\left(1 + \mathrm{erf}\left(\frac{\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}}{\sqrt{2}}\right)\right)\right)}^{1 + \exp\left(\mathrm{logn}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Normal Maximum Order CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_normal_maximum_cdf.py` |

#### 0682. Normal Minimum Order CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(1 - 0.5\,\left(1 + \mathrm{erf}\left(\frac{\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}}{\sqrt{2}}\right)\right)\right)}^{1 + \exp\left(\mathrm{logn}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Normal Minimum Order CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_normal_minimum_cdf.py` |

#### 0683. Normal Maximum Order PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}}\,{\left(0.5\,\left(1 + \mathrm{erf}\left(\frac{\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}}{\sqrt{2}}\right)\right)\right)}^{1 + \exp\left(\mathrm{logn}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Normal Maximum Order PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_normal_maximum_pdf.py` |

#### 0684. Normal Minimum Order PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logsigma}\right)\,\sqrt{2\,\pi}}\,{\left(1 - 0.5\,\left(1 + \mathrm{erf}\left(\frac{\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logsigma}\right)}}{\sqrt{2}}\right)\right)\right)}^{1 + \exp\left(\mathrm{logn}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Normal Minimum Order PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logsigma`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_normal_minimum_pdf.py` |

#### 0685. Logistic Maximum Order CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{1}{1 + \exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}\right)}^{1 + \exp\left(\mathrm{logn}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Logistic Maximum Order CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_logistic_maximum_cdf.py` |

#### 0686. Logistic Minimum Order CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(1 - \frac{1}{1 + \exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}\right)}^{1 + \exp\left(\mathrm{logn}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Logistic Minimum Order CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_logistic_minimum_cdf.py` |

#### 0687. Logistic Maximum Order PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\frac{\exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}{\exp\left(\mathrm{logscale}\right)\,{\left(1 + \exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right)}^{2}}\,{\left(\frac{1}{1 + \exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}\right)}^{1 + \exp\left(\mathrm{logn}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Logistic Maximum Order PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_logistic_maximum_pdf.py` |

#### 0688. Logistic Minimum Order PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\frac{\exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}{\exp\left(\mathrm{logscale}\right)\,{\left(1 + \exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right)}^{2}}\,{\left(1 - \frac{1}{1 + \exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)}\right)}^{1 + \exp\left(\mathrm{logn}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Logistic Minimum Order PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_logistic_minimum_pdf.py` |

#### 0689. Exponential Maximum Order CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)\right)}^{1 + \exp\left(\mathrm{logn}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Exponential Maximum Order CDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_order_statistics_exponential_maximum_cdf.py` |

#### 0690. Exponential Minimum Order CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(1 - \left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right)}^{1 + \exp\left(\mathrm{logn}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Exponential Minimum Order CDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_order_statistics_exponential_minimum_cdf.py` |

#### 0691. Exponential Maximum Order PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\frac{\exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)\right)}^{1 + \exp\left(\mathrm{logn}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Exponential Maximum Order PDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_order_statistics_exponential_maximum_pdf.py` |

#### 0692. Exponential Minimum Order PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\frac{\exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\left(1 - \left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right)}^{1 + \exp\left(\mathrm{logn}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Exponential Minimum Order PDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logn` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_order_statistics_exponential_minimum_pdf.py` |

#### 0693. Weibull Maximum Order CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 - \exp\left(-\left({\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right)}^{1 + \exp\left(\mathrm{logn}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Weibull Maximum Order CDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape`, `logn` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_order_statistics_weibull_maximum_cdf.py` |

#### 0694. Weibull Minimum Order CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(1 - \left(1 - \exp\left(-\left({\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right)\right)}^{1 + \exp\left(\mathrm{logn}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Weibull Minimum Order CDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape`, `logn` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_order_statistics_weibull_minimum_cdf.py` |

#### 0695. Weibull Maximum Order PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\frac{\exp\left(\mathrm{logshape}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right) - 1}\,\exp\left(-\left({\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\,{\left(1 - \exp\left(-\left({\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right)}^{1 + \exp\left(\mathrm{logn}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Weibull Maximum Order PDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape`, `logn` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_order_statistics_weibull_maximum_pdf.py` |

#### 0696. Weibull Minimum Order PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\frac{\exp\left(\mathrm{logshape}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right) - 1}\,\exp\left(-\left({\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\,{\left(1 - \left(1 - \exp\left(-\left({\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right)\right)}^{1 + \exp\left(\mathrm{logn}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Weibull Minimum Order PDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape`, `logn` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_order_statistics_weibull_minimum_pdf.py` |

#### 0697. Cauchy Maximum Order CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(0.5 + \frac{\arctan\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}{\pi}\right)}^{1 + \exp\left(\mathrm{logn}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Cauchy Maximum Order CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_cauchy_maximum_cdf.py` |

#### 0698. Cauchy Minimum Order CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - {\left(1 - \left(0.5 + \frac{\arctan\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}{\pi}\right)\right)}^{1 + \exp\left(\mathrm{logn}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Cauchy Minimum Order CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_cauchy_minimum_cdf.py` |

#### 0699. Cauchy Maximum Order PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\frac{1}{\pi\,\exp\left(\mathrm{logscale}\right)\,\left(1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)}\,{\left(0.5 + \frac{\arctan\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}{\pi}\right)}^{1 + \exp\left(\mathrm{logn}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Cauchy Maximum Order PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_cauchy_maximum_pdf.py` |

#### 0700. Cauchy Minimum Order PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \exp\left(\mathrm{logn}\right)\right)\,\frac{1}{\pi\,\exp\left(\mathrm{logscale}\right)\,\left(1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)}\,{\left(1 - \left(0.5 + \frac{\arctan\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}{\pi}\right)\right)}^{1 + \exp\left(\mathrm{logn}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Order-Statistic Curves; Cauchy Minimum Order PDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logn` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_order_statistics_cauchy_minimum_pdf.py` |

## Family 57: Statistical Quantile and Rank Curves

**Identifier:** `statistical_quantile_rank`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Quantile models, normal scores, and rank-size regression relations.

#### 0701. Normal Quantile Approximation

$\begin{aligned} y ={}& \mathrm{mu} \\ &{} + \exp\left(\mathrm{logsigma}\right)\,\sqrt{2}\,\tanh\left(\frac{2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1}{1e-08}\right)\,\sqrt{\max\left(\sqrt{\max\left({\left(\frac{2}{\pi\,0.147} + 0.5\,\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)\right)}^{2} - \frac{\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)}{0.147}, 0\right)} - \left(\frac{2}{\pi\,0.147} + 0.5\,\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)\right), 0\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Normal Quantile Approximation` |
| Parameters shown in results | `mu`, `logsigma` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | Winitzki inverse-error-function approximation. |
| Python file | `ext_statistical_quantile_rank_normal_quantile.py` |

#### 0702. Logistic Quantile

$y=\mathrm{mu} + \exp\left(\mathrm{logscale}\right)\,\ln\left(\frac{x}{1 - x}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Logistic Quantile` |
| Parameters shown in results | `mu`, `logscale` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_logistic_quantile.py` |

#### 0703. Cauchy Quantile

$y=\mathrm{mu} + \exp\left(\mathrm{logscale}\right)\,\tan\left(\pi\,\left(x - 0.5\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Cauchy Quantile` |
| Parameters shown in results | `mu`, `logscale` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_cauchy_quantile.py` |

#### 0704. Smooth Laplace Quantile

$\begin{aligned} y ={}& \mathrm{mu} \\ &{} - \exp\left(\mathrm{logscale}\right)\,\tanh\left(\frac{0.5 - x}{1e-07}\right)\,\ln\left(\max\left(1 - 2\,\left\lvert x - 0.5 \right\rvert, 1e-12\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Smooth Laplace Quantile` |
| Parameters shown in results | `mu`, `logscale` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_laplace_quantile_smooth.py` |

#### 0705. Exponential Quantile

$y=\mathrm{shift} - \exp\left(\mathrm{logscale}\right)\,\ln\left(1 - x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Exponential Quantile` |
| Parameters shown in results | `shift`, `logscale` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_exponential_quantile.py` |

#### 0706. Weibull Quantile

$\begin{aligned} y ={}& \mathrm{shift} \\ &{} + \exp\left(\mathrm{logscale}\right)\,{-\ln\left(1 - x\right)}^{\frac{1}{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Weibull Quantile` |
| Parameters shown in results | `shift`, `logscale`, `logshape` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_weibull_quantile.py` |

#### 0707. Gumbel Maximum Quantile

$y=\mathrm{mu} - \exp\left(\mathrm{logscale}\right)\,\ln\left(-\ln\left(x\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Gumbel Maximum Quantile` |
| Parameters shown in results | `mu`, `logscale` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_gumbel_max_quantile.py` |

#### 0708. Gumbel Minimum Quantile

$y=\mathrm{mu} + \exp\left(\mathrm{logscale}\right)\,\ln\left(-\ln\left(1 - x\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Gumbel Minimum Quantile` |
| Parameters shown in results | `mu`, `logscale` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_gumbel_min_quantile.py` |

#### 0709. Frechet Quantile

$y=\exp\left(\mathrm{logscale}\right)\,{-\ln\left(x\right)}^{\frac{-1}{\exp\left(\mathrm{logshape}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Frechet Quantile` |
| Parameters shown in results | `logscale`, `logshape` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_frechet_quantile.py` |

#### 0710. Generalized Pareto Quantile

$\begin{aligned} y ={}& \mathrm{shift} \\ &{} + \frac{\exp\left(\mathrm{logscale}\right)\,\left({\left(1 - x\right)}^{-\exp\left(\mathrm{logxi}\right)} - 1\right)}{\exp\left(\mathrm{logxi}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Generalized Pareto Quantile` |
| Parameters shown in results | `shift`, `logscale`, `logxi` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_gpd_quantile.py` |

#### 0711. Log-Logistic Quantile

$y=\exp\left(\mathrm{logscale}\right)\,{\left(\frac{x}{1 - x}\right)}^{\frac{1}{\exp\left(\mathrm{logshape}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Log-Logistic Quantile` |
| Parameters shown in results | `logscale`, `logshape` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_loglogistic_quantile.py` |

#### 0712. Lomax Quantile

$y=\exp\left(\mathrm{logscale}\right)\,\left({\left(1 - x\right)}^{\frac{-1}{\exp\left(\mathrm{logshape}\right)}} - 1\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Lomax Quantile` |
| Parameters shown in results | `logscale`, `logshape` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_lomax_quantile.py` |

#### 0713. Rayleigh Quantile

$y=\exp\left(\mathrm{logscale}\right)\,\sqrt{-2\,\ln\left(1 - x\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Rayleigh Quantile` |
| Parameters shown in results | `logscale` |
| Parameter count | 1 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_rayleigh_quantile.py` |

#### 0714. Kumaraswamy Quantile

$y={\left(1 - {\left(1 - x\right)}^{\frac{1}{\exp\left(\mathrm{logbeta}\right)}}\right)}^{\frac{1}{\exp\left(\mathrm{logalpha}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Kumaraswamy Quantile` |
| Parameters shown in results | `logalpha`, `logbeta` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_kumaraswamy_quantile.py` |

#### 0715. Power-Distribution Quantile

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,{x}^{\frac{1}{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Power-Distribution Quantile` |
| Parameters shown in results | `lower`, `upper`, `logshape` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_power_distribution_quantile.py` |

#### 0716. Arcsine Quantile

$y=\mathrm{lower} + \left(\mathrm{upper} - \mathrm{lower}\right)\,{\sin\left(0.5\,\pi\,x\right)}^{2}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Arcsine Quantile` |
| Parameters shown in results | `lower`, `upper` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_arcsine_quantile.py` |

#### 0717. Smooth Symmetric Triangular Quantile

$\begin{aligned} y ={}& \mathrm{center} \\ &{} + \exp\left(\mathrm{loghalf}\right)\,\tanh\left(\frac{x - 0.5}{1e-07}\right)\,\left(1 - \sqrt{\max\left(1 - 2\,\left\lvert x - 0.5 \right\rvert, 0\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Smooth Symmetric Triangular Quantile` |
| Parameters shown in results | `center`, `loghalf` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_symmetric_triangular_quantile.py` |

#### 0718. Zipf Rank-Size Curve

$y=\mathrm{base} + \frac{\mathrm{amp}}{{x}^{\exp\left(\mathrm{logshape}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Zipf Rank-Size Curve` |
| Parameters shown in results | `base`, `amp`, `logshape` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_zipf_rank_size.py` |

#### 0719. Zipf-Mandelbrot Rank-Size Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(x + \exp\left(\mathrm{logshift}\right)\right)}^{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Zipf-Mandelbrot Rank-Size Curve` |
| Parameters shown in results | `base`, `amp`, `logshift`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_quantile_rank_zipf_mandelbrot_rank_size.py` |

#### 0720. Normal-Score Rank Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\sqrt{2}\,\tanh\left(\frac{2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1}{1e-08}\right)\,\sqrt{\max\left(\sqrt{\max\left({\left(\frac{2}{\pi\,0.147} + 0.5\,\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)\right)}^{2} - \frac{\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)}{0.147}, 0\right)} - \left(\frac{2}{\pi\,0.147} + 0.5\,\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)\right), 0\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Quantile and Rank Curves; Normal-Score Rank Curve` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | Approximate normal score for plotting positions. |
| Python file | `ext_statistical_quantile_rank_normal_score_rank.py` |

## Family 58: Statistical Extreme-Value Extensions

**Identifier:** `statistical_extreme_value_extensions`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** GEV, GPD, Frechet, reverse-Weibull, and Gumbel tail models.

#### 0721. GEV CDF Positive Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\max\left(1 + \frac{\exp\left(\mathrm{logxi}\right)\,\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}, 1e-12\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; GEV CDF Positive Shape` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logxi` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gev_cdf_positive_shape.py` |

#### 0722. GEV Survival Positive Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 - \exp\left(-\left({\max\left(1 + \frac{\exp\left(\mathrm{logxi}\right)\,\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}, 1e-12\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)}}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; GEV Survival Positive Shape` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logxi` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gev_survival_positive_shape.py` |

#### 0723. GEV PDF Positive Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\left({\max\left(1 + \frac{\exp\left(\mathrm{logxi}\right)\,\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}, 1e-12\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)}}\right)\right)\,{\max\left(1 + \frac{\exp\left(\mathrm{logxi}\right)\,\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}, 1e-12\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)} - 1}}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; GEV PDF Positive Shape` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logxi` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gev_pdf_positive_shape.py` |

#### 0724. GEV Hazard Positive Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\frac{\exp\left(-\left({\max\left(1 + \frac{\exp\left(\mathrm{logxi}\right)\,\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}, 1e-12\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)}}\right)\right)\,{\max\left(1 + \frac{\exp\left(\mathrm{logxi}\right)\,\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}, 1e-12\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)} - 1}}{\exp\left(\mathrm{logscale}\right)}}{\max\left(1 - \exp\left(-\left({\max\left(1 + \frac{\exp\left(\mathrm{logxi}\right)\,\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}, 1e-12\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)}}\right)\right), 1e-12\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; GEV Hazard Positive Shape` |
| Parameters shown in results | `base`, `mu`, `logscale`, `logxi` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gev_hazard_positive_shape.py` |

#### 0725. GEV Cumulative Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,-\ln\left(\max\left(1 - \exp\left(-\left({\max\left(1 + \frac{\exp\left(\mathrm{logxi}\right)\,\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}, 1e-12\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)}}\right)\right), 1e-12\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; GEV Cumulative Hazard` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logxi` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gev_cumulative_hazard.py` |

#### 0726. Generalized Pareto PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\left(1 + \frac{\exp\left(\mathrm{logxi}\right)\,x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)} - 1}}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Generalized Pareto PDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logxi` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gpd_pdf.py` |

#### 0727. Generalized Pareto Hazard

$y=\mathrm{base} + \frac{1}{\exp\left(\mathrm{logscale}\right) + \exp\left(\mathrm{logxi}\right)\,x}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Generalized Pareto Hazard` |
| Parameters shown in results | `base`, `logscale`, `logxi` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gpd_hazard.py` |

#### 0728. Generalized Pareto Cumulative Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\ln\left(1 + \frac{\exp\left(\mathrm{logxi}\right)\,x}{\exp\left(\mathrm{logscale}\right)}\right)}{\exp\left(\mathrm{logxi}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Generalized Pareto Cumulative Hazard` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logxi` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gpd_cumulative_hazard.py` |

#### 0729. Generalized Pareto Tail Quantile

$\begin{aligned} y ={}& \mathrm{shift} \\ &{} + \frac{\exp\left(\mathrm{logscale}\right)\,\left({\left(1 - x\right)}^{-\exp\left(\mathrm{logxi}\right)} - 1\right)}{\exp\left(\mathrm{logxi}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Generalized Pareto Tail Quantile` |
| Parameters shown in results | `shift`, `logscale`, `logxi` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gpd_quantile_tail.py` |

#### 0730. Frechet PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{\exp\left(\mathrm{logshape}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-1 - \exp\left(\mathrm{logshape}\right)}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logshape}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Frechet PDF` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_frechet_pdf.py` |

#### 0731. Frechet Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\frac{\exp\left(\mathrm{logshape}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-1 - \exp\left(\mathrm{logshape}\right)}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logshape}\right)}\right)\right)}{\max\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logshape}\right)}\right)\right), 1e-12\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Frechet Hazard` |
| Parameters shown in results | `base`, `logscale`, `logshape` |
| Parameter count | 3 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_frechet_hazard.py` |

#### 0732. Frechet Cumulative Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,-\ln\left(\max\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{-\exp\left(\mathrm{logshape}\right)}\right)\right), 1e-12\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Frechet Cumulative Hazard` |
| Parameters shown in results | `base`, `amp`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_frechet_cumulative_hazard.py` |

#### 0733. Frechet Quantile

$y=\exp\left(\mathrm{logscale}\right)\,{-\ln\left(x\right)}^{\frac{-1}{\exp\left(\mathrm{logshape}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Frechet Quantile` |
| Parameters shown in results | `logscale`, `logshape` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_frechet_quantile_tail.py` |

#### 0734. Reverse Weibull CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\max\left(\frac{\mathrm{endpoint} - x}{\exp\left(\mathrm{logscale}\right)}, 1e-12\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Reverse Weibull CDF` |
| Parameters shown in results | `base`, `amp`, `endpoint`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_reverse_weibull_cdf.py` |

#### 0735. Reverse Weibull PDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{\exp\left(\mathrm{logshape}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\max\left(\frac{\mathrm{endpoint} - x}{\exp\left(\mathrm{logscale}\right)}, 1e-12\right)}^{\exp\left(\mathrm{logshape}\right) - 1}\,\exp\left(-\left({\max\left(\frac{\mathrm{endpoint} - x}{\exp\left(\mathrm{logscale}\right)}, 1e-12\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Reverse Weibull PDF` |
| Parameters shown in results | `base`, `amp`, `endpoint`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_reverse_weibull_pdf.py` |

#### 0736. Gumbel Maximum Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\frac{\exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} + \exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right)\right)}{\exp\left(\mathrm{logscale}\right)}}{\max\left(1 - \exp\left(-\exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right), 1e-12\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Gumbel Maximum Hazard` |
| Parameters shown in results | `base`, `mu`, `logscale` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gumbel_max_hazard.py` |

#### 0737. Gumbel Maximum Cumulative Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,-\ln\left(\max\left(1 - \exp\left(-\exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right), 1e-12\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Gumbel Maximum Cumulative Hazard` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gumbel_max_cumulative_hazard.py` |

#### 0738. Gumbel Minimum Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\exp\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Gumbel Minimum Hazard` |
| Parameters shown in results | `base`, `mu`, `logscale` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gumbel_min_hazard.py` |

#### 0739. Gumbel Minimum Cumulative Hazard

$y=\mathrm{base} + \mathrm{amp}\,\exp\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Gumbel Minimum Cumulative Hazard` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_gumbel_min_cumulative_hazard.py` |

#### 0740. Penultimate Gumbel CDF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(-\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)} + \mathrm{curv}\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Extreme-Value Extensions; Penultimate Gumbel CDF` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `curv` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_extreme_value_extensions_penultimate_gumbel_cdf.py` |

## Family 59: Statistical Survival Cure and Frailty

**Identifier:** `statistical_survival_cure_frailty`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Cure-fraction, promotion-time, frailty, proportional-odds, and competing-risk survival curves.

#### 0741. Mixture-Cure Exponential Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{rawcure}\right)} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawcure}\right)}\right)\,\exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Mixture-Cure Exponential Survival` |
| Parameters shown in results | `base`, `amp`, `rawcure`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_mixture_cure_exponential.py` |

#### 0742. Mixture-Cure Weibull Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{rawcure}\right)} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawcure}\right)}\right)\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Mixture-Cure Weibull Survival` |
| Parameters shown in results | `base`, `amp`, `rawcure`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_mixture_cure_weibull.py` |

#### 0743. Mixture-Cure Gompertz Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{rawcure}\right)} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawcure}\right)}\right)\,\exp\left(-\exp\left(\mathrm{logeta}\right)\,\left(\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) - 1\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Mixture-Cure Gompertz Survival` |
| Parameters shown in results | `base`, `amp`, `rawcure`, `logeta`, `logb` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_mixture_cure_gompertz.py` |

#### 0744. Mixture-Cure Log-Logistic Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{rawcure}\right)} + \frac{1 - \frac{1}{1 + \exp\left(-\mathrm{rawcure}\right)}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Mixture-Cure Log-Logistic Survival` |
| Parameters shown in results | `base`, `amp`, `rawcure`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_mixture_cure_loglogistic.py` |

#### 0745. Mixture-Cure Lognormal Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{rawcure}\right)} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawcure}\right)}\right)\,0.5\,\mathrm{erfc}\left(\frac{\frac{\ln\left(x\right) - \mathrm{logmu}}{\exp\left(\mathrm{logsigma}\right)}}{\sqrt{2}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Mixture-Cure Lognormal Survival` |
| Parameters shown in results | `base`, `amp`, `rawcure`, `logmu`, `logsigma` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_mixture_cure_lognormal.py` |

#### 0746. Promotion-Time Exponential Cure

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logtheta}\right)\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Promotion-Time Exponential Cure` |
| Parameters shown in results | `base`, `amp`, `logtheta`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_promotion_time_exponential.py` |

#### 0747. Promotion-Time Weibull Cure

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logtheta}\right)\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Promotion-Time Weibull Cure` |
| Parameters shown in results | `base`, `amp`, `logtheta`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_promotion_time_weibull.py` |

#### 0748. Promotion-Time Gompertz Cure

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logtheta}\right)\,\left(1 - \exp\left(-\exp\left(\mathrm{logeta}\right)\,\left(\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) - 1\right)\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Promotion-Time Gompertz Cure` |
| Parameters shown in results | `base`, `amp`, `logtheta`, `logeta`, `logb` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_promotion_time_gompertz.py` |

#### 0749. Gamma-Frailty Exponential Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \frac{\exp\left(\mathrm{logtheta}\right)\,x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\frac{-1}{\exp\left(\mathrm{logtheta}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Gamma-Frailty Exponential Survival` |
| Parameters shown in results | `base`, `amp`, `logtheta`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_gamma_frailty_exponential.py` |

#### 0750. Gamma-Frailty Weibull Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \exp\left(\mathrm{logtheta}\right)\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)}^{\frac{-1}{\exp\left(\mathrm{logtheta}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Gamma-Frailty Weibull Survival` |
| Parameters shown in results | `base`, `amp`, `logtheta`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_gamma_frailty_weibull.py` |

#### 0751. Gamma-Frailty Gompertz Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \exp\left(\mathrm{logtheta}\right)\,\exp\left(\mathrm{logeta}\right)\,\left(\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) - 1\right)\right)}^{\frac{-1}{\exp\left(\mathrm{logtheta}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Gamma-Frailty Gompertz Survival` |
| Parameters shown in results | `base`, `amp`, `logtheta`, `logeta`, `logb` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_gamma_frailty_gompertz.py` |

#### 0752. Gamma-Frailty Log-Logistic Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \exp\left(\mathrm{logtheta}\right)\,\ln\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)}^{\frac{-1}{\exp\left(\mathrm{logtheta}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Gamma-Frailty Log-Logistic Survival` |
| Parameters shown in results | `base`, `amp`, `logtheta`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_gamma_frailty_loglogistic.py` |

#### 0753. Gamma-Frailty Weibull Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\frac{\exp\left(\mathrm{logshape}\right)}{\exp\left(\mathrm{logscale}\right)}\,{\left(\frac{\max\left(x, 1e-12\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right) - 1}}{1 + \exp\left(\mathrm{logtheta}\right)\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Gamma-Frailty Weibull Hazard` |
| Parameters shown in results | `base`, `logtheta`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_gamma_frailty_weibull_hazard.py` |

#### 0754. Gamma-Frailty Gompertz Hazard

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\exp\left(\mathrm{logeta}\right)\,\exp\left(\mathrm{logb}\right)\,\exp\left(\exp\left(\mathrm{logb}\right)\,x\right)}{1 + \exp\left(\mathrm{logtheta}\right)\,\exp\left(\mathrm{logeta}\right)\,\left(\exp\left(\exp\left(\mathrm{logb}\right)\,x\right) - 1\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Gamma-Frailty Gompertz Hazard` |
| Parameters shown in results | `base`, `logtheta`, `logeta`, `logb` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_gamma_frailty_gompertz_hazard.py` |

#### 0755. Proportional-Odds Weibull Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)}{\exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right) + \exp\left(\mathrm{logodds}\right)\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Proportional-Odds Weibull Survival` |
| Parameters shown in results | `base`, `amp`, `logodds`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_proportional_odds_weibull.py` |

#### 0756. Proportional-Odds Log-Logistic Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{1}{1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}}}{\frac{1}{1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}} + \exp\left(\mathrm{logodds}\right)\,\left(1 - \frac{1}{1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Proportional-Odds Log-Logistic Survival` |
| Parameters shown in results | `base`, `amp`, `logodds`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_proportional_odds_loglogistic.py` |

#### 0757. Competing-Risks Exponential Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left(\exp\left(\mathrm{logr1}\right) + \exp\left(\mathrm{logr2}\right)\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Competing-Risks Exponential Survival` |
| Parameters shown in results | `base`, `amp`, `logr1`, `logr2` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_competing_exponential_survival.py` |

#### 0758. Competing-Risks CIF Cause 1

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{\exp\left(\mathrm{logr1}\right)}{\exp\left(\mathrm{logr1}\right) + \exp\left(\mathrm{logr2}\right)}\,\left(1 - \exp\left(-\left(\exp\left(\mathrm{logr1}\right) + \exp\left(\mathrm{logr2}\right)\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Competing-Risks CIF Cause 1` |
| Parameters shown in results | `base`, `amp`, `logr1`, `logr2` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_competing_exponential_cif1.py` |

#### 0759. Competing-Risks CIF Cause 2

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\frac{\exp\left(\mathrm{logr2}\right)}{\exp\left(\mathrm{logr1}\right) + \exp\left(\mathrm{logr2}\right)}\,\left(1 - \exp\left(-\left(\exp\left(\mathrm{logr1}\right) + \exp\left(\mathrm{logr2}\right)\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Competing-Risks CIF Cause 2` |
| Parameters shown in results | `base`, `amp`, `logr1`, `logr2` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_competing_exponential_cif2.py` |

#### 0760. Additive-Hazard Survival

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left(\exp\left(\mathrm{loga}\right)\,x + \frac{\exp\left(\mathrm{logb}\right)\,{x}^{2}}{2}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Survival Cure and Frailty; Additive-Hazard Survival` |
| Parameters shown in results | `base`, `amp`, `loga`, `logb` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_survival_cure_frailty_additive_hazard_survival.py` |

## Family 60: Statistical Time-Series Correlation

**Identifier:** `statistical_time_series_correlation`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Continuous-lag autocorrelation models for stationary and seasonal processes.

#### 0761. AR(1)-Equivalent Exponential ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-\left\lvert x \right\rvert}{\exp\left(\mathrm{logtau}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; AR(1)-Equivalent Exponential ACF` |
| Parameters shown in results | `base`, `amp`, `logtau` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_ar1_continuous_acf.py` |

#### 0762. AR(2)-Type Damped Oscillatory ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-\left\lvert x \right\rvert}{\exp\left(\mathrm{logtau}\right)}\right)\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x + \mathrm{phase}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; AR(2)-Type Damped Oscillatory ACF` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logomega`, `phase` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_ar2_damped_acf.py` |

#### 0763. MA(1)-Type Compact ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\max\left(1 - \frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{loglag}\right)}, 0\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; MA(1)-Type Compact ACF` |
| Parameters shown in results | `base`, `amp`, `loglag` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_ma1_compact_acf.py` |

#### 0764. Gaussian ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x}{\exp\left(\mathrm{logtau}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Gaussian ACF` |
| Parameters shown in results | `base`, `amp`, `logtau` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_gaussian_acf.py` |

#### 0765. Matern 3/2 ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \frac{\sqrt{3}\,\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)\,\exp\left(-\left(\frac{\sqrt{3}\,\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Matern 3/2 ACF` |
| Parameters shown in results | `base`, `amp`, `logrange` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_matern32_acf.py` |

#### 0766. Matern 5/2 ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + \frac{\sqrt{5}\,\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)} + \frac{{\left(\frac{\sqrt{5}\,\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)}^{2}}{3}\right)\,\exp\left(-\left(\frac{\sqrt{5}\,\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Matern 5/2 ACF` |
| Parameters shown in results | `base`, `amp`, `logrange` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_matern52_acf.py` |

#### 0767. Cauchy Long-Memory ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + {\left(\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logalpha}\right)}\right)}^{\frac{-\exp\left(\mathrm{logbeta}\right)}{\exp\left(\mathrm{logalpha}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Cauchy Long-Memory ACF` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logalpha`, `logbeta` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_cauchy_acf.py` |

#### 0768. Rational Quadratic ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \frac{{x}^{2}}{2\,\exp\left(\mathrm{logalpha}\right)\,{\exp\left(\mathrm{logtau}\right)}^{2}}\right)}^{-\exp\left(\mathrm{logalpha}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Rational Quadratic ACF` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logalpha` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_rational_quadratic_acf.py` |

#### 0769. Power-Law ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(1 + \frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logtau}\right)}\right)}^{-\exp\left(\mathrm{logalpha}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Power-Law ACF` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logalpha` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_power_law_acf.py` |

#### 0770. Fractional Gaussian Noise ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left({\left\lvert x + 1 \right\rvert}^{2\,\frac{1}{1 + \exp\left(-\mathrm{rawh}\right)}} - 2\,{\left\lvert x \right\rvert}^{2\,\frac{1}{1 + \exp\left(-\mathrm{rawh}\right)}} + {\left\lvert x - 1 \right\rvert}^{2\,\frac{1}{1 + \exp\left(-\mathrm{rawh}\right)}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Fractional Gaussian Noise ACF` |
| Parameters shown in results | `base`, `amp`, `rawh` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_fractional_gaussian_noise_acf.py` |

#### 0771. Seasonal Exponential ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-\left\lvert x \right\rvert}{\exp\left(\mathrm{logtau}\right)}\right)\,\cos\left(\frac{2\,\pi\,x}{\exp\left(\mathrm{logperiod}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Seasonal Exponential ACF` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logperiod` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_seasonal_exponential_acf.py` |

#### 0772. Double-Exponential ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\exp\left(\frac{-\left\lvert x \right\rvert}{\exp\left(\mathrm{logt1}\right)}\right) + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\exp\left(\frac{-\left\lvert x \right\rvert}{\exp\left(\mathrm{logt2}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Double-Exponential ACF` |
| Parameters shown in results | `base`, `amp`, `raww`, `logt1`, `logt2` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_double_exponential_acf.py` |

#### 0773. Damped Sinc ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(\frac{-\left\lvert x + 1e-09 \right\rvert}{\exp\left(\mathrm{logtau}\right)}\right)\,\sin\left(\exp\left(\mathrm{logomega}\right)\,\left(x + 1e-09\right)\right)}{\exp\left(\mathrm{logomega}\right)\,\left(x + 1e-09\right) + 1e-12} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Damped Sinc ACF` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logomega` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | A small x offset avoids the removable singularity at zero. |
| Python file | `ext_statistical_time_series_correlation_damped_sinc_acf.py` |

#### 0774. Compact Triangular ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\max\left(1 - \frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logtau}\right)}, 0\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Compact Triangular ACF` |
| Parameters shown in results | `base`, `amp`, `logtau` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_compact_triangular_acf.py` |

#### 0775. Compact Spherical ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\max\left(1 - 1.5\,\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)} + 0.5\,{\left(\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)}^{3}, 0\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Compact Spherical ACF` |
| Parameters shown in results | `base`, `amp`, `logrange` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_compact_spherical_acf.py` |

#### 0776. Pure Cosine ACF

$y=\mathrm{base} + \mathrm{amp}\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x + \mathrm{phase}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Pure Cosine ACF` |
| Parameters shown in results | `base`, `amp`, `logomega`, `phase` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_cosine_acf.py` |

#### 0777. Two-Frequency ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-0\right)}\,\cos\left(\exp\left(\mathrm{logw1}\right)\,x\right) + \left(1 - \frac{1}{1 + \exp\left(-0\right)}\right)\,\cos\left(\exp\left(\mathrm{logw2}\right)\,x\right)\right)\,\exp\left(\frac{-\left\lvert x \right\rvert}{\exp\left(\mathrm{logtau}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Two-Frequency ACF` |
| Parameters shown in results | `base`, `amp`, `logw1`, `logw2`, `logtau` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_time_series_correlation_two_frequency_acf.py` |

#### 0778. Periodic Gaussian ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\frac{-2\,{\sin\left(\frac{\pi\,x}{\exp\left(\mathrm{logperiod}\right)}\right)}^{2}}{\exp\left(2\,\mathrm{loglength}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Periodic Gaussian ACF` |
| Parameters shown in results | `base`, `amp`, `logperiod`, `loglength` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_periodic_gaussian_acf.py` |

#### 0779. Stretched-Exponential ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left({\left(\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Stretched-Exponential ACF` |
| Parameters shown in results | `base`, `amp`, `logtau`, `logshape` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_stretched_exponential_acf.py` |

#### 0780. Oscillatory Cauchy ACF

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x\right)}{1 + {\left(\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logtau}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Time-Series Correlation; Oscillatory Cauchy ACF` |
| Parameters shown in results | `base`, `amp`, `logomega`, `logtau`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_time_series_correlation_oscillatory_cauchy_acf.py` |

## Family 61: Statistical Spectral-Density Models

**Identifier:** `statistical_spectral_density`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Parametric spectra for time-series, stochastic-process, and signal regression.

#### 0781. AR(1) Spectral Density

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\tanh\left(\mathrm{rawrho}\right)}^{2} - 2\,\tanh\left(\mathrm{rawrho}\right)\,\cos\left(x\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; AR(1) Spectral Density` |
| Parameters shown in results | `base`, `amp`, `rawrho` |
| Parameter count | 3 |
| Valid input domain | frequency x in radians |
| Notes | — |
| Python file | `ext_statistical_spectral_density_ar1_spectrum.py` |

#### 0782. AR(2)-Type Resonance Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 - \tanh\left(\mathrm{rawr}\right)\,\cos\left(x\right)\right)}^{2} + {\left(\tanh\left(\mathrm{rawr}\right)\,\sin\left(x\right)\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; AR(2)-Type Resonance Spectrum` |
| Parameters shown in results | `base`, `amp`, `rawr` |
| Parameter count | 3 |
| Valid input domain | frequency x in radians |
| Notes | — |
| Python file | `ext_statistical_spectral_density_ar2_resonance_spectrum.py` |

#### 0783. MA(1) Spectral Density

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(1 + {\mathrm{theta}}^{2} + 2\,\mathrm{theta}\,\cos\left(x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; MA(1) Spectral Density` |
| Parameters shown in results | `base`, `amp`, `theta` |
| Parameter count | 3 |
| Valid input domain | frequency x in radians |
| Notes | — |
| Python file | `ext_statistical_spectral_density_ma1_spectrum.py` |

#### 0784. Ornstein-Uhlenbeck Lorentzian Spectrum

$y=\mathrm{base} + \frac{\mathrm{amp}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logfc}\right)}\right)}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Ornstein-Uhlenbeck Lorentzian Spectrum` |
| Parameters shown in results | `base`, `amp`, `logfc` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_ou_lorentzian_spectrum.py` |

#### 0785. Matern 1/2 Spectrum

$y=\mathrm{base} + \frac{\mathrm{amp}}{{\exp\left(\mathrm{logk}\right)}^{2} + {x}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Matern 1/2 Spectrum` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_matern12_spectrum.py` |

#### 0786. Matern 3/2 Spectrum

$y=\mathrm{base} + \frac{\mathrm{amp}}{{\left({\exp\left(\mathrm{logk}\right)}^{2} + {x}^{2}\right)}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Matern 3/2 Spectrum` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_matern32_spectrum.py` |

#### 0787. Matern 5/2 Spectrum

$y=\mathrm{base} + \frac{\mathrm{amp}}{{\left({\exp\left(\mathrm{logk}\right)}^{2} + {x}^{2}\right)}^{3}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Matern 5/2 Spectrum` |
| Parameters shown in results | `base`, `amp`, `logk` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_matern52_spectrum.py` |

#### 0788. Power-Law Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(x + \exp\left(\mathrm{logf0}\right)\right)}^{\exp\left(\mathrm{logalpha}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Power-Law Spectrum` |
| Parameters shown in results | `base`, `amp`, `logf0`, `logalpha` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_power_law_spectrum.py` |

#### 0789. White Plus Pink Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{logwhite}\right) \\ &{} + \frac{\mathrm{amp}}{x + \exp\left(\mathrm{logf0}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; White Plus Pink Spectrum` |
| Parameters shown in results | `base`, `logwhite`, `amp`, `logf0` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_white_plus_pink_spectrum.py` |

#### 0790. Broken Power-Law Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{x}{\exp\left(\mathrm{logfb}\right)}\right)}^{-\exp\left(\mathrm{logalpha1}\right)}\,{\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logfb}\right)}\right)}^{1}\right)}^{\frac{\exp\left(\mathrm{logalpha1}\right) - \exp\left(\mathrm{logalpha2}\right)}{1}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Broken Power-Law Spectrum` |
| Parameters shown in results | `base`, `amp`, `logfb`, `logalpha1`, `logalpha2` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_spectral_density_broken_power_law_spectrum.py` |

#### 0791. Gaussian Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{f0}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Gaussian Spectrum` |
| Parameters shown in results | `base`, `amp`, `f0`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_gaussian_spectrum.py` |

#### 0792. Lognormal Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{\ln\left(x\right) - \mathrm{mu}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right)}{x\,\exp\left(\mathrm{logwidth}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Lognormal Spectrum` |
| Parameters shown in results | `base`, `amp`, `mu`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_lognormal_spectrum.py` |

#### 0793. Bandpass Lorentzian Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{x - \mathrm{f0}}{\exp\left(\mathrm{logbandwidth}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Bandpass Lorentzian Spectrum` |
| Parameters shown in results | `base`, `amp`, `f0`, `logbandwidth` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_bandpass_lorentzian.py` |

#### 0794. Double-Lorentzian Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{a1}}{1 + {\left(\frac{x - \mathrm{f1}}{\max\left(\frac{\left\lvert \mathrm{f2} - \mathrm{f1} \right\rvert}{2}, 1e-12\right)}\right)}^{2}} \\ &{} + \frac{\mathrm{a2}}{1 + {\left(\frac{x - \mathrm{f2}}{\max\left(\frac{\left\lvert \mathrm{f2} - \mathrm{f1} \right\rvert}{2}, 1e-12\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Double-Lorentzian Spectrum` |
| Parameters shown in results | `base`, `a1`, `f1`, `a2`, `f2` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_spectral_density_double_lorentzian_spectrum.py` |

#### 0795. Damped-Oscillator Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left({\exp\left(\mathrm{logf0}\right)}^{2} - {x}^{2}\right)}^{2} + {\left(2\,\frac{1}{1 + \exp\left(-\mathrm{rawzeta}\right)}\,\exp\left(\mathrm{logf0}\right)\,x\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Damped-Oscillator Spectrum` |
| Parameters shown in results | `base`, `amp`, `logf0`, `rawzeta` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_damped_oscillator_spectrum.py` |

#### 0796. Von Karman Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{{\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logf0}\right)}\right)}^{2}\right)}^{\frac{5}{6}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Von Karman Spectrum` |
| Parameters shown in results | `base`, `amp`, `logf0` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_von_karman_spectrum.py` |

#### 0797. Kaimal Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,x}{{\left(1 + \frac{x}{\exp\left(\mathrm{logf0}\right)}\right)}^{\frac{5}{3}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Kaimal Spectrum` |
| Parameters shown in results | `base`, `amp`, `logf0` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_kaimal_spectrum.py` |

#### 0798. Pierson-Moskowitz Spectral Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{x}^{-5}\,\exp\left(-\exp\left(\mathrm{logbeta}\right)\,{\left(\frac{\exp\left(\mathrm{logfp}\right)}{x}\right)}^{4}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Pierson-Moskowitz Spectral Shape` |
| Parameters shown in results | `base`, `amp`, `logfp`, `logbeta` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_pierson_moskowitz_shape.py` |

#### 0799. Butterworth Low-Pass Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logfc}\right)}\right)}^{2\,\exp\left(\mathrm{logorder}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Butterworth Low-Pass Spectrum` |
| Parameters shown in results | `base`, `amp`, `logfc`, `logorder` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_butterworth_lowpass_spectrum.py` |

#### 0800. Butterworth Band-Pass Spectrum

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{1 + {\left\lvert \frac{{x}^{2} - {\exp\left(\mathrm{logf0}\right)}^{2}}{\exp\left(\mathrm{logbandwidth}\right)\,x + 1e-12} \right\rvert}^{2\,\exp\left(\mathrm{logorder}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Spectral-Density Models; Butterworth Band-Pass Spectrum` |
| Parameters shown in results | `base`, `amp`, `logf0`, `logbandwidth`, `logorder` |
| Parameter count | 5 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_spectral_density_butterworth_bandpass_spectrum.py` |

## Family 62: Statistical Covariance Models

**Identifier:** `statistical_covariance_functions`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Stationary, periodic, compact-support, and Gaussian-process covariance models.

#### 0801. Squared-Exponential Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,\exp\left(-0.5\,{\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Squared-Exponential Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_squared_exponential_covariance.py` |

#### 0802. Exponential Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,\exp\left(\frac{-\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Exponential Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_exponential_covariance.py` |

#### 0803. Matern 3/2 Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,\left(1 + \frac{\sqrt{3}\,\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)\,\exp\left(-\left(\frac{\sqrt{3}\,\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Matern 3/2 Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_matern32_covariance.py` |

#### 0804. Matern 5/2 Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,\left(1 + \frac{\sqrt{5}\,\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)} + \frac{{\left(\frac{\sqrt{5}\,\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)}^{2}}{3}\right)\,\exp\left(-\left(\frac{\sqrt{5}\,\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Matern 5/2 Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_matern52_covariance.py` |

#### 0805. Rational Quadratic Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,{\left(1 + \frac{{x}^{2}}{2\,\exp\left(\mathrm{logalpha}\right)\,{\exp\left(\mathrm{logrange}\right)}^{2}}\right)}^{-\exp\left(\mathrm{logalpha}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Rational Quadratic Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange`, `logalpha` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_rational_quadratic_covariance.py` |

#### 0806. Periodic Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,\exp\left(\frac{-2\,{\sin\left(\frac{\pi\,x}{\exp\left(\mathrm{logperiod}\right)}\right)}^{2}}{{\exp\left(\mathrm{loglength}\right)}^{2}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Periodic Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logperiod`, `loglength` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_periodic_covariance.py` |

#### 0807. Locally Periodic Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,\exp\left(-0.5\,{\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}\right)}^{2} - \frac{2\,{\sin\left(\frac{\pi\,x}{\exp\left(\mathrm{logperiod}\right)}\right)}^{2}}{{\exp\left(\mathrm{loglength}\right)}^{2}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Locally Periodic Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange`, `logperiod`, `loglength` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_locally_periodic_covariance.py` |

#### 0808. Linear Covariance

$y=\mathrm{offset} + \mathrm{slope}\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Linear Covariance` |
| Parameters shown in results | `offset`, `slope` |
| Parameter count | 2 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_linear_covariance.py` |

#### 0809. Polynomial Covariance

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,{\left(c + x\right)}^{\exp\left(\mathrm{logdegree}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Polynomial Covariance` |
| Parameters shown in results | `offset`, `logvariance`, `c`, `logdegree` |
| Parameter count | 4 |
| Valid input domain | c + x > 0 |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_polynomial_covariance.py` |

#### 0810. Cauchy Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,{\left(1 + {\left(\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)}^{\exp\left(\mathrm{logalpha}\right)}\right)}^{\frac{-\exp\left(\mathrm{logbeta}\right)}{\exp\left(\mathrm{logalpha}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Cauchy Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange`, `logalpha`, `logbeta` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_cauchy_covariance.py` |

#### 0811. Generalized Cauchy Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \frac{\exp\left(\mathrm{logvariance}\right)}{{\left(1 + {\left(\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)}^{\exp\left(\mathrm{logalpha}\right)}\right)}^{\exp\left(\mathrm{logbeta}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Generalized Cauchy Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange`, `logalpha`, `logbeta` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_generalized_cauchy_covariance.py` |

#### 0812. Power-Exponential Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,\exp\left(-\left({\left(\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)}^{\exp\left(\mathrm{logpower}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Power-Exponential Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange`, `logpower` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_power_exponential_covariance.py` |

#### 0813. Cosine Covariance

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Cosine Covariance` |
| Parameters shown in results | `offset`, `logvariance`, `logomega` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_cosine_covariance.py` |

#### 0814. Damped-Cosine Covariance

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,\exp\left(\frac{-\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Damped-Cosine Covariance` |
| Parameters shown in results | `offset`, `logvariance`, `logrange`, `logomega` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_damped_cosine_covariance.py` |

#### 0815. Sinc Covariance

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \frac{\exp\left(\mathrm{logvariance}\right)\,\sin\left(\exp\left(\mathrm{logomega}\right)\,\left(x + 1e-09\right)\right)}{\exp\left(\mathrm{logomega}\right)\,\left(x + 1e-09\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Sinc Covariance` |
| Parameters shown in results | `offset`, `logvariance`, `logomega` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_sinc_covariance.py` |

#### 0816. Triangular Compact Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,\max\left(1 - \frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}, 0\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Triangular Compact Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_triangular_compact_covariance.py` |

#### 0817. Spherical Compact Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,\max\left(1 - 1.5\,\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)} + 0.5\,{\left(\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)}^{3}, 0\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Spherical Compact Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_spherical_compact_covariance.py` |

#### 0818. Wendland C2 Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,{\max\left(1 - \frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}, 0\right)}^{4}\,\left(1 + 4\,\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Wendland C2 Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_wendland_c2_covariance.py` |

#### 0819. Wendland C4 Covariance

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logvariance}\right)\,{\max\left(1 - \frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}, 0\right)}^{6}\,\left(1 + 6\,\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)} + \frac{35\,{\left(\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logrange}\right)}\right)}^{2}}{3}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Wendland C4 Covariance` |
| Parameters shown in results | `nugget`, `logvariance`, `logrange` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_wendland_c4_covariance.py` |

#### 0820. Smooth Nugget Covariance

$\begin{aligned} y ={}& \mathrm{offset} \\ &{} + \exp\left(\mathrm{lognugget}\right)\,\exp\left(-0.5\,{\left(\frac{x}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Covariance Models; Smooth Nugget Covariance` |
| Parameters shown in results | `offset`, `lognugget`, `logwidth` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_covariance_functions_smooth_nugget_covariance.py` |

## Family 63: Statistical Variogram Models

**Identifier:** `statistical_variogram_functions`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Classical, nested, oscillatory, and bounded semivariogram models.

#### 0821. Pure Nugget Variogram

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\left(1 - \exp\left(\frac{-\left\lvert x \right\rvert}{\exp\left(\mathrm{logwidth}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Pure Nugget Variogram` |
| Parameters shown in results | `base`, `logsill`, `logwidth` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_pure_nugget_variogram.py` |

#### 0822. Linear Variogram

$y=\mathrm{nugget} + \exp\left(\mathrm{logslope}\right)\,x$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Linear Variogram` |
| Parameters shown in results | `nugget`, `logslope` |
| Parameter count | 2 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_linear_variogram.py` |

#### 0823. Power Variogram

$y=\mathrm{nugget} + \exp\left(\mathrm{logscale}\right)\,{x}^{\frac{2}{1 + \exp\left(-\mathrm{rawp}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Power Variogram` |
| Parameters shown in results | `nugget`, `logscale`, `rawp` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_power_variogram.py` |

#### 0824. Exponential Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logrange}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Exponential Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_exponential_variogram.py` |

#### 0825. Gaussian Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}\right)}^{2}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Gaussian Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_gaussian_variogram.py` |

#### 0826. Spherical Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\min\left(1.5\,\min\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}, 1\right) - 0.5\,{\min\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}, 1\right)}^{3}, 1\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Spherical Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_spherical_variogram.py` |

#### 0827. Cubic Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\min\left(7\,{\min\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}, 1\right)}^{2} - 8.75\,{\min\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}, 1\right)}^{3} + 3.5\,{\min\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}, 1\right)}^{5} - 0.75\,{\min\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}, 1\right)}^{7}, 1\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Cubic Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_cubic_variogram.py` |

#### 0828. Pentaspherical Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\min\left(1.875\,\min\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}, 1\right) - 1.25\,{\min\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}, 1\right)}^{3} + 0.375\,{\min\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}, 1\right)}^{5}, 1\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Pentaspherical Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_pentaspherical_variogram.py` |

#### 0829. Hole-Effect Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\left(1 - \frac{\sin\left(\exp\left(\mathrm{logomega}\right)\,\left(x + 1e-09\right)\right)}{\exp\left(\mathrm{logomega}\right)\,\left(x + 1e-09\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Hole-Effect Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logomega` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_hole_effect_variogram.py` |

#### 0830. Damped Hole-Effect Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logrange}\right)}\right)\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Damped Hole-Effect Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange`, `logomega` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_damped_hole_variogram.py` |

#### 0831. Matern 3/2 Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\left(1 - \left(1 + \frac{\sqrt{3}\,x}{\exp\left(\mathrm{logrange}\right)}\right)\,\exp\left(-\left(\frac{\sqrt{3}\,x}{\exp\left(\mathrm{logrange}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Matern 3/2 Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_matern32_variogram.py` |

#### 0832. Matern 5/2 Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\left(1 - \left(1 + \frac{\sqrt{5}\,x}{\exp\left(\mathrm{logrange}\right)} + \frac{{\left(\frac{\sqrt{5}\,x}{\exp\left(\mathrm{logrange}\right)}\right)}^{2}}{3}\right)\,\exp\left(-\left(\frac{\sqrt{5}\,x}{\exp\left(\mathrm{logrange}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Matern 5/2 Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_matern52_variogram.py` |

#### 0833. Cauchy Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\left(1 - {\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}\right)}^{\exp\left(\mathrm{logalpha}\right)}\right)}^{\frac{-\exp\left(\mathrm{logbeta}\right)}{\exp\left(\mathrm{logalpha}\right)}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Cauchy Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange`, `logalpha`, `logbeta` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_cauchy_variogram.py` |

#### 0834. Stable Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}\right)}^{\frac{2}{1 + \exp\left(-\mathrm{rawp}\right)}}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Stable Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange`, `rawp` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_stable_variogram.py` |

#### 0835. Periodic Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\left(1 - \exp\left(\frac{-2\,{\sin\left(\frac{\pi\,x}{\exp\left(\mathrm{logperiod}\right)}\right)}^{2}}{\exp\left(2\,\mathrm{loglength}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Periodic Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logperiod`, `loglength` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_periodic_variogram.py` |

#### 0836. Nested Exponential-Gaussian Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logs1}\right)\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logr1}\right)}\right)\right) \\ &{} + \exp\left(\mathrm{logs2}\right)\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logr2}\right)}\right)}^{2}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Nested Exponential-Gaussian Variogram` |
| Parameters shown in results | `nugget`, `logs1`, `logr1`, `logs2`, `logr2` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_nested_exp_gaussian_variogram.py` |

#### 0837. Nested Spherical-Exponential Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logs1}\right)\,\min\left(1.5\,\min\left(\frac{x}{\exp\left(\mathrm{logr1}\right)}, 1\right) - 0.5\,{\min\left(\frac{x}{\exp\left(\mathrm{logr1}\right)}, 1\right)}^{3}, 1\right) \\ &{} + \exp\left(\mathrm{logs2}\right)\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logr2}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Nested Spherical-Exponential Variogram` |
| Parameters shown in results | `nugget`, `logs1`, `logr1`, `logs2`, `logr2` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_nested_spherical_exponential_variogram.py` |

#### 0838. Logarithmic Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logscale}\right)\,\ln\left(1 + \frac{x}{\exp\left(\mathrm{logrange}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Logarithmic Variogram` |
| Parameters shown in results | `nugget`, `logscale`, `logrange` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_logarithmic_variogram.py` |

#### 0839. Bounded Power Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \frac{\exp\left(\mathrm{logsill}\right)\,{\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}\right)}^{\exp\left(\mathrm{logpower}\right)}}{1 + {\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}\right)}^{\exp\left(\mathrm{logpower}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Bounded Power Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange`, `logpower` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_bounded_power_variogram.py` |

#### 0840. Generalized Cauchy Variogram

$\begin{aligned} y ={}& \mathrm{nugget} \\ &{} + \exp\left(\mathrm{logsill}\right)\,\left(1 - {\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logrange}\right)}\right)}^{\exp\left(\mathrm{logalpha}\right)}\right)}^{-\exp\left(\mathrm{logbeta}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Variogram Models; Generalized Cauchy Variogram` |
| Parameters shown in results | `nugget`, `logsill`, `logrange`, `logalpha`, `logbeta` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_variogram_functions_generalized_cauchy_variogram.py` |

## Family 64: Statistical Bayesian Prior Shapes

**Identifier:** `statistical_bayesian_prior_shapes`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Common Bayesian prior densities and shrinkage-prior kernels.

#### 0841. Normal Prior Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Normal Prior Shape` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_normal_prior.py` |

#### 0842. Laplace Prior Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(\frac{-\left\lvert x - \mathrm{mu} \right\rvert}{\exp\left(\mathrm{logscale}\right)}\right)}{2\,\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Laplace Prior Shape` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_laplace_prior.py` |

#### 0843. Cauchy Prior Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\pi\,\exp\left(\mathrm{logscale}\right)\,\left(1 + {\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Cauchy Prior Shape` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_cauchy_prior.py` |

#### 0844. Student-t Prior Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\left(1 + \frac{{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}}{\exp\left(\mathrm{lognu}\right)}\right)}^{\frac{-\left(\exp\left(\mathrm{lognu}\right) + 1\right)}{2}}}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Student-t Prior Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `lognu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_student_t_prior.py` |

#### 0845. Logistic Prior Shape

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(\frac{-\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}\right)}{\exp\left(\mathrm{logscale}\right)\,{\left(1 + \exp\left(\frac{-\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}\right)\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Logistic Prior Shape` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_logistic_prior.py` |

#### 0846. Horseshoe Prior Proxy

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\ln\left(1 + {\left(\frac{\exp\left(\mathrm{logscale}\right)}{\left\lvert x - \mathrm{mu} \right\rvert + 1e-12}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Horseshoe Prior Proxy` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_horseshoe_prior_proxy.py` |

#### 0847. Regularized Horseshoe Prior Proxy

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\ln\left(1 + \frac{{\exp\left(\mathrm{logscale}\right)}^{2}}{{\exp\left(\mathrm{logcap}\right)}^{2} + {\left(x - \mathrm{mu}\right)}^{2}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Regularized Horseshoe Prior Proxy` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale`, `logcap` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_regularized_horseshoe_prior.py` |

#### 0848. Ridge Gaussian Penalty Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{loglambda}\right)\,{\left(x - \mathrm{mu}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Ridge Gaussian Penalty Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `loglambda` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_ridge_prior.py` |

#### 0849. Lasso Laplace Penalty Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{loglambda}\right)\,\left\lvert x - \mathrm{mu} \right\rvert\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Lasso Laplace Penalty Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `loglambda` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_lasso_prior.py` |

#### 0850. Elastic-Net Prior Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logl1}\right)\,\left\lvert x - \mathrm{mu} \right\rvert - \exp\left(\mathrm{logl2}\right)\,{\left(x - \mathrm{mu}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Elastic-Net Prior Kernel` |
| Parameters shown in results | `base`, `amp`, `mu`, `logl1`, `logl2` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_elastic_net_prior.py` |

#### 0851. Spike-and-Slab Prior

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logspike}\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logspike}\right)} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{raww}\right)}\right)\,\frac{\exp\left(-0.5\,{\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logspike} + 1.60943791243\right)}\right)}^{2}\right)}{\exp\left(\mathrm{logspike} + 1.60943791243\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Spike-and-Slab Prior` |
| Parameters shown in results | `base`, `amp`, `raww`, `mu`, `logspike` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_bayesian_prior_shapes_spike_slab_prior.py` |

#### 0852. Half-Normal Prior

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\mathrm{erf}\left(\frac{x}{\sqrt{2}\,\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Half-Normal Prior` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | Cumulative half-normal prior shape. |
| Python file | `ext_statistical_bayesian_prior_shapes_half_normal_prior.py` |

#### 0853. Half-Cauchy Prior

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,2}{\pi\,\exp\left(\mathrm{logscale}\right)\,\left(1 + {\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Half-Cauchy Prior` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_half_cauchy_prior.py` |

#### 0854. Half Student-t Prior Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,{\left(1 + \frac{{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}}{\exp\left(\mathrm{lognu}\right)}\right)}^{\frac{-\left(\exp\left(\mathrm{lognu}\right) + 1\right)}{2}}}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Half Student-t Prior Kernel` |
| Parameters shown in results | `base`, `amp`, `logscale`, `lognu` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_half_student_prior.py` |

#### 0855. Exponential Prior

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)}{\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Exponential Prior` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_exponential_prior.py` |

#### 0856. Gamma Prior Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{x}^{\exp\left(\mathrm{logshape}\right) - 1}\,\exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Gamma Prior Kernel` |
| Parameters shown in results | `base`, `amp`, `logshape`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_gamma_prior_kernel.py` |

#### 0857. Inverse-Gamma Prior Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{x}^{-\exp\left(\mathrm{logshape}\right) - 1}\,\exp\left(\frac{-\exp\left(\mathrm{logscale}\right)}{x}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Inverse-Gamma Prior Kernel` |
| Parameters shown in results | `base`, `amp`, `logshape`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_inverse_gamma_prior_kernel.py` |

#### 0858. Lognormal Prior

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{\ln\left(x\right) - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)}{x\,\exp\left(\mathrm{logscale}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Lognormal Prior` |
| Parameters shown in results | `base`, `amp`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x > 0 |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_lognormal_prior.py` |

#### 0859. Beta Prior Kernel

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{x}^{\exp\left(\mathrm{logalpha}\right) - 1}\,{\left(1 - x\right)}^{\exp\left(\mathrm{logbeta}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Beta Prior Kernel` |
| Parameters shown in results | `base`, `amp`, `logalpha`, `logbeta` |
| Parameter count | 4 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_beta_prior_kernel.py` |

#### 0860. Kumaraswamy Prior

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(\mathrm{logalpha}\right)\,\exp\left(\mathrm{logbeta}\right)\,{x}^{\exp\left(\mathrm{logalpha}\right) - 1}\,{\left(1 - {x}^{\exp\left(\mathrm{logalpha}\right)}\right)}^{\exp\left(\mathrm{logbeta}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bayesian Prior Shapes; Kumaraswamy Prior` |
| Parameters shown in results | `base`, `amp`, `logalpha`, `logbeta` |
| Parameter count | 4 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_bayesian_prior_shapes_kumaraswamy_prior.py` |

## Family 65: Statistical Entropy and Information Curves

**Identifier:** `statistical_entropy_information`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Entropy, divergence, scoring-rule, and information models for probability regression.

#### 0861. Bernoulli Entropy

$\begin{aligned} y ={}& \mathrm{base} \\ &{} - \mathrm{amp}\,\left(x\,\ln\left(x\right) + \left(1 - x\right)\,\ln\left(1 - x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Bernoulli Entropy` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_bernoulli_entropy.py` |

#### 0862. Binary Cross-Entropy

$\begin{aligned} y ={}& \mathrm{base} \\ &{} - \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\,\ln\left(x\right) + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)\,\ln\left(1 - x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Binary Cross-Entropy` |
| Parameters shown in results | `base`, `amp`, `rawq` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_binary_cross_entropy.py` |

#### 0863. Bernoulli KL Divergence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(x\,\ln\left(\frac{x}{\frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}}\right) + \left(1 - x\right)\,\ln\left(\frac{1 - x}{1 - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Bernoulli KL Divergence` |
| Parameters shown in results | `base`, `amp`, `rawq` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_bernoulli_kl.py` |

#### 0864. Reverse Bernoulli KL Divergence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\,\ln\left(\frac{\frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}}{x}\right) + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)\,\ln\left(\frac{1 - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}}{1 - x}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Reverse Bernoulli KL Divergence` |
| Parameters shown in results | `base`, `amp`, `rawq` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_reverse_bernoulli_kl.py` |

#### 0865. Bernoulli Jensen-Shannon Divergence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,0.5\,\left(x\,\ln\left(\frac{x}{0.5\,\left(x + \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)}\right) + \left(1 - x\right)\,\ln\left(\frac{1 - x}{1 - 0.5\,\left(x + \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)}\right) + \left(\frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\,\ln\left(\frac{\frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}}{0.5\,\left(x + \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)}\right) + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)\,\ln\left(\frac{1 - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}}{1 - 0.5\,\left(x + \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Bernoulli Jensen-Shannon Divergence` |
| Parameters shown in results | `base`, `amp`, `rawq` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_jensen_shannon_bernoulli.py` |

#### 0866. Bernoulli Hellinger Squared

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left({\left(\sqrt{x} - \sqrt{\frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}}\right)}^{2} + {\left(\sqrt{1 - x} - \sqrt{1 - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}}\right)}^{2}\right)}{2} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Bernoulli Hellinger Squared` |
| Parameters shown in results | `base`, `amp`, `rawq` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_hellinger_squared_bernoulli.py` |

#### 0867. Bernoulli Total Variation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\sqrt{{\left(x - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)}^{2} + {\exp\left(\mathrm{logsmooth}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Bernoulli Total Variation` |
| Parameters shown in results | `base`, `amp`, `rawq`, `logsmooth` |
| Parameter count | 4 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_total_variation_bernoulli.py` |

#### 0868. Bernoulli Chi-Square Divergence

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{{\left(x - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)}^{2}}{\frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}} + \frac{{\left(x - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)}^{2}}{1 - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Bernoulli Chi-Square Divergence` |
| Parameters shown in results | `base`, `amp`, `rawq` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_chi_square_divergence_bernoulli.py` |

#### 0869. Bernoulli Bhattacharyya Coefficient

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\sqrt{x\,\frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}} + \sqrt{\left(1 - x\right)\,\left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Bernoulli Bhattacharyya Coefficient` |
| Parameters shown in results | `base`, `amp`, `rawq` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_bhattacharyya_coefficient.py` |

#### 0870. Bernoulli Bhattacharyya Distance

$\begin{aligned} y ={}& \mathrm{base} \\ &{} - \mathrm{amp}\,\ln\left(\sqrt{x\,\frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}} + \sqrt{\left(1 - x\right)\,\left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Bernoulli Bhattacharyya Distance` |
| Parameters shown in results | `base`, `amp`, `rawq` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_bhattacharyya_distance.py` |

#### 0871. Binary Renyi Entropy

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\ln\left({x}^{0.2 + \frac{1.6}{1 + \exp\left(-\mathrm{rawalpha}\right)}} + {\left(1 - x\right)}^{0.2 + \frac{1.6}{1 + \exp\left(-\mathrm{rawalpha}\right)}}\right)}{1 - \left(0.2 + \frac{1.6}{1 + \exp\left(-\mathrm{rawalpha}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Binary Renyi Entropy` |
| Parameters shown in results | `base`, `amp`, `rawalpha` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_renyi_entropy_binary.py` |

#### 0872. Binary Tsallis Entropy

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(1 - {x}^{1.2 + \exp\left(\mathrm{rawq}\right)} - {\left(1 - x\right)}^{1.2 + \exp\left(\mathrm{rawq}\right)}\right)}{1.2 + \exp\left(\mathrm{rawq}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Binary Tsallis Entropy` |
| Parameters shown in results | `base`, `amp`, `rawq` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_tsallis_entropy_binary.py` |

#### 0873. Binary Log Score

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{rawtarget}\right)}\,\ln\left(x\right) + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawtarget}\right)}\right)\,\ln\left(1 - x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Binary Log Score` |
| Parameters shown in results | `base`, `amp`, `rawtarget` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_log_score_binary.py` |

#### 0874. Binary Brier Score

$y=\mathrm{base} + \mathrm{amp}\,{\left(x - \frac{1}{1 + \exp\left(-\mathrm{rawtarget}\right)}\right)}^{2}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Binary Brier Score` |
| Parameters shown in results | `base`, `amp`, `rawtarget` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_brier_score_binary.py` |

#### 0875. Binary Spherical Score

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(\frac{1}{1 + \exp\left(-\mathrm{rawtarget}\right)}\,x + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawtarget}\right)}\right)\,\left(1 - x\right)\right)}{\sqrt{{x}^{2} + {\left(1 - x\right)}^{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Binary Spherical Score` |
| Parameters shown in results | `base`, `amp`, `rawtarget` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_spherical_score_binary.py` |

#### 0876. Bernoulli Fisher Information

$y=\mathrm{base} + \frac{\mathrm{amp}}{x\,\left(1 - x\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Bernoulli Fisher Information` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_bernoulli_fisher_information.py` |

#### 0877. Logit Information Transform

$y=\mathrm{base} + \mathrm{amp}\,\ln\left(\frac{x}{1 - x}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Logit Information Transform` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_logit_information_transform.py` |

#### 0878. Binomial Deviance Residual Magnitude

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\sqrt{\max\left(2\,\left(x\,\ln\left(\frac{x}{\frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}}\right) + \left(1 - x\right)\,\ln\left(\frac{1 - x}{1 - \frac{1}{1 + \exp\left(-\mathrm{rawq}\right)}}\right)\right), 0\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Binomial Deviance Residual Magnitude` |
| Parameters shown in results | `base`, `amp`, `rawq` |
| Parameter count | 3 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_deviance_residual_magnitude.py` |

#### 0879. Binary Gini Impurity

$y=\mathrm{base} + \mathrm{amp}\,2\,x\,\left(1 - x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Binary Gini Impurity` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_gini_impurity.py` |

#### 0880. Binary Perplexity

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\left(x\,\ln\left(x\right) + \left(1 - x\right)\,\ln\left(1 - x\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Entropy and Information Curves; Binary Perplexity` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_entropy_information_binary_perplexity.py` |

## Family 66: Statistical Power and Operating-Characteristic Curves

**Identifier:** `statistical_power_operating_characteristic`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Power, ROC, precision-recall, threshold, and diagnostic operating curves.

#### 0881. Logistic Power Curve

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(\frac{-\left(x - \mathrm{x50}\right)}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Logistic Power Curve` |
| Parameters shown in results | `lower`, `upper`, `x50`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_logistic_power_curve.py` |

#### 0882. Probit Power Curve

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,0.5\,\left(1 + \mathrm{erf}\left(\frac{x - \mathrm{x50}}{\sqrt{2}\,\exp\left(\mathrm{logscale}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Probit Power Curve` |
| Parameters shown in results | `lower`, `upper`, `x50`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_probit_power_curve.py` |

#### 0883. Complementary Log-Log Power Curve

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\left(1 - \exp\left(-\exp\left(\frac{x - \mathrm{x50}}{\exp\left(\mathrm{logscale}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Complementary Log-Log Power Curve` |
| Parameters shown in results | `lower`, `upper`, `x50`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_cloglog_power_curve.py` |

#### 0884. Weibull Power Curve

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\left(1 - \exp\left(-\left({\left(\frac{\max\left(x - \mathrm{x0}, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Weibull Power Curve` |
| Parameters shown in results | `lower`, `upper`, `x0`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_weibull_power_curve.py` |

#### 0885. Normal Location-Test Power Approximation

$\begin{aligned} y ={}& \frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}\right)\,0.5\,\left(1 + \mathrm{erf}\left(\frac{\frac{\sqrt{\exp\left(\mathrm{logn}\right)}\,x}{\exp\left(\mathrm{logsigma}\right)} - \mathrm{zcrit}}{\sqrt{2}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Normal Location-Test Power Approximation` |
| Parameters shown in results | `rawalpha`, `logn`, `logsigma`, `zcrit` |
| Parameter count | 4 |
| Valid input domain | effect size x |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_normal_location_test_power.py` |

#### 0886. Two-Sided Normal Power Proxy

$\begin{aligned} y ={}& \frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}\right)\,0.5\,\left(1 + \mathrm{erf}\left(\frac{\frac{\sqrt{\exp\left(\mathrm{logn}\right)}\,\left\lvert x \right\rvert}{\exp\left(\mathrm{logsigma}\right)} - \mathrm{zcrit}}{\sqrt{2}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Two-Sided Normal Power Proxy` |
| Parameters shown in results | `rawalpha`, `logn`, `logsigma`, `zcrit` |
| Parameter count | 4 |
| Valid input domain | effect size x |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_two_sided_normal_power_proxy.py` |

#### 0887. Square-Root Sample-Size Power

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,0.5\,\left(1 + \mathrm{erf}\left(\frac{\mathrm{effect}\,\sqrt{x} - \mathrm{zcrit}}{\sqrt{2}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Square-Root Sample-Size Power` |
| Parameters shown in results | `lower`, `upper`, `effect`, `zcrit` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_sample_size_sqrt_power.py` |

#### 0888. Logistic Sample-Size Power

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(\frac{-\left(\sqrt{\max\left(x, 0\right)} - \mathrm{center}\right)}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Logistic Sample-Size Power` |
| Parameters shown in results | `lower`, `upper`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_sample_size_logistic_power.py` |

#### 0889. Effect-Size Saturation Power

$\begin{aligned} y ={}& \frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawalpha}\right)}\right)\,\left(1 - \exp\left(-\left({\left(\frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Effect-Size Saturation Power` |
| Parameters shown in results | `rawalpha`, `logscale`, `logshape` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_effect_size_power_saturation.py` |

#### 0890. Binormal ROC Curve Approximation

$y=0.5\,\left(1 + \mathrm{erf}\left(\frac{a + \exp\left(\mathrm{logb}\right)\,\sqrt{2}\,\tanh\left(\frac{2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1}{1e-08}\right)\,\sqrt{\max\left(\sqrt{\max\left({\left(\frac{2}{\pi\,0.147} + 0.5\,\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)\right)}^{2} - \frac{\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)}{0.147}, 0\right)} - \left(\frac{2}{\pi\,0.147} + 0.5\,\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)\right), 0\right)}}{\sqrt{2}}\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Binormal ROC Curve Approximation` |
| Parameters shown in results | `a`, `logb` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_binormal_roc_curve.py` |

#### 0891. Power ROC Curve

$y={x}^{\frac{1}{1 + \exp\left(-\mathrm{rawgamma}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Power ROC Curve` |
| Parameters shown in results | `rawgamma` |
| Parameter count | 1 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_power_roc_curve.py` |

#### 0892. Concave ROC Curve

$y=1 - {\left(1 - x\right)}^{\exp\left(\mathrm{loggamma}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Concave ROC Curve` |
| Parameters shown in results | `loggamma` |
| Parameter count | 1 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_concave_roc_curve.py` |

#### 0893. Proper Binormal ROC Proxy

$y=\frac{1}{1 + \exp\left(-\left(a + \exp\left(\mathrm{logb}\right)\,\ln\left(\frac{x}{1 - x}\right)\right)\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Proper Binormal ROC Proxy` |
| Parameters shown in results | `a`, `logb` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_proper_binormal_roc_proxy.py` |

#### 0894. Precision-Recall Hyperbola

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{1}{1 + \exp\left(-\mathrm{rawprevalence}\right)}\,x}{\frac{1}{1 + \exp\left(-\mathrm{rawprevalence}\right)}\,x + \frac{\left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawprevalence}\right)}\right)\,\left(1 - x\right)}{\exp\left(\mathrm{loglr}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Precision-Recall Hyperbola` |
| Parameters shown in results | `base`, `amp`, `rawprevalence`, `loglr` |
| Parameter count | 4 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_precision_recall_hyperbola.py` |

#### 0895. Sensitivity vs Threshold

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(\frac{x - \mathrm{mu}}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Sensitivity vs Threshold` |
| Parameters shown in results | `lower`, `upper`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_sensitivity_threshold.py` |

#### 0896. Specificity vs Threshold

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(\frac{-\left(x - \mathrm{mu}\right)}{\exp\left(\mathrm{logscale}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Specificity vs Threshold` |
| Parameters shown in results | `lower`, `upper`, `mu`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_specificity_threshold.py` |

#### 0897. Youden Index vs Threshold

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{1}{1 + \exp\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)} + \frac{1}{1 + \exp\left(\frac{-\left(x - \mathrm{mu2}\right)}{\exp\left(\mathrm{logs1}\right)}\right)} - 1\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Youden Index vs Threshold` |
| Parameters shown in results | `base`, `amp`, `mu1`, `logs1`, `mu2` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_power_operating_characteristic_youden_threshold.py` |

#### 0898. Positive Likelihood Ratio Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\frac{1}{1 + \exp\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)}}{\max\left(1 - \frac{1}{1 + \exp\left(\frac{-\left(x - \mathrm{mu2}\right)}{\exp\left(\mathrm{logs1}\right)}\right)}, 1e-12\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Positive Likelihood Ratio Curve` |
| Parameters shown in results | `base`, `amp`, `mu1`, `logs1`, `mu2` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_power_operating_characteristic_likelihood_ratio_positive.py` |

#### 0899. False Discovery Rate Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawprevalence}\right)}\right)\,\left(1 - \frac{1}{1 + \exp\left(\frac{-\left(x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)}\right)}{\max\left(\frac{1}{1 + \exp\left(-\mathrm{rawprevalence}\right)}\,\frac{1}{1 + \exp\left(\frac{x - \mathrm{mu1}}{\exp\left(\mathrm{logs1}\right)}\right)} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawprevalence}\right)}\right)\,\left(1 - \frac{1}{1 + \exp\left(\frac{-\left(x - \left(\mathrm{mu1} + 2\,\exp\left(\mathrm{logs1}\right)\right)\right)}{\exp\left(\mathrm{logs1}\right)}\right)}\right), 1e-12\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; False Discovery Rate Curve` |
| Parameters shown in results | `base`, `amp`, `rawprevalence`, `mu1`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_power_operating_characteristic_false_discovery_rate_curve.py` |

#### 0900. Operating-Characteristic Rejection Curve

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\left(1 - \exp\left(-\left({\left(\frac{\max\left(x - \mathrm{x0}, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Power and Operating-Characteristic Curves; Operating-Characteristic Rejection Curve` |
| Parameters shown in results | `lower`, `upper`, `x0`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= x0 |
| Notes | — |
| Python file | `ext_statistical_power_operating_characteristic_operating_characteristic_rejection.py` |

## Family 67: Statistical Bounded-Response Models

**Identifier:** `statistical_bounded_response`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Beta-regression, fractional-response, and bounded nonlinear mean models.

#### 0901. Beta Regression Logit Mean

$y=\mathrm{lower} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(-\left(a + b\,x\right)\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Beta Regression Logit Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_beta_logit_mean.py` |

#### 0902. Beta Regression Probit Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,0.5\,\left(1 + \mathrm{erf}\left(\frac{a + b\,x}{\sqrt{2}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Beta Regression Probit Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_beta_probit_mean.py` |

#### 0903. Beta Regression Cloglog Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\left(1 - \exp\left(-\exp\left(a + b\,x\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Beta Regression Cloglog Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_beta_cloglog_mean.py` |

#### 0904. Beta Regression Loglog Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\exp\left(-\exp\left(-\left(a + b\,x\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Beta Regression Loglog Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_beta_loglog_mean.py` |

#### 0905. Beta Regression Cauchit Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\left(0.5 + \frac{\arctan\left(a + b\,x\right)}{\pi}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Beta Regression Cauchit Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_beta_cauchit_mean.py` |

#### 0906. Beta Regression Scobit Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{{\left(1 + \exp\left(-\left(a + b\,x\right)\right)\right)}^{\exp\left(\mathrm{logp}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Beta Regression Scobit Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `logp` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_beta_scobit_mean.py` |

#### 0907. Beta Regression Aranda-Ordaz Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\left(1 - {\left(1 + \exp\left(\mathrm{logalpha}\right)\,\exp\left(a + b\,x\right)\right)}^{\frac{-1}{\exp\left(\mathrm{logalpha}\right)}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Beta Regression Aranda-Ordaz Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `logalpha` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_beta_aranda_ordaz_mean.py` |

#### 0908. Bounded Richards Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{{\left(1 + \exp\left(\mathrm{lognu}\right)\,\exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)\right)}^{\frac{1}{\exp\left(\mathrm{lognu}\right)}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Bounded Richards Mean` |
| Parameters shown in results | `lower`, `upper`, `x0`, `logk`, `lognu` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_bounded_richards_mean.py` |

#### 0909. Bounded Gompertz Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\exp\left(-\exp\left(-\exp\left(\mathrm{logk}\right)\,\left(x - \mathrm{x0}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Bounded Gompertz Mean` |
| Parameters shown in results | `lower`, `upper`, `x0`, `logk` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_bounded_gompertz_mean.py` |

#### 0910. Bounded Kumaraswamy Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\left(1 - {\left(1 - {\left(\frac{1}{1 + \exp\left(-\left(\mathrm{b0}\,x\right)\right)}\right)}^{\exp\left(\mathrm{logalpha}\right)}\right)}^{\exp\left(\mathrm{logbeta}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Bounded Kumaraswamy Mean` |
| Parameters shown in results | `lower`, `upper`, `b0`, `logalpha`, `logbeta` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_bounded_response_bounded_kumaraswamy_mean.py` |

#### 0911. Fractional-Polynomial Logit Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(-\left(a + b\,{\left\lvert x \right\rvert}^{\exp\left(\mathrm{logpower}\right)}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Fractional-Polynomial Logit Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `logpower` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_fractional_polynomial_logit.py` |

#### 0912. Quadratic Logit Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(-\left(a + b\,x + c\,{x}^{2}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Quadratic Logit Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `c` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_quadratic_logit_mean.py` |

#### 0913. Cubic Logit Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(-\left(a + b\,x + d\,{x}^{3}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Cubic Logit Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `d` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_bounded_response_cubic_logit_mean.py` |

#### 0914. Sinusoidal Logit Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\mathrm{upper} - \mathrm{lower}}{1 + \exp\left(-\left(a + b\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x\right)\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Sinusoidal Logit Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `logomega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_bounded_response_sinusoidal_logit_mean.py` |

#### 0915. Double-Logit Bounded Window

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\frac{1}{1 + \exp\left(\frac{-\left(x - \mathrm{x1}\right)}{\exp\left(\mathrm{logs1}\right)}\right)}\,\frac{1}{1 + \exp\left(\frac{x - \mathrm{x2}}{\exp\left(\mathrm{logs1}\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Double-Logit Bounded Window` |
| Parameters shown in results | `lower`, `upper`, `x1`, `x2`, `logs1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_bounded_response_double_logit_window.py` |

#### 0916. Asymmetric Logistic Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,{\left(\frac{1}{1 + \exp\left(\frac{-\left(x - \mathrm{x0}\right)}{\exp\left(\mathrm{logscale}\right)}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Asymmetric Logistic Mean` |
| Parameters shown in results | `lower`, `upper`, `x0`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_asymmetric_logit_mean.py` |

#### 0917. Bounded Softsign Mean

$y=\mathrm{mid} + \frac{\mathrm{amp}\,\left(a + b\,x\right)}{1 + \left\lvert a + b\,x \right\rvert}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Bounded Softsign Mean` |
| Parameters shown in results | `mid`, `amp`, `a`, `b` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_bounded_softsign_mean.py` |

#### 0918. Bounded Arctangent Mean

$\begin{aligned} y ={}& \mathrm{mid} \\ &{} + \mathrm{amp}\,\frac{2}{\pi}\,\arctan\left(\frac{x - \mathrm{x0}}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Bounded Arctangent Mean` |
| Parameters shown in results | `mid`, `amp`, `x0`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_bounded_arctangent_mean.py` |

#### 0919. Bounded Power-Odds Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \frac{\left(\mathrm{upper} - \mathrm{lower}\right)\,\exp\left(\exp\left(\mathrm{logpower}\right)\,\left(a + b\,x\right)\right)}{1 + \exp\left(\exp\left(\mathrm{logpower}\right)\,\left(a + b\,x\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Bounded Power-Odds Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `logpower` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_bounded_power_odds_mean.py` |

#### 0920. Bounded GEV-Link Mean

$\begin{aligned} y ={}& \mathrm{lower} \\ &{} + \left(\mathrm{upper} - \mathrm{lower}\right)\,\exp\left(-\left({\max\left(1 + \exp\left(\mathrm{logxi}\right)\,\left(a + b\,x\right), 1e-12\right)}^{\frac{-1}{\exp\left(\mathrm{logxi}\right)}}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Bounded-Response Models; Bounded GEV-Link Mean` |
| Parameters shown in results | `lower`, `upper`, `a`, `b`, `logxi` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_bounded_response_bounded_gev_link_mean.py` |

## Family 68: Statistical Zero-Inflated and Hurdle Models

**Identifier:** `statistical_zero_inflated_hurdle`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Two-part, zero-inflated, hurdle, occupancy, and dropout-adjusted mean curves.

#### 0921. Zero-Inflated Poisson Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\left(\mathrm{a0} + \mathrm{b0}\,x\right)\right)}\right)\,\exp\left(\mathrm{a1} + \mathrm{b1}\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Zero-Inflated Poisson Mean` |
| Parameters shown in results | `base`, `a0`, `b0`, `a1`, `b1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_zip_logit_zero_log_mean.py` |

#### 0922. Zero-Inflated Negative-Binomial Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\left(\mathrm{a0} + \mathrm{b0}\,x\right)\right)}\right)\,\exp\left(\mathrm{a1} + \mathrm{b1}\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Zero-Inflated Negative-Binomial Mean` |
| Parameters shown in results | `base`, `a0`, `b0`, `a1`, `b1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Expected-value curve; negative-binomial dispersion does not enter the mean and is not fitted. |
| Python file | `ext_statistical_zero_inflated_hurdle_zinb_logit_zero_log_mean.py` |

#### 0923. Poisson Hurdle Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\frac{1}{1 + \exp\left(-\left(\mathrm{a0} + \mathrm{b0}\,x\right)\right)}\,\exp\left(\mathrm{a1} + \mathrm{b1}\,x\right)}{\max\left(1 - \exp\left(-\exp\left(\mathrm{a1} + \mathrm{b1}\,x\right)\right), 1e-12\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Poisson Hurdle Mean` |
| Parameters shown in results | `base`, `a0`, `b0`, `a1`, `b1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_hurdle_poisson_mean.py` |

#### 0924. Geometric Hurdle Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{1}{1 + \exp\left(-\left(\mathrm{a0} + \mathrm{b0}\,x\right)\right)}\,\left(1 + \exp\left(\mathrm{a1} + \mathrm{b1}\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Geometric Hurdle Mean` |
| Parameters shown in results | `base`, `a0`, `b0`, `a1`, `b1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_hurdle_geometric_mean.py` |

#### 0925. Zero-Inflated Saturation Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\left(1 - \frac{1}{1 + \exp\left(-\left(\mathrm{a0} + \mathrm{b0}\,x\right)\right)}\right)\,\exp\left(\mathrm{logvmax}\right)\,x}{\exp\left(\mathrm{logkm}\right) + x} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Zero-Inflated Saturation Mean` |
| Parameters shown in results | `base`, `a0`, `b0`, `logvmax`, `logkm` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_zero_inflated_saturation.py` |

#### 0926. Zero-Inflated Hill Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\left(1 - \frac{1}{1 + \exp\left(-\left(\mathrm{b0}\,x\right)\right)}\right)\,\exp\left(\mathrm{logvmax}\right)\,{x}^{\exp\left(\mathrm{logh}\right)}}{{\exp\left(\mathrm{logk}\right)}^{\exp\left(\mathrm{logh}\right)} + {x}^{\exp\left(\mathrm{logh}\right)}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Zero-Inflated Hill Mean` |
| Parameters shown in results | `base`, `b0`, `logvmax`, `logk`, `logh` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_zero_inflated_hurdle_zero_inflated_hill.py` |

#### 0927. Zero-Inflated Power Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\left(\mathrm{b0}\,x\right)\right)}\right)\,\mathrm{amp}\,{\left(x + \exp\left(\mathrm{logshift}\right)\right)}^{\exp\left(\mathrm{logpower}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Zero-Inflated Power Mean` |
| Parameters shown in results | `base`, `b0`, `amp`, `logshift`, `logpower` |
| Parameter count | 5 |
| Valid input domain | x + shift > 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_zero_inflated_hurdle_zero_inflated_power.py` |

#### 0928. Zero-Inflated Logistic Growth

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\left(1 - \frac{1}{1 + \exp\left(-\left(\mathrm{b0}\,x\right)\right)}\right)\,\exp\left(\mathrm{logcap}\right)}{1 + \exp\left(-\exp\left(\mathrm{lograte}\right)\,\left(x - \mathrm{x0}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Zero-Inflated Logistic Growth` |
| Parameters shown in results | `base`, `b0`, `logcap`, `lograte`, `x0` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_zero_inflated_hurdle_zero_inflated_logistic_growth.py` |

#### 0929. Zero-Inflated Gompertz Growth

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\left(\mathrm{b0}\,x\right)\right)}\right)\,\exp\left(\mathrm{logcap}\right)\,\exp\left(-\exp\left(-\exp\left(\mathrm{lograte}\right)\,\left(x - \mathrm{x0}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Zero-Inflated Gompertz Growth` |
| Parameters shown in results | `base`, `b0`, `logcap`, `lograte`, `x0` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_zero_inflated_hurdle_zero_inflated_gompertz_growth.py` |

#### 0930. Dropout-Adjusted Exponential Mean

$y=\mathrm{base} + \frac{\exp\left(a + b\,x\right)}{1 + \exp\left(c + d\,x\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Dropout-Adjusted Exponential Mean` |
| Parameters shown in results | `base`, `a`, `b`, `c`, `d` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_dropout_exponential_mean.py` |

#### 0931. Occupancy-Abundance Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{1}{1 + \exp\left(-\left(\mathrm{a0} + \mathrm{b0}\,x\right)\right)}\,\exp\left(\mathrm{a1} + \mathrm{b1}\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Occupancy-Abundance Mean` |
| Parameters shown in results | `base`, `a0`, `b0`, `a1`, `b1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_occupancy_abundance_mean.py` |

#### 0932. Weibull-Hurdle Positive Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{1}{1 + \exp\left(-\left(\mathrm{a0} + \mathrm{b0}\,x\right)\right)}\,\exp\left(\mathrm{logscale}\right)\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Weibull-Hurdle Positive Mean` |
| Parameters shown in results | `base`, `a0`, `b0`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_hurdle_weibull_positive_mean.py` |

#### 0933. Zero-Modified Exponential Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawp0}\right)}\right)\,\mathrm{amp}\,\left(1 - \exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Zero-Modified Exponential Mean` |
| Parameters shown in results | `base`, `rawp0`, `amp`, `logscale` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_zero_modified_exponential.py` |

#### 0934. Zero-Modified Weibull Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawp0}\right)}\right)\,\mathrm{amp}\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Zero-Modified Weibull Mean` |
| Parameters shown in results | `base`, `rawp0`, `amp`, `logscale`, `logshape` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_zero_modified_weibull.py` |

#### 0935. Zero-Inflated Periodic Count Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawp0}\right)}\right)\,\exp\left(a + b\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Zero-Inflated Periodic Count Mean` |
| Parameters shown in results | `base`, `rawp0`, `a`, `b`, `logomega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_zero_inflated_hurdle_zero_inflated_periodic_count.py` |

#### 0936. Covariate Zero-Inflated Periodic Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\left(\mathrm{b0}\,x\right)\right)}\right)\,\exp\left(\mathrm{a1} + \mathrm{b1}\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Covariate Zero-Inflated Periodic Mean` |
| Parameters shown in results | `base`, `b0`, `a1`, `b1`, `logomega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_zero_inflated_hurdle_covariate_zero_inflated_periodic.py` |

#### 0937. Lognormal Hurdle Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{1}{1 + \exp\left(-\left(\mathrm{a0} + \mathrm{b0}\,x\right)\right)}\,\exp\left(\mathrm{mu} + 0.5\,{\exp\left(\mathrm{logsigma}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Lognormal Hurdle Mean` |
| Parameters shown in results | `base`, `a0`, `b0`, `mu`, `logsigma` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_hurdle_lognormal_mean.py` |

#### 0938. Gamma Hurdle Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{1}{1 + \exp\left(-\left(\mathrm{a0} + \mathrm{b0}\,x\right)\right)}\,\exp\left(\mathrm{logshape}\right)\,\exp\left(\mathrm{logscale}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Gamma Hurdle Mean` |
| Parameters shown in results | `base`, `a0`, `b0`, `logshape`, `logscale` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_hurdle_gamma_mean.py` |

#### 0939. Zero-Inflated Quadratic Log Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \left(1 - \frac{1}{1 + \exp\left(-\mathrm{rawp0}\right)}\right)\,\exp\left(a + b\,x + c\,{x}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Zero-Inflated Quadratic Log Mean` |
| Parameters shown in results | `base`, `rawp0`, `a`, `b`, `c` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_zero_inflated_hurdle_zero_inflated_quadratic_logmean.py` |

#### 0940. Two-Part Continuous Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{1}{1 + \exp\left(-\left(\mathrm{b0}\,x\right)\right)}\,\exp\left(\mathrm{a1} + \mathrm{b1}\,x + \mathrm{c1}\,{x}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Zero-Inflated and Hurdle Models; Two-Part Continuous Mean` |
| Parameters shown in results | `base`, `b0`, `a1`, `b1`, `c1` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_zero_inflated_hurdle_two_part_continuous_mean.py` |

## Family 69: Statistical Smoothing and Basis Curves

**Identifier:** `statistical_smoothing_basis`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Spline, radial-basis, local-polynomial, and penalised-smoother regression curves.

#### 0941. Gaussian Radial Basis

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Gaussian Radial Basis` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_gaussian_rbf.py` |

#### 0942. Multiquadric Radial Basis

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\sqrt{1 + {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Multiquadric Radial Basis` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_multiquadric_rbf.py` |

#### 0943. Inverse Multiquadric Radial Basis

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}}{\sqrt{1 + {\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Inverse Multiquadric Radial Basis` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_inverse_multiquadric_rbf.py` |

#### 0944. Thin-Plate Spline Basis

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\left(\frac{\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logscale}\right)} + 1e-09\right)}^{2}\,\ln\left(\frac{\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logscale}\right)} + 1e-09 + 1e-12\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Thin-Plate Spline Basis` |
| Parameters shown in results | `base`, `amp`, `center`, `logscale` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_thin_plate_spline_basis.py` |

#### 0945. Cubic Truncated-Power Basis

$y=\mathrm{base} + a\,x + b\,{x}^{2} + d\,{\max\left(x - \mathrm{knot}, 0\right)}^{3}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Cubic Truncated-Power Basis` |
| Parameters shown in results | `base`, `a`, `b`, `d`, `knot` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_smoothing_basis_cubic_truncated_power.py` |

#### 0946. Quadratic Truncated-Power Basis

$y=\mathrm{base} + a\,x + b\,{x}^{2} + c\,{\max\left(x - \mathrm{knot}, 0\right)}^{2}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Quadratic Truncated-Power Basis` |
| Parameters shown in results | `base`, `a`, `b`, `c`, `knot` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_quadratic_truncated_power.py` |

#### 0947. Linear Hinge Spline

$y=\mathrm{base} + a\,x + b\,\max\left(x - \mathrm{knot}, 0\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Linear Hinge Spline` |
| Parameters shown in results | `base`, `a`, `b`, `knot` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_linear_hinge_spline.py` |

#### 0948. Smooth Hinge Spline

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + a\,x \\ &{} + b\,\exp\left(\mathrm{logwidth}\right)\,\ln\left(1 + \exp\left(\frac{x - \mathrm{knot}}{\exp\left(\mathrm{logwidth}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Smooth Hinge Spline` |
| Parameters shown in results | `base`, `a`, `b`, `knot`, `logwidth` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_smooth_hinge_spline.py` |

#### 0949. Compact Cubic Basis

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\max\left(1 - \frac{\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logwidth}\right)}, 0\right)}^{3}\,\left(1 + 3\,\frac{\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logwidth}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Compact Cubic Basis` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_compact_cubic_basis.py` |

#### 0950. Wendland C4 Basis

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,{\max\left(1 - \frac{\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logwidth}\right)}, 0\right)}^{6}\,\left(1 + 6\,\frac{\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logwidth}\right)} + \frac{35\,{\left(\frac{\left\lvert x - \mathrm{center} \right\rvert}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}}{3}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Wendland C4 Basis` |
| Parameters shown in results | `base`, `amp`, `center`, `logwidth` |
| Parameter count | 4 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_wendland_c4_basis.py` |

#### 0951. Two Gaussian RBFs

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{a1}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{c1}}{\max\left(\frac{\left\lvert \mathrm{c2} - \mathrm{c1} \right\rvert}{2.354820045}, 1e-12\right)}\right)}^{2}\right) \\ &{} + \mathrm{a2}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{c2}}{\max\left(\frac{\left\lvert \mathrm{c2} - \mathrm{c1} \right\rvert}{2.354820045}, 1e-12\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Two Gaussian RBFs` |
| Parameters shown in results | `base`, `a1`, `c1`, `a2`, `c2` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_smoothing_basis_two_gaussian_rbf.py` |

#### 0952. Three Gaussian RBFs

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{a1}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{c1}}{\max\left(\frac{\left\lvert \mathrm{c2} - \mathrm{c1} \right\rvert}{2.354820045}, 1e-12\right)}\right)}^{2}\right) \\ &{} + \mathrm{a2}\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{c2}}{\max\left(\frac{\left\lvert \mathrm{c2} - \mathrm{c1} \right\rvert}{2.354820045}, 1e-12\right)}\right)}^{2}\right) \\ &{} + 0.5\,\left(\mathrm{a1} + \mathrm{a2}\right)\,\exp\left(-0.5\,{\left(\frac{x - \left(2\,\mathrm{c2} - \mathrm{c1}\right)}{\max\left(\frac{\left\lvert \mathrm{c2} - \mathrm{c1} \right\rvert}{2.354820045}, 1e-12\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Three Gaussian RBFs` |
| Parameters shown in results | `base`, `a1`, `c1`, `a2`, `c2` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_smoothing_basis_three_gaussian_rbf.py` |

#### 0953. Gaussian-Weighted Local Linear Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \left(a + b\,\left(x - \mathrm{center}\right)\right)\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Gaussian-Weighted Local Linear Curve` |
| Parameters shown in results | `base`, `a`, `b`, `center`, `logwidth` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_local_linear_gaussian.py` |

#### 0954. Gaussian-Weighted Local Quadratic Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \left(a + c\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right)\,\exp\left(-0.5\,{\left(\frac{x - \mathrm{center}}{\exp\left(\mathrm{logwidth}\right)}\right)}^{2}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Gaussian-Weighted Local Quadratic Curve` |
| Parameters shown in results | `base`, `a`, `c`, `center`, `logwidth` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_smoothing_basis_local_quadratic_gaussian.py` |

#### 0955. Penalized Spline Proxy

$y=\mathrm{base} + a\,x + b\,{x}^{2} + \frac{c\,{x}^{3}}{1 + \exp\left(\mathrm{loglambda}\right)\,{x}^{2}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Penalized Spline Proxy` |
| Parameters shown in results | `base`, `a`, `b`, `c`, `loglambda` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_penalized_spline_proxy.py` |

#### 0956. Smoothing-Spline Transition

$y=\mathrm{base} + a\,x + b\,\tanh\left(\frac{x - \mathrm{knot}}{\exp\left(\mathrm{logwidth}\right)}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Smoothing-Spline Transition` |
| Parameters shown in results | `base`, `a`, `b`, `knot`, `logwidth` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_smoothing_spline_transition.py` |

#### 0957. Logistic Basis Pair

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{a}{1 + \exp\left(\frac{-\left(x - \mathrm{c1}\right)}{\max\left(\frac{\left\lvert \mathrm{c2} - \mathrm{c1} \right\rvert}{4}, 1e-12\right)}\right)} \\ &{} + \frac{b}{1 + \exp\left(\frac{-\left(x - \mathrm{c2}\right)}{\max\left(\frac{\left\lvert \mathrm{c2} - \mathrm{c1} \right\rvert}{4}, 1e-12\right)}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Logistic Basis Pair` |
| Parameters shown in results | `base`, `a`, `c1`, `b`, `c2` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_smoothing_basis_logistic_basis_pair.py` |

#### 0958. Cosine Basis Pair

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + a\,\cos\left(\exp\left(\mathrm{logomega}\right)\,x\right) \\ &{} + b\,\sin\left(\exp\left(\mathrm{logomega}\right)\,x\right) \\ &{} + d\,\sin\left(2\,\exp\left(\mathrm{logomega}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Cosine Basis Pair` |
| Parameters shown in results | `base`, `a`, `b`, `d`, `logomega` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_smoothing_basis_cosine_basis_pair.py` |

#### 0959. Exponential Basis Pair

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + a\,\exp\left(\frac{-x}{\exp\left(\mathrm{logt1}\right)}\right) \\ &{} + b\,\exp\left(\frac{-x}{\exp\left(\mathrm{logt2}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Exponential Basis Pair` |
| Parameters shown in results | `base`, `a`, `logt1`, `b`, `logt2` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_smoothing_basis_exponential_basis_pair.py` |

#### 0960. Adaptive Rational Smoother

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{a + b\,x + c\,{x}^{2}}{1 + \exp\left(\mathrm{logd}\right)\,\left\lvert x \right\rvert + \exp\left(2\,\mathrm{logd}\right)\,{x}^{2}} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Smoothing and Basis Curves; Adaptive Rational Smoother` |
| Parameters shown in results | `base`, `a`, `b`, `c`, `logd` |
| Parameter count | 5 |
| Valid input domain | any real x |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_smoothing_basis_adaptive_rational_smoother.py` |

## Family 70: Statistical Distribution Transformations

**Identifier:** `statistical_distribution_transformations`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Variance-stabilising, link, power, and normalising transformations.

#### 0961. Box-Cox Transformation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left({\left(x + \exp\left(\mathrm{logshift}\right)\right)}^{\exp\left(\mathrm{loglambda}\right)} - 1\right)}{\exp\left(\mathrm{loglambda}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Box-Cox Transformation` |
| Parameters shown in results | `base`, `amp`, `logshift`, `loglambda` |
| Parameter count | 4 |
| Valid input domain | x + shift > 0 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_box_cox_transform.py` |

#### 0962. Box-Cox Near-Log Transformation

$y=\mathrm{base} + \mathrm{amp}\,\ln\left(x + \exp\left(\mathrm{logshift}\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Box-Cox Near-Log Transformation` |
| Parameters shown in results | `base`, `amp`, `logshift` |
| Parameter count | 3 |
| Valid input domain | x + shift > 0 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_box_cox_near_log.py` |

#### 0963. Smooth Yeo-Johnson Transformation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\left(\frac{0.5\,\left(1 + \tanh\left(\frac{x}{1e-06}\right)\right)\,\left({\left(x + 1\right)}^{0.1 + \frac{1.8}{1 + \exp\left(-\mathrm{rawlambda}\right)}} - 1\right)}{0.1 + \frac{1.8}{1 + \exp\left(-\mathrm{rawlambda}\right)}} - \frac{\left(1 - 0.5\,\left(1 + \tanh\left(\frac{x}{1e-06}\right)\right)\right)\,\left({\left(1 - x\right)}^{2 - \left(0.1 + \frac{1.8}{1 + \exp\left(-\mathrm{rawlambda}\right)}\right)} - 1\right)}{2 - \left(0.1 + \frac{1.8}{1 + \exp\left(-\mathrm{rawlambda}\right)}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Smooth Yeo-Johnson Transformation` |
| Parameters shown in results | `base`, `amp`, `rawlambda` |
| Parameter count | 3 |
| Valid input domain | all x; smooth positive/negative blending |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_yeo_johnson_smooth.py` |

#### 0964. Logit Transformation

$y=\mathrm{base} + \mathrm{amp}\,\ln\left(\frac{x}{1 - x}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Logit Transformation` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_logit_transform.py` |

#### 0965. Probit Transformation Approximation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\sqrt{2}\,\tanh\left(\frac{2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1}{1e-08}\right)\,\sqrt{\max\left(\sqrt{\max\left({\left(\frac{2}{\pi\,0.147} + 0.5\,\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)\right)}^{2} - \frac{\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)}{0.147}, 0\right)} - \left(\frac{2}{\pi\,0.147} + 0.5\,\ln\left(1 - {\left(2\,\min\left(\max\left(x, 1e-09\right), 1 - 1e-09\right) - 1\right)}^{2}\right)\right), 0\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Probit Transformation Approximation` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_probit_transform_approx.py` |

#### 0966. Complementary Log-Log Transformation

$y=\mathrm{base} + \mathrm{amp}\,\ln\left(-\ln\left(1 - x\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Complementary Log-Log Transformation` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_cloglog_transform.py` |

#### 0967. Log-Log Transformation

$y=\mathrm{base} - \mathrm{amp}\,\ln\left(-\ln\left(x\right)\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Log-Log Transformation` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_loglog_transform.py` |

#### 0968. Arcsine Square-Root Transformation

$y=\mathrm{base} + \mathrm{amp}\,\arcsin\left(\sqrt{x}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Arcsine Square-Root Transformation` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | 0 < x < 1 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_arcsine_sqrt_transform.py` |

#### 0969. Freeman-Tukey Poisson Transformation

$y=\mathrm{base} + \mathrm{amp}\,\left(\sqrt{x} + \sqrt{x + 1}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Freeman-Tukey Poisson Transformation` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_freeman_tukey_poisson.py` |

#### 0970. Anscombe Poisson Transformation

$y=\mathrm{base} + \mathrm{amp}\,2\,\sqrt{x + \frac{3}{8}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Anscombe Poisson Transformation` |
| Parameters shown in results | `base`, `amp` |
| Parameter count | 2 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_anscombe_poisson.py` |

#### 0971. Binomial Anscombe Transformation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\arcsin\left(\sqrt{\frac{x + \exp\left(\mathrm{logc}\right)}{\exp\left(\mathrm{logn}\right) + 2\,\exp\left(\mathrm{logc}\right)}}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Binomial Anscombe Transformation` |
| Parameters shown in results | `base`, `amp`, `logn`, `logc` |
| Parameter count | 4 |
| Valid input domain | 0 <= x <= n |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_binomial_anscombe.py` |

#### 0972. Negative-Binomial Variance-Stabilising Transform

$y=\mathrm{base} + \mathrm{amp}\,\mathrm{asinh}\left(\sqrt{\exp\left(\mathrm{logalpha}\right)\,x}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Negative-Binomial Variance-Stabilising Transform` |
| Parameters shown in results | `base`, `amp`, `logalpha` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_negative_binomial_vst.py` |

#### 0973. Log-One-Plus Transformation

$y=\mathrm{base} + \mathrm{amp}\,\ln\left(1 + \frac{x}{\exp\left(\mathrm{logscale}\right)}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Log-One-Plus Transformation` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_log1p_transform.py` |

#### 0974. Inverse-Hyperbolic-Sine Transformation

$y=\mathrm{base} + \mathrm{amp}\,\mathrm{asinh}\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Inverse-Hyperbolic-Sine Transformation` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_asinh_transform.py` |

#### 0975. Signed Log Transformation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\tanh\left(\frac{x}{1e-07}\right)\,\ln\left(1 + \frac{\left\lvert x \right\rvert}{\exp\left(\mathrm{logscale}\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Signed Log Transformation` |
| Parameters shown in results | `base`, `amp`, `logscale` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_signed_log_transform.py` |

#### 0976. Modulus Power Transformation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\tanh\left(\frac{x}{1e-07}\right)\,\left({\left(\left\lvert x \right\rvert + 1\right)}^{\exp\left(\mathrm{loglambda}\right)} - 1\right)}{\exp\left(\mathrm{loglambda}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Modulus Power Transformation` |
| Parameters shown in results | `base`, `amp`, `loglambda` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_modulus_transform.py` |

#### 0977. Manly Exponential Transformation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left(\exp\left(\left(\mathrm{lambda\_} + 1e-08\right)\,x\right) - 1\right)}{\mathrm{lambda\_} + 1e-08} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Manly Exponential Transformation` |
| Parameters shown in results | `base`, `amp`, `lambda_` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_manly_exponential_transform.py` |

#### 0978. John-Draper Transformation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\tanh\left(\frac{x}{1e-07}\right)\,{\left\lvert x \right\rvert}^{\exp\left(\mathrm{loglambda}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; John-Draper Transformation` |
| Parameters shown in results | `base`, `amp`, `loglambda` |
| Parameter count | 3 |
| Valid input domain | any real x |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_john_draper_transform.py` |

#### 0979. Dual-Power Transformation

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\mathrm{amp}\,\left({\left(x + \exp\left(\mathrm{logshift}\right)\right)}^{\exp\left(\mathrm{loglambda}\right)} - {\left(x + \exp\left(\mathrm{logshift}\right)\right)}^{-\exp\left(\mathrm{loglambda}\right)}\right)}{2\,\exp\left(\mathrm{loglambda}\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Dual-Power Transformation` |
| Parameters shown in results | `base`, `amp`, `logshift`, `loglambda` |
| Parameter count | 4 |
| Valid input domain | x + shift > 0 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_dual_power_transform.py` |

#### 0980. Reciprocal Square-Root Transformation

$y=\mathrm{base} + \frac{\mathrm{amp}}{\sqrt{x + \exp\left(\mathrm{logshift}\right)}}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Distribution Transformations; Reciprocal Square-Root Transformation` |
| Parameters shown in results | `base`, `amp`, `logshift` |
| Parameter count | 3 |
| Valid input domain | x + shift > 0 |
| Notes | — |
| Python file | `ext_statistical_distribution_transformations_reciprocal_sqrt_transform.py` |

## Family 71: Statistical Reliability Growth and Renewal

**Identifier:** `statistical_reliability_growth_renewal`  
**Classification:** Dedicated statistical family  
**Models:** 20  
**Scope:** Repairable-system, software-reliability, NHPP, renewal, and failure-intensity curves.

#### 0981. Crow-AMSAA Mean Value

$y=\mathrm{base} + \exp\left(\mathrm{logscale}\right)\,{x}^{\exp\left(\mathrm{logbeta}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Crow-AMSAA Mean Value` |
| Parameters shown in results | `base`, `logscale`, `logbeta` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_crow_amsaa_mean_value.py` |

#### 0982. Crow-AMSAA Failure Intensity

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{logscale}\right)\,\exp\left(\mathrm{logbeta}\right)\,{\max\left(x, 1e-12\right)}^{\exp\left(\mathrm{logbeta}\right) - 1} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Crow-AMSAA Failure Intensity` |
| Parameters shown in results | `base`, `logscale`, `logbeta` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_crow_amsaa_intensity.py` |

#### 0983. Duane Reliability-Growth Curve

$y=\mathrm{base} + \mathrm{amp}\,{x}^{\exp\left(\mathrm{logbeta}\right)}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Duane Reliability-Growth Curve` |
| Parameters shown in results | `base`, `amp`, `logbeta` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_duane_reliability_growth.py` |

#### 0984. Goel-Okumoto Mean Value

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\left(1 - \exp\left(-\exp\left(\mathrm{logb}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Goel-Okumoto Mean Value` |
| Parameters shown in results | `base`, `loga`, `logb` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_goel_okumoto_mean_value.py` |

#### 0985. Musa-Okumoto Logarithmic Mean Value

$y=\mathrm{base} + \exp\left(\mathrm{loga}\right)\,\ln\left(1 + \exp\left(\mathrm{logb}\right)\,x\right)$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Musa-Okumoto Logarithmic Mean Value` |
| Parameters shown in results | `base`, `loga`, `logb` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_musa_okumoto_mean_value.py` |

#### 0986. Yamada Delayed S-Shaped Mean Value

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\left(1 - \left(1 + \exp\left(\mathrm{logb}\right)\,x\right)\,\exp\left(-\exp\left(\mathrm{logb}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Yamada Delayed S-Shaped Mean Value` |
| Parameters shown in results | `base`, `loga`, `logb` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_yamada_delayed_s_mean.py` |

#### 0987. Software-Reliability Gompertz Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\exp\left(-\exp\left(\mathrm{logb}\right)\,\exp\left(-\exp\left(\mathrm{logc}\right)\,x\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Software-Reliability Gompertz Mean` |
| Parameters shown in results | `base`, `loga`, `logb`, `logc` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_software_gompertz_mean.py` |

#### 0988. Software-Reliability Logistic Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\exp\left(\mathrm{loga}\right)}{1 + \exp\left(\mathrm{logb}\right)\,\exp\left(-\exp\left(\mathrm{logc}\right)\,x\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Software-Reliability Logistic Mean` |
| Parameters shown in results | `base`, `loga`, `logb`, `logc` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_software_logistic_mean.py` |

#### 0989. Weibull NHPP Mean Value

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Weibull NHPP Mean Value` |
| Parameters shown in results | `base`, `loga`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_weibull_nhpp_mean.py` |

#### 0990. Generalized Goel Mean Value

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\left(1 - \exp\left(-\exp\left(\mathrm{logb}\right)\,{x}^{\exp\left(\mathrm{logc}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Generalized Goel Mean Value` |
| Parameters shown in results | `base`, `loga`, `logb`, `logc` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_generalized_goel_mean.py` |

#### 0991. Imperfect-Debugging Mean Value

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\exp\left(\mathrm{loga}\right)\,\left(1 - \exp\left(-\exp\left(\mathrm{logb}\right)\,x\right)\right)}{1 + \exp\left(\mathrm{logd}\right)\,x} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Imperfect-Debugging Mean Value` |
| Parameters shown in results | `base`, `loga`, `logb`, `logd` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_imperfect_debugging_mean.py` |

#### 0992. Delayed Exponential Mean Value

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\frac{1}{1 + \exp\left(\frac{-\left(x - \mathrm{lag}\right)}{\exp\left(\mathrm{logwidth}\right)}\right)}\,\left(1 - \exp\left(\frac{-\max\left(x - \mathrm{lag}, 0\right)}{\exp\left(\mathrm{logscale}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Delayed Exponential Mean Value` |
| Parameters shown in results | `base`, `loga`, `lag`, `logscale`, `logwidth` |
| Parameter count | 5 |
| Valid input domain | x >= lag |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_delayed_exponential_mean.py` |

#### 0993. Two-Stage Erlang Renewal Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\left(1 - \left(1 + \frac{x}{\exp\left(\mathrm{logscale}\right)}\right)\,\exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Two-Stage Erlang Renewal Mean` |
| Parameters shown in results | `base`, `loga`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_erlang_two_stage_renewal.py` |

#### 0994. Three-Stage Erlang Renewal Mean

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\left(1 - \left(1 + \frac{x}{\exp\left(\mathrm{logscale}\right)} + 0.5\,{\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{2}\right)\,\exp\left(\frac{-x}{\exp\left(\mathrm{logscale}\right)}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Three-Stage Erlang Renewal Mean` |
| Parameters shown in results | `base`, `loga`, `logscale` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_erlang_three_stage_renewal.py` |

#### 0995. Renewal Logistic Curve

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \frac{\exp\left(\mathrm{loga}\right)}{1 + \exp\left(-\exp\left(\mathrm{logb}\right)\,\left(x - \mathrm{x0}\right)\right)} \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Renewal Logistic Curve` |
| Parameters shown in results | `base`, `loga`, `logb`, `x0` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_renewal_logistic_curve.py` |

#### 0996. Bathtub Failure Intensity

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\exp\left(\frac{-x}{\exp\left(\mathrm{logt1}\right)}\right) \\ &{} + \exp\left(\mathrm{logb}\right) \\ &{} + \exp\left(\mathrm{logc}\right)\,\exp\left(\frac{x}{\exp\left(\mathrm{logt1} + 1.38629436112\right)}\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Bathtub Failure Intensity` |
| Parameters shown in results | `base`, `loga`, `logb`, `logc`, `logt1` |
| Parameter count | 5 |
| Valid input domain | x >= 0 |
| Notes | Five-parameter production parameterisation. |
| Python file | `ext_statistical_reliability_growth_renewal_bathtub_failure_intensity.py` |

#### 0997. Schneidewind Mean Value

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,\left(1 - \exp\left(-\exp\left(\mathrm{logb}\right)\,x\right)\right)\,\exp\left(-\exp\left(\mathrm{logc}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Schneidewind Mean Value` |
| Parameters shown in results | `base`, `loga`, `logb`, `logc` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_schneidewind_mean_value.py` |

#### 0998. Jelinski-Moranda Reliability

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \mathrm{amp}\,\exp\left(-\exp\left(\mathrm{logphi}\right)\,\left(\exp\left(\mathrm{logn}\right) - x\right)\,\exp\left(\mathrm{logmission}\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Jelinski-Moranda Reliability` |
| Parameters shown in results | `base`, `amp`, `logphi`, `logn`, `logmission` |
| Parameter count | 5 |
| Valid input domain | 0 <= x < n |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_jelinski_moranda_reliability.py` |

#### 0999. Delayed S-Shaped Failure Intensity

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{loga}\right)\,{\exp\left(\mathrm{logb}\right)}^{2}\,x\,\exp\left(-\exp\left(\mathrm{logb}\right)\,x\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Delayed S-Shaped Failure Intensity` |
| Parameters shown in results | `base`, `loga`, `logb` |
| Parameter count | 3 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_delayed_s_intensity.py` |

#### 1000. Finite-Failure Mean Value

$\begin{aligned} y ={}& \mathrm{base} \\ &{} + \exp\left(\mathrm{logtotal}\right)\,\left(1 - \exp\left(-\left({\left(\frac{x}{\exp\left(\mathrm{logscale}\right)}\right)}^{\exp\left(\mathrm{logshape}\right)}\right)\right)\right) \end{aligned}$

| Field | Value |
|---|---|
| CurveExpert name | `EXT Statistical Reliability Growth and Renewal; Finite-Failure Mean Value` |
| Parameters shown in results | `base`, `logtotal`, `logscale`, `logshape` |
| Parameter count | 4 |
| Valid input domain | x >= 0 |
| Notes | — |
| Python file | `ext_statistical_reliability_growth_renewal_finite_failure_mean_value.py` |

## Catalogue verification

- Families documented: **71**
- Models documented: **1,000**
- General scientific and engineering models: **500**
- Dedicated statistical models: **500**
- Maximum fitted parameters per model: **5**
- Formula, signature, and result parameter names: **exactly matched**
- Repeated products: **rendered as mathematical powers**
