# Deep Sea Adventure: treasure loads and A's return probability

## Scope and methods

This analysis concerns the first dive with two divers and A as the starting player. It describes the 17 turnback-state classes represented in all 30 combinations of A's and B's treasure loads. It does not describe the distribution of all reachable states on the 32-space board, or the success rate of a randomly played game. Exact oxygen levels, positions and maps can differ between load groups. The comparisons are descriptive, not causal.

The original results contain 3,130 selected reachable states. A class was retained only if the coverage table reported five selected states for each of the 30 load pairs: A=1–5 and B=0–5. This gives 17 common classes and 2,550 states, with 85 states per load pair. The remaining 580 states are excluded from the main plots but retained in the package. B=0 is retained: it means that B carries no treasure when A turns back, not that B eventually returns empty-handed.

Here, **treasure load** means the **number of treasures carried**. **Treasure Chip** and **Blank Chip** refer to board spaces, not the divers' loads.

Each value of `p` is A's exact return probability conditional on a particular turnback state. Group means are unweighted arithmetic means across selected states. Original fractions are retained, and exact fractions were used to calculate the means before conversion to decimals. Quartiles use inclusive linear interpolation, consistent with Excel's QUARTILE function. Undefined `p_main` values remain blank, not zero.

The violin plot uses the 2,550 individual probabilities. Each panel fixes A's load, and the horizontal axis varies B's load from 0 to 5. All panels use the same 0–1 vertical scale. The heatmap shows the 30 group means, also on a 0–1 scale. Scientific notation preserves tiny positive values. Smoothing in the violins adds no observations.

## 1. Fix A's treasure load and vary B's load

Each row fixes A's treasure load and shows all six group means as B's load changes from 0 to 5. All entries are percentages; each mean uses 85 selected states.

| A's load | B=0 | B=1 | B=2 | B=3 | B=4 | B=5 | Change, B=5 minus B=0 (percentage points) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 91.870044% | 74.053047% | 57.136047% | 39.698824% | 20.192670% | 1.946311% | -89.923733 |
| 2 | 51.836683% | 33.760315% | 21.901317% | 12.669313% | 3.136442% | 0.232389% | -51.604294 |
| 3 | 9.649953% | 5.262298% | 2.615474% | 1.187496% | 0.172678% | 0% | -9.649953 |
| 4 | 0.012090% | 0.008340% | 1.160675e-5% | 7.969453e-5% | 0% | 0% | -0.012090 |
| 5 | 0% | 0% | 0% | 0% | 0% | 0% | 0 |

For A=1, 2 and 3, mean p decreases at every adjacent increase in B's load. For example, at A=1 it falls from 91.87% at B=0 to 1.95% at B=5. All six A=5 group means are zero.

The pattern is not strictly monotonic for A=4. On the 0–1 probability scale, mean p increases slightly from `1.160675e-7` at B=2 to `7.969453e-7` at B=3. The former group contains three nonzero states out of 85, whereas the latter contains only one. Both the frequency and magnitude of nonzero probabilities affect the mean. It would therefore be inaccurate to claim that each additional treasure carried by B always reduces A's return probability.

## 2. Fix B's treasure load and vary A's load

Each row below fixes B's load and shows all five group means as A's load changes from 1 to 5. These are the same results viewed in the other direction, not a second dataset. All entries are percentages.

| B's load | A=1 | A=2 | A=3 | A=4 | A=5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0 | 91.870044% | 51.836683% | 9.649953% | 0.012090% | 0% |
| 1 | 74.053047% | 33.760315% | 5.262298% | 0.008340% | 0% |
| 2 | 57.136047% | 21.901317% | 2.615474% | 1.160675e-5% | 0% |
| 3 | 39.698824% | 12.669313% | 1.187496% | 7.969453e-5% | 0% |
| 4 | 20.192670% | 3.136442% | 0.172678% | 0% | 0% |
| 5 | 1.946311% | 0.232389% | 0% | 0% | 0% |

For each fixed B load, mean p is non-increasing as A's load rises from 1 to 5. All 425 selected states with A=5 have exact probability zero. This is a statement about the selected states, not proof that A can never return with five treasures from any reachable 32-space state.

Very small and exactly zero probabilities must be distinguished. For example, A=4, B=0 has mean p of only `0.000120900656`, but 25/85 states (29.41%) still have positive probabilities.

## 3. Combined answer to the research question

Within these selected 32-space turnback states, higher treasure loads carried by A and B are generally associated with lower return probabilities for A. This conclusion combines the two comparisons above: increasing B's load usually lowers the mean for a fixed A load, while increasing A's load never raises the mean for a fixed B load in this dataset. The small A=4 reversal prevents a claim of universal monotonicity.

However, fixing a treasure load does not fix the full state. Oxygen, exact positions and maps can still differ, both between and within load groups. These patterns are consistent with the model's movement penalty and shared oxygen mechanisms, but do not establish that changing treasure counts alone causes the observed differences.

### Within-group variation

Of the 30 groups, 21 have median p=0, including nine groups whose probabilities are all zero. Some lower-load groups have widely dispersed distributions, while higher-load groups concentrate near zero.

For A=1, B=4, the mean is 20.192670%, but the median is only about `0.000028755315` as a probability, or 0.002876%. There are 44/85 nonzero states (51.76%). A minority of relatively high probabilities raises the mean substantially. A mean of about 20% does not imply that most states have a probability near 20%.

Two states also illustrate substantial variation within the same load pair and position class. Both have A=2 and B=1, with A at spaces 11–21 and B already returning from spaces 1–10:

| State variable | State 1 | State 2 |
| --- | --- | --- |
| Original CSV line, including header | 789 | 788 |
| Oxygen remaining | 21 | 20 |
| A's position | 20 | 11 |
| B's position | 10 | 1 |
| B's direction | Returning | Returning |
| Blank Chip positions on the original map | 12, 17, 20 | 4, 5, 11 |
| A's return probability p | 10.311479% | 99.590470% |

State 2 has slightly less oxygen, yet a much higher return probability. The loads and coarse position class are identical, but the exact positions and map differ. Treasure loads alone are therefore insufficient to determine p. This is not a controlled comparison that changes only one variable, so it does not identify the independent contribution of position, oxygen or map layout.

### Sensitivity check: conditioning on B not finally returning empty-handed

`p_main` is A's return probability conditional on B not finally boarding the submarine empty-handed. This condition is impossible in 17 of the 2,550 selected states, so their values are undefined and excluded from this summary, leaving 2,533 eligible states.

For B=0, `n_main` is 80, 80, 83, 81 and 84 for A=1–5 respectively. Each of the other 25 load pairs has `n_main=85`.

| Load pair | mean_p | mean_p_main | n_main |
| --- | ---: | ---: | ---: |
| A=1, B=0 | 91.870044% | 90.642399% | 80 |
| A=2, B=0 | 51.836683% | 50.156629% | 80 |
| A=3, B=0 | 9.649953% | 7.998209% | 83 |
| A=1, B=5 | 1.946311% | 1.946311% | 85 |

The main patterns remain: mean_p_main decreases with B's load for A=1, 2 and 3, is non-increasing with A's load for every fixed B load, and remains zero throughout A=5. The small A=4 reversal between B=2 and B=3 also remains. The largest absolute difference between the two group means is about 1.680054 percentage points, at A=2, B=0.

Conditioning does not lower every group mean. At A=4, B=2, the mean rises slightly from `1.160675e-7` to `1.161716e-7`. Eligibility counts also change for some groups. The reported statistic first conditions within each eligible state and then averages those probabilities equally. It is not the probability obtained by pooling all states and then conditioning once.

These findings apply only to the selected states in the 17 common classes. They should not be presented as random-game success rates or independent causal effects of treasure load.

## Coverage and data checks

The workbook's Class coverage sheet identifies the retained classes and provides English translations alongside the original class labels. The four excluded classes are:

- A at spaces 1–10, with B outbound at spaces 1–10;
- A at spaces 1–10, with B already in the submarine;
- A at spaces 11–21, with B already in the submarine;
- A at spaces 22–32, with B already in the submarine.

All 3,130 original states have distinct original maps/states. Two pairs become identical only after solver normalization. The analysis follows the prescribed original-state selection and does not deduplicate these further. Both reference checks agree: A=1, B=0 gives n=85 and mean_p=0.918700439; A=1, B=5 gives n=85 and mean_p=0.019463110. The original files, exact fractions and source labels are retained for traceability.
