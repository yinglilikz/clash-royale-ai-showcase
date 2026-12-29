[简体中文](../开发记录.md) | **English**

# Development log

This log records the main work, experimental data and conclusions from 13 to 29 December 2026. Square brackets after a win rate give the 95% confidence interval. A “tick” is one time step of the battle engine, 50 milliseconds. Related documents: [project home](../../README.en.md), [technical documentation](technical.md).

| [1 · Timeline](#1-timeline) | [2 · Imitation learning and search distillation](#2-imitation-learning-and-search-distillation) | [3 · Self-play reinforcement learning](#3-self-play-reinforcement-learning) | [4 · Forward search](#4-forward-search) |
|:---|:---|:---|:---|
| [5 · Deployment latency](#5-deployment-latency) | [6 · Agreement between engine and real matches](#6-agreement-between-engine-and-real-matches) | [7 · Human behaviour model and evaluation calibration](#7-human-behaviour-model-and-evaluation-calibration) | [8 · Network enlargement and specialised training](#8-network-enlargement-and-specialised-training) |
| [9 · Rejected approaches](#9-rejected-approaches) | [10 · Main conclusions](#10-main-conclusions) | | |

## 1. Timeline

| Date | Work | Result |
|---|---|---|
| 13 Dec | Set up the environment, surveyed open-source projects, implemented state reading and tapping | Match logs recorded from this day |
| 14 Dec | Imitation learning on 252,000 replays | Base model `full_bc` |
| 15 Dec | Continuous ladder play; compensation for deployment latency | Win rate in simulation raised from 30% to 41% |
| 15–22 Dec | Seven rounds of search distillation | 55%–61% against `full_bc`, no further improvement |
| 16 Dec | Collection of TV Royale replays | Updated daily, 515 matches by 27 December |
| 23 Dec | Started self-play training; implemented real-time forward search; compared the engine with real matches | 78.5% against `full_bc` after 20 iterations; search wins 87.5% against no search |
| 24 Dec | Precomputed search and direct touch input; new network architecture; human behaviour model | Time from screen update to tap reduced to about 1 ms |
| 25 Dec | Network enlarged to 15.10 M parameters; more input features; corrected reconstruction of abilities and transforming units | 53% against the previous model |
| 26 Dec | Evaluation calibrated on 841 real matches; started specialised training | Training after calibration: +2.7 percentage points over ppo6 |
| 27 Dec | Specialised training passed evaluation at iteration 400 | +0.9 percentage points over iteration 300, deployed automatically |
| 28 Dec | Implemented the [model server](model-server.md): a separate process per match, strength tiers, encrypted transfer | 384 decisions identical to the local program |
| 29 Dec | Added access control, reconnection, a separate client and a deployment package | Three real matches played with the package |

## 2. Imitation learning and search distillation

The base model was trained on expert replays; its targets were the cards, placements and waits in the replays. Three problems appeared in live play: slow reactions after an enemy attack (median 3.0 seconds, against 2.0 seconds in expert replays), too many cards played in quick succession, and no response to new cards that did not occur in the replays.

Search distillation used the actions selected by forward search as training targets. Seven rounds were run with different data sources, sample mixes and wait labels. All of them won 55%–61% against `full_bc`.

## 3. Self-play reinforcement learning

### 3.1 Training conditions

After a review of the live data, the training environment was set to match live conditions:

- The delay from tap to deployment is drawn from the measured distribution. The median over 791 card plays in 25 matches was 24 ticks.
- Enemy cards become visible after they land, both in training and in evaluation.
- The match clock uses the timer field that advances 20 ticks per second; decision times and position extrapolation were corrected accordingly.
- The level of every card is drawn independently. In 90 measured matches, 80% of opponents had a King Tower one level higher, and the average card level difference was 0.3–0.5 levels.

### 3.2 Training progress

| Comparison | Win rate | Matches |
|---|---|---|
| Iteration 20 vs `distill_r3` | 62.7% [58.7, 66.4] | 600 |
| Iteration 20 vs `full_bc` | 78.5% | 600 |
| Iteration 60 vs iteration 30 | 48.9% [45.5, 52.4] | 800 |
| Iteration 90 vs iteration 60 | 61.1% | 1,000 |
| Iteration 120 vs iteration 90 | 56.8% | 1,000 |
| Iteration 150 vs iteration 120 | 50.6% | 1,000 |
| Iteration 180 vs iteration 120 | 57.3% | 1,000 |
| Iteration 210 vs iteration 180 | 51.1% | 1,000 |

- **Stall between iterations 30 and 60**: the averaged weights of three checkpoints won 54.1% against iteration 30, which indicates excessive update noise. Changes: an exponential moving average of the weights, automatic learning-rate adjustment by KL divergence, privileged inputs for the value network, fewer high-confidence wait samples, and a reward for the tower hitpoint difference.
- **Stall between iterations 120 and 150**: the reference model of the policy constraint was fixed, so the constraint became stronger as the policy moved away. After the reference model was updated every 30 iterations, the win rate rose again.
- **Advantage estimation**: after measuring the consistency of gradient directions, λ was changed from 0.95 to 0.8. The signal share of the play direction rose from 58% to 86% and that of the placement direction from 1.2% to 5.4%; the cosine similarities of the gradient directions were 0.99 and 0.97.
- **Limit of the first model**: the 2.93 M parameter model stopped improving after iteration 310; iteration 480 won 49.9% against iteration 310.

### 3.3 Faster training

Environment stepping and observation building were ported to Rust and compared bit by bit with the Python implementation over 56,000 steps in 172 matches; the results were identical. Policy inference uses a half-precision copy with one ninth of the error of the earlier mixed-precision scheme. The time per iteration fell from 30 to 21 seconds.

## 4. Forward search

### 4.1 Feasibility

| Search | Win rate against the same model without search | Matches |
|---|---|---|
| Full information, placement only | 86.0% [80.5, 90.1] | 200 |
| Full information; timing, card and placement | 94.0% [87.5, 97.2] | 100 |
| Visible information, 1 opponent hand, placement only | 57.5% [49.8, 64.9] | 160 |
| Visible information, 4 opponent hands, placement only | 75.6% [68.4, 81.6] | 160 |
| Visible information, 4 opponent hands; timing, card and placement | 87.5% [81.5, 91.8] | 160 |

The full-information results are an upper bound and are not used in live play. Live play uses the last variant, enabled since 23 December.

### 4.2 Requirements

- The reconstructed position must include attack progress, attack targets and projectiles in flight. For 179 real positions simulated 1 to 3 seconds ahead, the median position error was 0.02–0.05 tiles and the hitpoint error 0.7%–1.5%.
- The opponent's hand must be sampled several times and the values averaged.
- The simulation needs a horizon of about 12 seconds. Relative to the conclusions at 18 seconds, the correlation was 0.54 for 6 seconds and 0.84 for 12 seconds.

### 4.3 Performance

- The simulation is implemented in Rust, with lightweight policy networks playing both sides. Simulating 10 candidate actions with 4 hands for 12 seconds takes about 0.1 seconds on 8 threads.
- Matrix operations use AVX-512; the time per position and step fell from 832 to 397 microseconds with identical results.
- Search has two stages: 2 sampled hands first reduce the candidates to 5, then the number of samples is increased. At similar cost, the gain is 12% higher than with a single stage.
- The lightweight policy network was enlarged from 2 layers of width 64 to 2 layers of width 96 and won 65.0% [61.6, 68.2] against the original (800 matches).

## 5. Deployment latency

Every additional tick of delay costs about 1.2 percentage points of win rate (1,000 matches). The following measures were taken.

**Shorter interval between taps.** Every card play consists of two taps, card and placement. Measurements over 524 live card plays, excluding computing time:

| Tap interval | Global | CN |
|---|---|---|
| 0.1 seconds | 23.6 ±0.4 ticks | 30.0 ±0.7 ticks |
| 0.05 seconds | 22.7 ±0.7 ticks | 28.5 ±0.8 ticks |
| 0.02 seconds | 22.3 ±0.3 ticks | 27.6 ±0.4 ticks |

**Writing directly to the touch device.** The two taps now take 29 instead of 63 milliseconds.

**Precomputed search.** Over 45 matches, 86% of the card plays happened while the opponent had not played a new card. After each decision, the system advances the position by 0.5 seconds in the background and runs the search, so the result is available at the next decision time.

**Early taps.** Measurements showed that the game accepts a tap and queues it if the Elixir will be sufficient within 1.1 seconds. The system taps early accordingly.

**Repeated taps.** Every tap is sent twice. Over 1,039 card plays, the share of plays that did not land fell from 5.1% to 2.0% on Global and from 4.3% to 1.0% on CN.

Together, these measures reduced the deployment latency from 30.7 to 27.8 ticks on CN and from 24.3 to 20.4–22 ticks on Global.

## 6. Agreement between engine and real matches

Every frame of a real match is reconstructed as an engine position, advanced by 1 to 3 seconds and compared with the recording. Main differences corrected on 23 December:

| Difference | Effect |
|---|---|
| Unit positions were read from the previous tick, 50 ms late | Attack times shifted in general |
| Frozen units and towers acted again after reconstruction | Tower damage overestimated |
| Shields were restored to full value | Units such as Royal Recruits and Dark Prince overestimated |
| Wrong names for summoned units, which then did not move | Follow-up attacks underestimated |
| Charged jumps and dashes were lost | Damage of Mega Knight and Bandit underestimated |
| Used abilities could be used again | Heroes and Champions overestimated |
| Balance changes were missing | Damage of Barbarian King underestimated |

After the position fix, the share of attacks that occur at the same time as in the real match when simulating 10 ticks ahead rose from 5% to 78% for Hog Rider, from 27% to 80% for Royal Recruits, from 25% to 69% for Barbarians and from 35% to 62% for Skeletons.

On 25 December, the reconstruction of transforming and summoned units was corrected further. When simulating 6 ticks ahead, mismatches in unit hitpoints fell from 47.8 to 16.1 per thousand (110 matches); for the Evolved Witch, the share of matching reconstructions rose from 41% to 90%.

## 7. Human behaviour model and evaluation calibration

- **Sample extraction**: card plays are located by sudden drops of the opponent's Elixir, and the hand is inferred from the order of the cards. In 76 of 80 matches the inferred hands were completely correct. By 27 December, 310,000 samples had been collected from 2,148 matches.
- **Opponent in search**: when the human behaviour model replaced the system's own policy network, the correlation for predicting tower hitpoints 12 seconds ahead rose from 0.733 to 0.767.
- **Evaluation calibration**: early evaluations used opponents weaker than human players and overestimated the differences between model versions. Since 26 December, evaluation uses the decks and levels of 841 real matches and sets the skill of the opponent according to the level difference. After calibration, ppo1, ppo5 and ppo6 scored 58.9%, 68.3% and 69.7%.
- **Training opponents**: the same calibration is used, so that training opponents match the level of real opponents.

## 8. Network enlargement and specialised training

| Version | Parameters | Change | Result |
|---|---|---|---|
| ppo1 | 2.93 M | Self-play | 53.0% in evaluation |
| ppo4 | 6.69 M | New architecture, human behaviour model as training opponent | 63.9% in the same evaluation |
| ppo5 | 6.69 M | Lower learning rate | 71% in the same evaluation |
| ppo6 | 15.10 M | 10 instead of 6 layers, feed-forward width doubled | 53% against ppo5 |
| ppo7 | 15.10 M | Additional inputs: control states, attack timing, levels | No significant difference from ppo6 |
| ppo8 | 15.10 M | Training opponents calibrated on real matches; 40% of matches start from real positions | +2.7 ±1.9 percentage points over ppo6 |
| my1 | 15.11 M | Specialised training with the live decks and real levels | Iteration 300: +1.2 percentage points over ppo8; iteration 400: another +0.9 |

The network was enlarged with an initialisation that leaves its outputs unchanged, so training did not have to start again. The evaluation was recalibrated on 26 December; results from before and after are not directly comparable.

## 9. Rejected approaches

| Approach | Test result | Conclusion |
|---|---|---|
| Distilling search results into the policy network | 38,400 placement samples and 54,000 play samples; improvement of 0.0001–0.0002 on the validation set | The gain of search depends on the individual position; real-time search is kept |
| Decision period of 0.25 seconds | 50.4% [47.3, 53.5] (1,000 matches) | 0.5 seconds kept |
| Forced search in high-threat positions | Positive offline, 36.2% [30.4, 42.5] in matches (240) | Match results decide; rejected |
| No waiting restriction at low Elixir | 47.9% in matches (240) | Rejected |
| Averaging the weights of iterations 320 to 490 | 10 checkpoints 49.7%, 18 checkpoints 49.0% (1,000 matches) | The stall at this stage was not caused by update noise |
| Lower temperature for the play decision | 0.12 and 0.03 won 51.2% and 51.5% against 0.3 (800 matches each) | Within the error; 0.3 kept |
| Stronger policy network as search opponent | Correlation for tower hitpoints fell from 0.755 to 0.718 (346 matches) | The opponent should be close to human level |
| Wider spacing of candidate placements | +0.0021 ±0.0087 per decision (1,005 decisions) | No significant gain |
| Training an opponent specifically against the fixed model | Win rate stayed at 31%–32% after 30 iterations and 18,000 matches | Longer training alone does not overcome the plateau |
| Search with a small value network trained on human data | Correlation for predicting the winner rose from 0.43 to 0.51; gain in action selection −0.059 ±0.020 | Predicting the winner and selecting actions have different requirements |

## 10. Main conclusions

1. Training conditions should match live play, including the latency distribution, visible information, card levels and opponent skill.
2. At a plateau, first distinguish between update noise, constraint strength and model capacity, then choose the corresponding measure.
3. The accuracy of position reconstruction determines whether forward search is effective; attack progress, control states and projectiles all have to be restored.
4. Offline metrics and match results can disagree; deployment is decided by match results.
5. The statistical error is about ±5.7 percentage points for 300 matches and ±3.1 for 1,000; differences smaller than the error are not interpreted.
