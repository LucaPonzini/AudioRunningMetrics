# SoundTrackDB - Final Explainability Synthesis

## Predictive Performance

The final subject-independent evaluation includes
2350 audio windows from 12
held-out subjects.

The cadence Random Forest achieves a subject-balanced
MAE of 1.6870
steps per minute and an R-squared value of
0.9479.

The weighted ground contact time ensemble achieves
a subject-balanced MAE of
27.1216
milliseconds and an R-squared value of
0.4022.

## Cadence Explainability

Impurity-based importance, grouped permutation
importance and TreeSHAP consistently identify
modulation descriptors as the dominant source
of predictive information.

Permuting modulation descriptors increases
subject-balanced MAE by
7.9488
steps per minute.

Modulation accounts for
70.08%
of aggregated absolute SHAP importance.

These findings are consistent with the periodic
nature of running footstep sounds.

## Ground Contact Time Explainability

Model-specific importance measures identify
Log-Mel descriptors as highly relevant within
the individual Random Forest and Ridge models.

However, ensemble-level grouped permutation
and grouped Shapley analyses identify spectral
descriptors as the dominant feature family.

Permuting spectral descriptors increases
subject-balanced MAE by
11.0320
milliseconds.

Spectral descriptors account for
32.81%
of grouped absolute Shapley importance.

The two ensemble-level family rankings achieve
a descriptive Spearman correlation of
1.0000.

This agreement should be interpreted in the
context of correlated predictors, finite
background samples and interventional
feature combinations.

## Local Explainability and Failure Analysis

The largest cadence prediction error is
25.3530
steps per minute.

The largest ground contact time prediction error
is 165.8382
milliseconds.

For the worst ground contact time prediction,
all three ensemble components underestimate
the reference value.

The concentration of large errors within
particular recording sessions suggests
heterogeneous prediction difficulty.

The available evidence does not establish
the underlying causes of these failures.

## Experimental Integrity

All four final fitted pipelines were recovered
without additional training.

The original held-out predictions were reproduced.

The original subject split was verified using
the canonical JSON hashing protocol.

All upstream evaluation artifacts were verified
using SHA-256 checksums.

All SHAP and grouped Shapley additive
reconstruction checks were successful.

Held-out explanations were not used for
model selection, hyperparameter tuning
or preprocessing fitting.

## Limitations

- Feature importance and Shapley attributions describe predictive associations, not causal biomechanical mechanisms.
- Correlated and redundant acoustic descriptors may share, redistribute or cancel attribution.
- Impurity-based importance can be affected by feature cardinality and training distributions.
- Standardized Ridge coefficient magnitudes do not directly measure predictive reliance.
- Grouped permutation and interventional Shapley methods can generate unrealistic cross-family feature combinations.
- Permutation variability across five repetitions does not constitute a population-level confidence interval.
- TreeSHAP and Linear SHAP use different reference distributions, limiting direct comparison between model components.
- Global feature-level SHAP explanations are based on 200 held-out windows.
- Exact grouped Shapley values are exact for the specified seven-player coalition game and finite background, not for the complete population distribution.
- Grouped ensemble Shapley explanations use 24 held-out windows and only eight development background observations.
- Perfect agreement between two family rankings does not establish statistical independence or robustness to alternative backgrounds.
- Local best, typical and worst predictions are descriptively selected using observed held-out prediction errors.
- Local attribution explains predictions relative to a reference value, rather than directly explaining prediction errors.
- Failure concentration within particular subjects and sessions cannot establish whether the cause is biomechanical, acoustic or related to reference annotations.
- Ground contact time is inferred indirectly from acoustic information rather than measured directly from physical contact.
- The held-out evaluation contains only 12 independent subjects, limiting population-level generalization.
- The YOLO-derived reference annotations may contain measurement uncertainty.

## Conclusion

Audio-based cadence estimation demonstrates
strong subject-independent predictive performance.

Ground contact time estimation remains more
challenging and depends on a broader combination
of acoustic descriptors.

The explainability results support a distinction
between directly observable rhythmic information
and indirectly inferred biomechanical properties.

The completed analysis provides complementary
global and local descriptions of the final
frozen prediction models.
