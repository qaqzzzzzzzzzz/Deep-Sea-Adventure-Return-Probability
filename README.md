# Return Probability in the First Round of a Two-Player Deep Sea Adventure Game

This project uses exact computational modeling to study return outcomes in *Deep Sea Adventure*, a board game in which two divers share one oxygen supply while carrying their own Treasure Chips.

## Research question

In the first round of a two-player *Deep Sea Adventure* game in which A takes the first turn, how are the numbers of Treasure Chips carried by A and B when A decides to turn back associated with A’s probability of eventually returning to the submarine?

## Approach

We model the first round as a finite-state system and compute A’s exact conditional return probability from each complete turn-back state. The model follows the dice distribution and legal action branches, assigns probability 1/2 to each of two legal actions (and probability 1 when only one action is legal), applies a five-chip load cap as a modeling assumption, and reuses repeated states through dynamic programming. These probabilities are exact under the model assumptions; they do not estimate real-player behavior.

The model describes the full 32-space board. Because the complete 32-space state space could not be enumerated within the available computing resources, we completed two analyses:

- **16-space board:** a complete enumeration of reachable A turn-back states with A carrying at least one Treasure Chip.
- **32-space board:** exact solutions for 3,130 reachable turn-back states selected under a fixed classification procedure. This is a selected set, not a complete enumeration of the 32-space state space.

## Findings

Across both analyses, higher Treasure Chip loads were generally associated with lower mean return probabilities. High-load groups also contained many states with an exact return probability of zero. The same pair of loads can correspond to different probabilities because oxygen, player positions, and the board map also affect the outcome.

These are associations within the modeled game and its assumptions. The probabilities are conditional on a specified turn-back state; they are not estimates of real-player behaviour or of success from a random opening game.

## Project materials

- Final report: [Group36 Final Report.pdf](Group36%20Final%20Report.pdf)
- Presentation: [Group36_presentation.pdf](Group36_presentation.pdf)
- 32-space methods and findings: [32_space_findings_and_methods.md](32_space_findings_and_methods.md)
- 32-space heatmap: [32_space_heatmap.png](32_space_heatmap.png)
- 32-space violin plot: [32_space_violin_plot.png](32_space_violin_plot.png)
- 32-space table-style violin plot: [32_space_violin_table.png](32_space_violin_table.png)
- 32-space summary workbook: [32_space_data_and_statistics.xlsx](32_space_data_and_statistics.xlsx)
- Load-pair summary: [summary_30_load_pairs.csv](summary_30_load_pairs.csv)

## Contributors

Group 36: Fang Yufei, Guan Yinzhen, Ma Shengyao, Wu Haiyue, and Zhong Anqi.

## Citation

Please cite the final report and link to this repository when using these materials.
