# Criticality, scaling, and power laws: When to talk about criticality, and when it is just a heavy tail

Read this when answering questions such as “is this distribution a power law”, “is the system at a critical point”, “can early warnings predict collapse”, “are urban / biological scaling laws reliable”,
and “why is human behavior bursty”. Read when the user has heavy-tailed data, time series, scaling relations, or a conjecture about a critical transition.
The various measures of complexity are in `complexity-measures.md`; critical points in specific domains such as climate are in `complexity-in-the-wild.md`.

## Core claims

1. **Systems near a critical point have a “no characteristic scale” appearance: distributions are power-law, fluctuations are large, correlations are long, and different systems may fall in the same universality class.**
   Goldenfeld & Kadanoff (1999) summarize the general lesson of complexity research: many seemingly different systems near critical points share scaling, power laws, and
   universality classes, and simple models can capture the core mechanism. Sornette (2000) systematically organizes the mathematical tools of power laws, scaling, and critical phenomena.
   Evidence strength: theoretical consensus in statistical physics; **whether a specific system is critical must be tested individually, and cannot be inferred from appearance.**

2. **A power law is not the same as a heavy tail, still less as complexity; heavy-tailed distributions are common, strict power laws are rare.** Clauset et al. (2009) point out that many
   claimed power laws do not survive rigorous testing: one must use maximum likelihood estimation, goodness of fit, and comparison with alternative distributions such as lognormal and exponential.
   Newman (2005) also summarizes common pitfalls and generating mechanisms when fitting power laws / Pareto / Zipf. **Declaring a power law on seeing a straight line on a log-log plot
   is one of the most common errors in this field.** Evidence strength: methodological consensus.

3. **Inferring mechanism back from a distribution does not work: the same power law can come from different mechanisms, and fitting cannot replace mechanistic evidence.** Barabási & Albert (1999)
   explain the power-law degree distribution of scale-free networks with preferential attachment; Newman (2005) also discusses generating mechanisms such as preferential attachment and the Yule process. But preferential attachment is only
   one possible mechanism, and the degree distributions of many real networks are not strictly power-law (Barabási & Albert, 1999). **Data consistent with a power law only means “cannot reject”,
   not that a mechanism has been proved.** Evidence strength: methodological consensus.

4. **Self-organized criticality (SOC) is an attractive mechanism, but “looks like a power law” does not prove the system is at SOC.** The sandpile model of Bak et al. (1987)
   spontaneously evolves to a critical state without external tuning, producing power-law distributed avalanches; but the sandpile power law is a model property and does not directly imply that a real system
   is at self-organized criticality. Bak (1996) lumps earthquakes, species extinctions, stock markets, and so on into SOC; this is popular-science exposition, and the argument lumping many phenomena together is weak.
   Evidence strength: the model itself is powerful; extrapolation to real systems is contested.

5. **Critical transitions are often preceded by monitorable early-warning signals: critical slowing down, rising variance and autocorrelation; but they are not sufficient conditions.** Scheffer et al.
   (2009) give the mechanism and time-series monitoring methods for slower recovery, rising variance, and rising autocorrelation, while warning that noise and seasonality produce false positives.
   Scheffer et al. (2012) further point out that different systems call for different indicators, and predicting “when” a threshold will be crossed is still limited by randomness and the observation scale.
   Evidence strength: mechanism clear, applications widespread; predictive power limited.

6. **Scaling laws have empirical support, but exponents and universality are contested: the qualitative direction can be cited, but do not use specific exponents for prediction.** Bettencourt et al.
   (2007) find that most urban indicators scale as a power law with population, and distinguish sublinear infrastructure from superlinear output and innovation; West et al. (1997)
   explain metabolic rate as the 3/4 power of body mass with a fractal transport network. **But Arcaute et al. (2015), testing with thousands of city-boundary delineations, find that
   most urban indicators scale approximately linearly with population and that exponents are highly sensitive to boundary definitions; universal scaling laws are not confirmed**; data fits for biological scaling are also
   contested (West et al., 1997). Evidence strength: the qualitative direction has empirical support; specific exponents are contested.

7. **Human activity is not a Poisson process: waiting times are heavy-tailed and activity is bursty.** Barabási (2005) uses a task-queueing model to generate heavy-tailed
   waiting-time distributions, explaining bursting and heavy tails in human behavior such as email; the conclusion is based on specific data, and its generality is contested.
   Evidence strength: preliminary / contested; do not generalize from one class of behavior to all human activity.

## How to use this when giving advice

**Testing a claimed power law**
- A log-log plot is only a description, not a test [Experience]. Do not just fit a least-squares line to log-log coordinates (Clauset et al., 2009).
- Estimate the exponent by maximum likelihood and assess goodness of fit with KS and other tests; also fit alternative distributions such as lognormal, exponential, and stretched exponential for comparison (Clauset et al., 2009).
- Check whether the choice of tail starting point x_min is robust and whether the sample size is sufficient; report confidence intervals and sensitivity analyses (Clauset et al., 2009).
- When data are discrete, truncated, or have measurement error, use the corresponding variant; do not copy the continuous formulas [Experience].
- Write the conclusion as “compatible with a power law / preferred over alternative distributions”, not “proved a power law” (Clauset et al., 2009).
- Network data (such as degree distributions): preferential attachment can generate power laws, but it is not the only mechanism (Barabási & Albert, 1999; Newman, 2005).

**Judging whether it is critical / at SOC**
- Look for multiscale evidence: distributions, fluctuations, correlation length, finite-size scaling; a single power law is not enough (Goldenfeld & Kadanoff, 1999; Sornette, 2000).
- Testing SOC requires mechanistic evidence: does the system spontaneously return to criticality without external tuning, do perturbations produce power-law avalanches, and can the model be mapped onto the system (Bak et al., 1987).
- Do not treat “has 1/f noise or power-law avalanches” as evidence of SOC; the sandpile power law is a model property (Bak et al., 1987).
- [Experience] Report the observation window, sample size, and cutoff point; power laws under small samples are fragile.

**Monitoring and early warning of critical transitions**
- Use critical-slowing-down indicators: declining recovery rate, rising variance, rising autocorrelation (Scheffer et al., 2009).
- Cross-validate across multiple indicators and multiple scales; a single indicator gives false positives under noise and seasonality (Scheffer et al., 2009).
- Different systems use different indicators; calibrate first on systems with known transitions; do not promise “when” it will happen (Scheffer et al., 2012).
- [Experience] Treat early-warning signals as “rising risk” rather than a “countdown”; state the false-positive rate and the baseline.

**Scaling laws and cities / biology**
- When estimating scaling exponents, state the definition of the city / sample, whether the data are cross-sectional or longitudinal, and how many orders of magnitude the size spans (Bettencourt et al., 2007).
- Superlinear socioeconomic indicators are empirical regularities; do not treat them directly as causal policy conclusions [Experience].
- When using a mechanistic model such as WBE, check the data and the range of applicability; fits of biological scaling are contested (West et al., 1997).
- [Experience] Report residuals, confidence intervals, and robustness; recompute once with a different definition.

**Human behavior / bursty activity**
- First test whether it is Poisson: whether the interval distribution is heavy-tailed and whether there is bursting (Barabási, 2005).
- The queueing model is one candidate mechanism, not the only explanation; validate it on your own data first (Barabási, 2005).
- [Experience] Distinguish individual bursts from population rhythms (daily, weekly); do not apply the task-queueing mechanism to all behavior.

**Routine checks when writing / reviewing**
- Power laws: give MLE, goodness of fit, comparison with alternative distributions, and x_min sensitivity; do not just show one log-log plot (Clauset et al., 2009; Newman, 2005).
- SOC: distinguish “the model produces a power law” from “the data support SOC”; the mechanism must map onto the system (Bak et al., 1987).
- Early warning: report the baseline false-positive rate and consistency across indicators (Scheffer et al., 2009; Scheffer et al., 2012).

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| A straight line on a log-log plot means a power law | Requires MLE fitting, goodness of fit, and comparison with alternative distributions | (Clauset et al., 2009; Newman, 2005) |
| A heavy tail is a power law / scale-free | Heavy tails can come from lognormal, stretched exponential, etc.; comparison is needed | (Newman, 2005; Clauset et al., 2009) |
| Fitting a power law finds the mechanism | The same distribution can come from different mechanisms; independent mechanistic evidence is needed | (Barabási & Albert, 1999; Clauset et al., 2009) |
| Power-law avalanches mean the system is self-organized critical | The sandpile power law is a model property; real-world SOC needs mechanistic evidence | (Bak et al., 1987) |
| All complex systems sit at a critical point | Criticality is only one class of mechanism; over-unified arguments are weak | (Bak, 1996) |
| Early-warning signals guarantee a critical transition | Not a sufficient condition; noise and seasonality produce false positives | (Scheffer et al., 2009) |
| Early-warning signals can predict when collapse happens | When the threshold is crossed is limited by randomness and the observation scale | (Scheffer et al., 2012) |
| Urban scaling exponents are universal constants usable directly in policy | Coefficients change with city definitions and cross-sectional data | (Bettencourt et al., 2007) |
| The biological 3/4 scaling law is no longer contested | Theoretical derivation; fits to some data are contested | (West et al., 1997) |
| Human activity is a Poisson process | Waiting times are heavy-tailed and activity is bursty | (Barabási, 2005) |
| Burstiness is a universal law of human behavior | Based on specific data such as email; generality is contested | (Barabási, 2005) |
| 1/f noise proves the system is at self-organized criticality | It only shows scaling; the sandpile power law is a model property | (Bak et al., 1987) |

## Controversies and frontier

- **How common power laws really are** (contested): The rigorous procedure of Clauset et al. (2009) makes many claimed power laws fail; Newman (2005), by contrast, treats
  power laws / Pareto / Zipf as phenomena with a wide range of generating mechanisms. The dispute is not “are there power laws” but “assume they are common, or assume they are rare”.
- **Scope of self-organized criticality** (contested): The sandpile model of Bak et al. (1987) is a powerful mechanistic example; Bak (1996) brings earthquakes,
  extinctions, and stock markets all into SOC with a weak lumping argument; whether real systems self-organize to criticality needs case-by-case testing.
- **Statistical power of early-warning signals** (frontier, preliminary): Scheffer et al. (2009) give mechanisms and indicators, and Scheffer et al. (2012)
  acknowledge that different systems need different indicators and that prediction time is limited; the trade-off between false positives and missed warnings still has no unified standard.
- **Mechanisms of scaling laws** (contested): The fractal transport network of West et al. (1997) explains the 3/4 power, but later fits to some biological data are contested.
  Cross-sectional data and definition dependence in urban scaling (Bettencourt et al., 2007) also limit causal interpretation.
- **Generality of human dynamics** (contested): The queueing model of Barabási (2005) explains heavy-tailed waiting times; data sources are limited, and generality is contested.
- **Applications of criticality prediction in finance and other fields** (contested): Sornette (2000) introduces tools of critical phenomena, but some application cases in the book (such as financial forecasting)
  are widely contested.

## Citation boundaries

- Clauset et al. (2009): applies only to univariate distributions; cannot replace mechanistic explanation; requires sufficient samples, and the choice of x_min affects exponent estimates.
- Newman (2005): a mathematical and physical perspective; empirical test details are less thorough than in Clauset et al. (2009); a generating mechanism is not proof from data.
- Barabási & Albert (1999): preferential attachment is only one possible mechanism; the degree distributions of many real networks are not strictly power-law.
- Bak et al. (1987): the power law of the sandpile model is a model property; it cannot directly imply that a real system is at self-organized criticality.
- Bak (1996): popular-science exposition; the argument lumping many phenomena into SOC is weak.
- Scheffer et al. (2009): early-warning signals are not sufficient conditions; noise and seasonality cause false positives.
- Scheffer et al. (2012): a review, giving no general prediction method; predicting when a threshold will be crossed remains limited.
- Sornette (2000): broad coverage; some application cases (such as financial forecasting) are widely contested.
- Bettencourt et al. (2007): based on cross-sectional data and country-specific city definitions; scaling coefficients change with definitions.
- West et al. (1997): theoretical derivation; later fits to some biological data are contested.
- Barabási (2005): based on specific data such as email; generality is contested.
- Goldenfeld & Kadanoff (1999): a short commentary, giving no systematic method; cannot serve as a basis for empirical tests.
