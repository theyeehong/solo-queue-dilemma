# Solo Queue Dilemma

When does playing for the team survive in a population of players chasing individual rewards? This FIT3139 modelling project uses a Prisoner’s Dilemma inspired by *League of Legends* solo queue to study how cooperation emerges and how it responds to an influx of selfish players.

In the model, cooperating means helping teammates or contesting team objectives. Defecting means prioritising individual gains, such as farming while teammates need help. The payoffs are model assumptions, and the experiments use simulated players.

## Model

| Your action | Teammate cooperates | Teammate defects |
| --- | ---: | ---: |
| Cooperate | 4, 4 | 0, 5 |
| Defect | 5, 0 | 1, 1 |

Each cell lists your payoff first. Defection earns the higher individual payoff against either action, so mutual defection is the Nash equilibrium. The deterministic replicator model predicts that the share of cooperators approaches zero from any mixed starting population.

The evolutionary model gives each player an 8-bit strategy that encodes a probability of cooperation. Players sample their actions in randomly paired games, and their average payoff determines their fitness. The notebook carries over the top 5% of players by fitness and fills the remaining spots using fitness-proportional selection, single-point crossover, and independent bit-flip mutation. It tracks the population’s mean cooperation probability using 100 players and 20 games per player per generation.

## Reported results

- **Mixed starting population.** With a 5% per-bit mutation rate, mean cooperation fell from about 50% to about 20% and stayed near that level through the 100-generation experiment.
- **Starting from full defection.** Across 150 generations, higher mutation rates sustained higher mean cooperation within the tested range.

  | Per-bit mutation rate | Approximate mean cooperation |
  | ---: | ---: |
  | 0.1% | Just above 0% |
  | 1% | 5% |
  | 5% | 20% |
  | 10% | 32% |
  | 20% | 41% |

- **Introducing pure defectors.** After 150 generations at a 20% mutation rate, replacing 20% of the population with pure defectors lowered mean cooperation from about 41% to about 35%. It recovered to about 41% within roughly 15 generations.

## Repository contents

- [report.pdf](report.pdf) is the FIT3139 Assignment 3 report by Yee Hong Teh. It contains the model assumptions, experimental settings, plots, and interpretation for the solo queue study.
- [codes.nb](codes.nb) contains the deterministic baseline, genetic algorithm, mutation-rate sweep, and pure-defector invasion experiment.

## Run the notebook

Open `codes.nb` in Wolfram Mathematica (created with version 14.3) and use **Evaluation → Evaluate Notebook** to run the cells in order. The notebook also includes saved plots.

The results above come from the report. The notebook runs the mixed-start comparison for 150 generations, while the report describes 100. The notebook uses 50 trials for the invasion experiment, while the report describes 100. The invasion code sets the per-bit mutation rate to 20% even though its plot title says 0.2%.
