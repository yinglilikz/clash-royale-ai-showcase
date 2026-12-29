# Technical Documentation

**English** | [简体中文](../技术文档.md)

This document describes the components of the system, how they are implemented, and their main parameters. Statistics are as of 27 December 2026; earlier measurements are dated.

Related documents: [project home](../../README.en.md), [development log](development-log.md), [how it works](how-it-works.html) (download and open in a browser). File paths refer to modules of the project source code; the complete source code is not public.

| [0 · Overview](#0-overview) | [1 · Environment](#1-environment) | [2 · Reading the game state](#2-reading-the-game-state) | [3 · Battle engine](#3-battle-engine) |
|:---|:---|:---|:---|
| [4 · Observation](#4-observation) | [5 · Action space](#5-action-space) | [6 · Network architecture](#6-network-architecture) | [7 · Training](#7-training) |
| [8 · Model files](#8-model-files) | [9 · Real-time search](#9-real-time-search) | [10 · Evaluation and deployment](#10-evaluation-and-deployment) | [11 · Automation](#11-automation) |
| [12 · Data](#12-data) | [13 · Version history](#13-version-history) | [14 · Selected code](#14-selected-code) | [15 · Known limitations](#15-known-limitations) |

**Terminology.** *Global* and *CN* denote the international and the mainland-China versions of Clash Royale. A *step* is one engine tick of 50 ms (20 steps per second). A *tile* is one cell of the 18 × 32 arena.

## 0. Overview

![System structure: match logs feed training, and new models are deployed after passing evaluation](img/system.svg)

The match program makes one decision every 0.5 seconds:

![Decision pipeline: read, encode, policy, search, act](img/flow.svg)

<details>
<summary>Modules and files</summary>

```
Live play: one separate process per match, live/play_rl.py
 Game client (MuMu Android emulator)
   │  hcr_reader20 (C, runs on the device, one JSON line every 25 ms)
   ▼
 rl/live_state.py      converts frames into observations (shares write_obs in rl/env.py with training)
   ▼
 rl/net.py  NetV2      policy network: wait, play, placement, ability (CPU, 4 threads)
   ▼
 rl/live_search.py + rl/ponder.py    forward search: rebuild the position, simulate 12–18 s, score with the value network (GPU)
   │      ├ rl/rebuild.py            rebuilds the position from visible information, samples opponent hands
   │      ├ rl/engine_live_q26       modified RoyaleSim (Rust) with a built-in lightweight policy network
   │      └ rl/endgame.py            endgame rule
   ▼
 hcr_touch (C)         writes to the touch device /dev/input/eventN
   │
   └→ logs live/logs/bridge17_<time>.jsonl (decisions) and _frames.jsonl (frame-by-frame state)
          ├→ rl/data/opp_seen.jsonl   opponent deck library, used for hand sampling
          ├→ rl/foe_rows.py           decision samples of human opponents for the human behaviour model (retrained daily at 06:30)
          └→ rl/real_start.py         segments of real matches used as training start positions

Training: runs continuously as scheduled task CR_rl
 rl/train.py (main process, GPU) ⇄ shared memory ⇄ 8 environment processes rl/env.py (CPU)
   │  saves rl/runs/my1/it_XXXXX.pt every 10 iterations
   ▼
 rl/promote.py (CR_promote)  evaluates every 100 iterations; on success updates live/player.json, effective from the next match

Automation: live/ladder.py continuous ladder play, live/chores.py routine work between matches, live/daily.py daily tasks, live/tv_collect.py replay collection
```

</details>

## 1. Environment

| Category | Name | Version | Purpose |
|---|---|---|---|
| Operating system | Windows 11 Home China | 10.0.26300 | All programs |
| CPU and memory | i7-11800H (8 cores, 16 threads, AVX-512), 32 GB | | Battle engine, search, main-model inference |
| GPU | RTX 3080 Laptop 16 GB | Driver 621.14 | Training, value-network inference |
| Language | Python | 3.12.10 | Training, live play, automation |
| Deep learning framework | PyTorch (CUDA) | 2.11.0+cu128 (12.8) | `rl/*.py` |
| Numerics, images, tables | NumPy, Pillow, pyarrow | 2.5.5, 13.0.0, 26.0.1 | Observation generation, screen recognition, replay data |
| Engine language | Rust | 1.100.1 | `build/fast/royalesim` |
| Language binding | PyO3 | 0.22 (abi3-py310) | Builds the engine as a Python module |
| Battle engine | RoyaleSim (RoyaleGym project) | 0.1.71, modified build q26 | Training, search, evaluation |
| Device-side programs | C, Android NDK (clang, static x86_64) | r27c | `build/reader/*.c` |
| Android environment | MuMu emulator, Android 15 (SDK 35, x86_64) | adb `127.0.0.1:16384` | Runs both clients |
| Game client | Global / CN | 17.456.261206 / 38.6.3 | |
| Upstream code | Hasty-CR | `repos/hastylmao_Hasty-CR` | Initial architecture `TokenPolicy`, replay conversion `rs_rows` |
| Scheduling | Windows Task Scheduler, `live/bg_run.py` | | See section 11 |

PPO is implemented in this project and does not depend on a third-party reinforcement-learning framework.

Code size: `rl/` 49 files, about 10,000 lines; `live/` 35 files, about 9,900 lines; `live/analysis/` 172 files, about 8,000 lines; about 1,900 lines of C. The engine gains `env.rs` (817 lines) and `roll.rs` (1,510 lines); upstream files such as `state.rs` and `card.rs` are modified.

## 2. Reading the game state

- **Reader**: a C program on the device obtains the match data of the client in read-only mode and outputs one frame every 25 ms. Each frame is one line of JSON containing the match clocks, both players' Elixir and hand records, and the name, side, position, hitpoints, shield, attack progress and projectiles of every unit.
- **Entry point**: after a client update, the program locates the data entry point automatically from the match clock, which advances by 20 every second. This takes about 4 seconds and the result is stored for later matches.
- **Match clock**: a timing field of 20 steps per second. Decision timing, position extrapolation and latency statistics all use this clock.
- **Observation generation**: each frame is restored to the same structure the engine produces and passed to the observation function used in training, so that training and live play receive identical inputs.
- **Screen recognition**: the lobby, reward pages and shop are captured as raw pixels through ADB (about 0.53 s per capture) and recognised by region colours and template matching, using 232 card templates and one set of digit templates.

> [!IMPORTANT]
> Decisions use only information visible to a human player. The opponent's hand is inferred by the sampling method of section 9, and the opponent's Elixir is estimated from the cards they have played; the true value is used only for offline data labelling. During training, the value network may use complete information.

## 3. Battle engine

- **RoyaleSim**: a Clash Royale rules engine written in Rust. It uses integer arithmetic, and identical random seeds produce identical results. One step is 50 ms (20 steps per second) and one tile corresponds to 18,000 coordinate units.
- **Added modules**
  - `env.rs`: the training environment. It handles card plays, advances 10 steps, and writes both players' observations to shared memory. Its output is bit-for-bit identical to the Python implementation `rl/env.py`, verified over 56,000 steps.
  - `roll.rs`: the search simulator. The matrix operations of the lightweight policy network use AVX-512 and run multi-threaded together with the engine; every candidate action has its own copy of the position. Its numerical agreement with `rl/net.py` is verified by `build/obs/roll_check.py`.
- **Card data**: derived from the game data tables. After decoding, they are written to the card data file of the engine; the engine is then rebuilt and the unit and card attribute tables are generated. The current data covers 144 cards and 245 units and applies to both Global and CN.

- **Build and deployment**: every change produces a separate version; live play and training each specify the version they use, currently `engine_live_q26` for both. A new version must pass numerical consistency checks and offline replay before live use.
- **Agreement with the game**: the delay between playing a card and its deployment is drawn once per match, 22–26 steps in 80% of matches and 26–32 steps in 20% (corresponding to CN). At most two cards can be in deployment at the same time, a hand slot cannot be reused before its card lands, and the opponent's cards become visible when they land.

### 3.1 New cards and balance changes

The procedure has six fixed steps. After the first three, the model can play and respond to a new card without retraining; the last three improve its command of the card.

| Step | Work | Command or file |
|---|---|---|
| 1. Check for updates | Compare the content fingerprints of device and local data; if they differ, download and decode the new data and list every addition and change | `build/newcard.py global`, `build/newcard.py cn` |
| 2. Update the engine | Prefer a new RoyaleSim release; otherwise edit the card data, implement special mechanics in the Rust source, and rebuild | `build/fast/royalesim`, `build/obs/build_low.sh` |
| 3. Update attributes and names | Recompute static attributes, add the mapping between units and cards, and verify by offline replay | `python -m rl.stats`, `WHOSE` in `rl/live_state.py` |
| 4. Initialise the embedding | Initialise the embedding of the new card from an existing card with similar attributes and role | `rl/newcard.py` |
| 5. Train | Add decks containing the new card to the training list and continue training | `rl/data/my_decks.json`, `build/obs/start_my1.ps1` |
| 6. Evaluate and deploy | Replace the live model after it passes evaluation | `CR_promote`, `build/obs/exam_my1.sh` |

- Static attributes are part of the network input, so a new card carries its hitpoints, damage, range and similar properties even before any training.
- Measured effect of step 4: with the Barbarian King initialised from the P.E.K.K.A embedding, the model won 66.1% of matches containing the card against the original model (95% confidence interval 62.8%–69.3%, 800 matches).

## 4. Observation

Observations are expressed from the acting player's point of view, one for each side. They are defined by `SPEC` and `SPEC2` in `rl/env.py`.

| Field | Shape | Content |
|---|---|---|
| `unit_ids` | 40 | Unit identifiers, at most 40; when there are more, enemy units closest to the own King Tower take priority |
| `unit_feats` | 40×7 | Side, x, y (extrapolated 24 steps by velocity), remaining hitpoints ratio, airborne, building, reserved |
| `unit_x` | 40×6 | Velocity x, velocity y, age, maximum hitpoints (log), own card not yet deployed, remaining deployment time |
| `towers` | 6 | Remaining hitpoints ratio of the six towers: own left, right, King; enemy left, right, King |
| `scalars` | 4 | Available Elixir (minus cards in deployment), match time, past 2 minutes, past 3 minutes |
| `state_x` | 8 | Estimated opponent Elixir, past 4 minutes, King Tower level difference, remaining time, number and cost of cards in deployment, time since each side's last play |
| `hand` `hand_form` `hand_evo` | 4 / 4 / 4 | Hand, form (normal, Evolution, Hero), whether the next use is evolved |
| `queue` | 4 | Upcoming cards |
| `opp_seen` `opp_last` `opp_last_age` | 8 / 4 / 4 | Cards the opponent has played, the last 4 of them and their age |
| `spell_card` `spell_feats` | 4 / 4×7 | Spells in flight |
| `abil` `mask` `legal` | 2 / 7 / 4 | Cards behind the ability buttons, availability of the 7 action types, legal-placement table of each hand card |
| `unit_z` | 40×17 | v2: shield, crowd control, movement and attack speed changes, charge, ability state, remaining deployment time, time to next attack, reload, attack target, target direction, level |
| `tower_z` | 6×10 | v2: crowd control, attack speed change, attack target, time to next attack, tower troop type, level |
| `hand_z` `seen_z` | 8×2 / 8×4 | v2: level and Evolution progress of the own 8 cards; form, Evolution progress and level of the opponent's known cards |

The v2 features were added on 25 December 2026. They are stored as int8 (1.0 corresponds to 64).

## 5. Action space

- There are 7 action types: wait, play one of 4 hand cards, or use one of 2 abilities. A card play also selects one of 576 placements (18×32); illegal placements are masked in advance by `rl/data/legal.npy` (144 cards × 4 tower states × 576).
- The decision period is 10 steps (0.5 s). When the opponent plays a new card, an additional decision is made, at least 4 steps after the previous one.
- If Elixir stays at its maximum for 6 decision periods (3 s), a card play is forced. The rule is identical in training and live play.
- The action probability has three factors: wait versus play, the hand card, and the placement; the probability of a card play is their product. In live play, the wait-versus-play decision uses temperature 0.3, the others 0.5, and the most probable action is selected. Training samples from the distribution.

## 6. Network architecture

![Network: 69 input tokens, a 10-layer Transformer, and outputs for action, placement and position value](img/network.svg)

The network is `NetV2` in `rl/net.py`. The live model `my1_00400.pt` has 15.11 million parameters: width 256, 10 layers, 8 attention heads, feed-forward dimension 2,048, pre-norm, ReLU.

- **Input tokens**: at most 69 — 1 summary, 1 global state, 4 hand cards, 1 next card, up to 40 units, 8 known opponent cards, 4 recent opponent cards, 6 towers and 4 spells in flight. Each token is a 256-dimensional vector composed of an identifier embedding, a projection of static attributes, and position and state features.
- **Static attributes**: `rl/data/static.npz` provides 41 attributes for each unit and 56 for each card, including hitpoints, damage, range, speed and target types, generated from the card data tables. After the tables are updated, the model can process new cards without retraining.
- **Position encoding**: attention uses two-dimensional rotary position embeddings (RoPE) based on arena coordinates, with 6 wavelengths from 1.5 to 48 tiles for each of x and y.
- **Outputs**
  - Wait versus play is produced by `wait_head`; the hand card is selected by the dot product of the summary vector and each hand vector.
  - The placement score is the sum of two parts: per-tile scores generated from the global vector, and a spatial branch that maps unit vectors onto the 18×32 grid and applies 4 dilated convolution layers.
  - Each ability button has one binary output.
  - The position value ranges from −1 to +1. A privileged branch (`priv`), used only during training, can access the opponent's hand, Elixir and card order; the policy outputs do not use it.
- **Inference**: training data are collected with a half-precision copy. In live play the main model runs on the CPU and the value network on the GPU.

## 7. Training

### 7.1 Stages

![The four training stages: imitation learning, search distillation, self-play and specialised training](img/training.svg)

1. **Imitation learning** (from 14 December): 252,000 expert replays from the Hugging Face dataset `VanguardX101/IL_Replay` were replayed in the engine, producing about 101 million samples, of which 36.49 million were selected for training (`full_bc`, 3 epochs). The model was retrained after adding Evolution and spell data (`full_evo`).
2. **Search distillation** (15 to 22 December): actions improved by forward search served as supervision targets. The best result, `distill_r3`, used 1,997 matches and 54,000 samples. Across all configurations the method won 55%–61% against `full_bc` and was then discontinued.
3. **Self-play reinforcement learning** (from 23 December): starting from `distill_r3`, 20 iterations raised the win rate against `full_bc` to 78.5%. Eight generations followed; see [section 13](#13-version-history).
4. **Specialised training my1** (from 20:11 on 26 December, ongoing): starting from ppo8. Of the matches that begin at the opening, 80% use the actual decks and card levels of the three accounts, and opponent decks are taken from real matches.

By 10:00 on 27 December, nine training runs had completed about 2.42 million player-matches (both sides of self-play counted separately) and about 770 million decisions.

### 7.2 One iteration

- Eight environment processes run 320 matches each, 2,560 in parallel. Each iteration advances every match by 96 decision periods (48 s of game time), about 34 hours of play in total, and takes about 100 seconds.
- Observations reside in shared memory and the main process computes actions in batches on the GPU. Data collection and training on the previous iteration's data run concurrently, alternating between two buffers.
- `it_XXXXX.pt` is saved every 10 iterations. `last.pt` contains the optimiser state for resuming.

### 7.3 PPO parameters

Current parameters of my1:

| Parameter | Value | Notes |
|---|---|---|
| Reward | Win +1, loss −1, draw 0; 0.05 per crown of difference; 0.1 per unit of change in the difference of summed remaining tower hitpoints ratios | Intermediate rewards keep the model playing in losing positions |
| Discount factor γ | 0.9995 (per 0.5 s) | Optimises the result of the whole match |
| GAE λ | Card plays 0.8, abilities 0.97, value target 0.95 | 0.8 reduces variance; ability gains arrive more than ten seconds later and need a larger value |
| Clipping | 0.2 | Limits the change of probabilities in one update |
| Passes and batch size | 1 pass, 4,096 per batch, gradient clipping 0.5 | Each batch is used once, which improves stability |
| Learning rate | Initially 3e-5, adjusted automatically between 5e-6 and 6e-5: divided by 1.25 when KL exceeds 1.4 times the target, multiplied by 1.1 when below 0.7 times; target 0.004 | Keeps the update size stable |
| Learning rate of new layers | 3 times; layers related to observation v2 and endgame features start at 30 times, halved every 25 iterations down to 3 times | Speeds up zero-initialised layers |
| Policy constraint | KL coefficient to a reference model: action 0.02, placement 0.004; the reference is refreshed every 30 iterations with the current averaged weights mixed with 10% `distill_r3` | Stabilises training and retains human play patterns |
| Entropy bonus | Action 0.002, placement 0.0005 | Maintains exploration |
| Weight averaging | 0.999 | Evaluation, live play and training opponents all use averaged weights |
| Optimiser | AdamW (0.9 / 0.99), weight decay 1e-4, bfloat16 | |
| High-confidence wait samples | 20% of samples with wait probability above 97% are kept and weighted 5 times | Reduces redundant samples |

### 7.4 Training opponents

- Matches starting at the opening: 40% are self-play; the remainder is split 3:1 between mixed opponents and earlier versions. Half of the earlier versions come from the 20 most recent snapshots and half from fixed early models (ppo1, ppo4 to ppo7 and others).
- Matches starting from real positions: 25% are self-play; in the remainder, a mixed opponent or an earlier version takes over for the original opponent.
- A mixed opponent combines the human behaviour model and a reinforcement-learning model. The proportion depends on the level difference between the players (`Skill` in `rl/mixed.py`) and is calibrated on 919 real matches: opponents of equal level play better, opponents of higher level play worse.
- Specialised training uses actual card levels. In the other matches, mixed opponents are 0, 1 or 2 levels above the agent in the proportion 4:3:2.
- The mixed opponent changes every 3 iterations; the log field `yk` records which one is active. my1 uses three: `foe_big_1226b` combined with ppo6 iteration 150, `foe_big2` combined with ppo7 iteration 150, and `hum_tv`, trained on TV Royale replays. ppo8 and the first 462 iterations of my1 used only the first; all three rotate from iteration 463.

### 7.5 Start positions

- 20% of new matches start from a moment of a real match (`rl/real_start.py`). The library holds 40,471 moments from 1,665 matches: 30% are from the last half minute of matches that lasted the full 5 minutes; of the others, 40% lie 4 to 10 seconds before the agent lost a large amount of hitpoints.
- The remaining matches start at the opening. In my1, 80% use the 4 live decks; other decks come from DeckShop popular decks (35%), November replays (35%), TV Royale (18%) and the user's earlier decks (12%), and in a quarter of them 1 to 3 cards are replaced at random.
- Cards with which the model wins clearly less often than human players are sampled more frequently (`Hard`, `rl/data/real_weak.json`).

### 7.6 Monitoring

Use `python rl/curve.py my1 5` or `build/obs/status.py`. Normal ranges:

| Metric | Meaning | Normal range |
|---|---|---|
| `ev` | Explained variance of the value network | At least 0.94 |
| `void` | Matches discarded because of engine errors | 0 |
| `kl` | Policy difference before and after an iteration | About 0.004 |
| Time per iteration | | 1 to 2 minutes |

A sudden drop of `ev` to negative values is usually caused by abnormal input values; `build/obs/real_range.py` checks the range of every input.

### 7.7 Overcoming plateaus

Longer training and averaging several checkpoints brought no improvement. Effective measures were enlarging the network (`rl/grow.py`, which leaves the outputs unchanged at the moment of expansion), adding input features for visible information (observation v2), and making training opponents and start positions more similar to real matches.

## 8. Model files

| File | Parameters | Purpose | Training |
|---|---|---|---|
| `rl/models/my1_00400.pt` | 15.11 M | Live main model | Averaged weights of my1 iteration 400 |
| `rl/models/critic_c1.pt` | 6.69 M | Value network used in search; estimates the outcome against human players | `rl/critic.py`: trained on match results between the system's models and the human behaviour model |
| `rl/models/tiny96_p4.pt` | 0.56 M | Lightweight policy network representing the agent in search | `rl/tiny2.py`: distilled from ppo4 iteration 300 |
| `rl/models/foe96_<date>.pt` | 0.56 M | Lightweight policy network representing the opponent in search | `rl/foe_daily.py`: retrained daily at 06:30 with new matches, replaced when the error falls by at least 0.002 |
| `rl/runs/hum/foe_big_1226b.pt` | 2.93 M | Human behaviour model for training and evaluation opponents | `rl/foe_fit.py`: 310,000 human decision samples |

The human behaviour dataset `rl/data/foe_rows` contains 2,148 matches (765 of them CN) and 310,000 samples, including 61,000 card plays and 2,584 ability uses.

## 9. Real-time search

### 9.1 Procedure

![Two-stage forward search: 14 candidate actions are reduced to 5, and the action with the highest average value is executed](img/search.svg)

Implemented in `rl/live_search.py`:

1. The main model proposes up to 14 candidate actions: waiting, several placements for different hand cards, and playing the same card after 1.5 seconds.
2. `rl/rebuild.py` rebuilds the position in the engine from visible information. The opponent's hand is sampled from the deck library: a deck containing all known cards is drawn by weight, and the current hand is inferred from the order of play.
3. First stage: every candidate is combined with 2 sampled hands and simulated for 12 seconds, with both sides played by lightweight policy networks. Five candidates remain.
4. Second stage: more hands are sampled (4 more in real time; up to 12 more, 14 in total, when precomputed) and the simulation runs for 18 seconds. The value network evaluates the position at seconds 9, 15 and 18, and the results are averaged.
5. The candidate with the highest average value is selected. It replaces the first choice of the policy network only if its value is higher by more than 0.002.

Further rules:

- In search, the opponent is represented half by the human behaviour model and half by the system's own lightweight policy network.
- No search takes place when the policy network assigns at least 97% to waiting. Four comparison experiments showed that removing this limit lowers the win rate.
- Abilities are evaluated separately: 8 hands are sampled first; if the value improves by at least 0.04, 16 more are added, and the ability is used if the combined improvement is at least 0.08.
- In simulation, the model with search wins 87.5% against the same model without search.

A decision from a live match (27 December, Global ladder):

![Example decision: search moves the Firecracker back by 3 tiles, raising the value from 0.323 to 0.450](img/decision.svg)

### 9.2 Precomputed search

Implemented in `rl/ponder.py`. After each decision, the system advances the position by 0.5 seconds in the background and searches that future position. If the opponent has not played a new card by the next decision and the hand matches the prediction, the result is used directly, which takes about 1 ms.

Statistics for 27 December, 04:00 to 09:00: 88% of 33,071 decisions used precomputed results, and 80% of 2,352 card plays; search changed the hand card, timing or placement in 73% of card plays.

Median time of one background search: 28 ms data preparation, 50 ms position rebuild, 200 ms simulation, 47 ms value evaluation.

### 9.3 Deployment latency

The median time from tap to deployment is 21–24 steps (1.05–1.2 s) on Global and 26–30 steps (1.3–1.5 s) on CN and consists mainly of the game's network confirmation. Each additional step lowers the win rate by about 1.2 percentage points (measured on 24 December). When the frame rate falls to little more than ten frames per second, taps may be lost; `play_rl.py` then increases the interval between the two taps, and `fps_guard` suspends background tasks.

### 9.4 Search parameters

Stored in `live/player.json`; changes take effect from the next match.

| Parameter | Current value | Meaning |
|---|---|---|
| `--gate-t` | 0.3 | Temperature of the wait-versus-play decision; smaller values concentrate on high-probability actions |
| `--search` | all | Compares whether to play, which card, and where |
| `--s-k` / `--s-dl` | 14 / 3 | Number of candidates; adds candidates delayed by 3 decision periods (1.5 s) |
| `--tiny` / `--s-opp` / `--s-tsim` | tiny96_p4 / foe96_1227 / −0.75 | Lightweight policy networks of agent and opponent; opponent temperature 0.75, the negative sign meaning sampling |
| `--s-w` / `--s-sh` | 2 / 5:4 | 2 sampled hands in the first stage; 5 candidates remain and receive 4 more each |
| `--s-d2` / `--s-marks` | 36 / 18/30 | The second stage simulates 36 decision periods (18 s), with additional evaluations at periods 18 and 30 |
| `--s-leaf` / `--s-vnet` / `--s-vnet2` | big / critic_c1@2 / main | Uses the large value network: critic_c1 when the opponent is the human behaviour model, otherwise the value output of the main model |
| `--s-ways` | t.3-h~.75/t.3-t.3 | Configuration of the two opponent types |
| `--s-pre` | 3:0.8 | Before simulation, adds cards the opponent may have played in the last 3 periods that have not landed yet |
| `--s-ab` | 8:0.04:16:0.08 | Sample counts and thresholds for ability evaluation |
| `--s-th` / `--ponder` | 12 / threads=8,early=10 | Threads; cards affordable within 10 steps are searched and tapped early and queued by the game |
| `--tap-ways` | raw8/25x2 | Press duration 8 ms, 25 ms between taps, repeated twice in case a tap is lost |
| `--end-rule` | 5880:0.1 | In the last 6 seconds, direct-damage spells that still land in time target the enemy tower with the fewest hitpoints |

## 10. Evaluation and deployment

| Evaluation | Program | Content |
|---|---|---|
| Direct play | `rl/arena.py` | Two models play with the same decks, one match on each side |
| Real-match simulation | `live/analysis/real_exam.py` | Decks and levels of 841 real matches against the calibrated human behaviour model |
| Real positions | `live/analysis/real_pos.py` | Starts from moments of real matches |
| Live decks | `live/analysis/mine_exam.py` | Live and challenge decks of the three accounts against opponent decks from real matches |
| Challenge mode | `live/analysis/gc_exam.py` | Challenge decks |

- **Statistical error (95% confidence interval)**: ±5.7 percentage points for 300 matches, ±3.1 for 1,000, and about ±1.1 for 5,600 paired matches.
- **Automatic deployment** (`rl/promote.py --mine 700`): evaluation every 100 iterations with 700 matches per deck. When the result is near the threshold, another batch with a different random seed is added and the statistics are merged. A model is deployed if its average result is higher, the z value is at least 1.3, and the real-match simulation falls by no more than 1.5 percentage points.
- **Remote use**: a server can make the live model available to other computers; see [model server](model-server.md) for the strength tiers, encryption and binding.
- **Records**: `rl/runs/my1/promote.jsonl`. Iteration 400 improved on iteration 300 by 0.9 percentage points (standard error 0.5, 5,600 matches) and was deployed automatically at 09:05 on 27 December.

> [!NOTE]
> Evaluation opponents are calibrated on real matches. After a change of evaluation opponents or decks, results are not directly comparable with earlier ones.

## 11. Automation

| Scheduled task | Time | Function |
|---|---|---|
| `CR_ladder` / `CR_ladder_cn` | Continuous | Ladder play (Global / CN) |
| `CR_keep` | Every 10 minutes | Checks the ladder tasks and restarts them if stopped |
| `CR_auto_daily` / `CR_auto_daily_cn` | 02:00 / 08:10 | Daily tasks (two Global accounts / CN) |
| `CR_daily_tv` | 05:00 | Collects TV Royale replays |
| `CR_foe` | 06:30 | Retrains the opponent's lightweight policy network used in search |
| `CR_rl` / `CR_promote` | Continuous | Training / automatic evaluation and deployment |
| `CR_guard` | Continuous | Suspends background tasks when the frame rate drops or the user plays manually; monitors memory and GPU memory |

- Times are local system time (Pacific Time). Ladder play and training do not start with the system and are started with scripts.

- Programs are controlled by marker files; a stop request takes effect after the current match. Other scripts wait while the interface is operated manually.
- Training and experiments use the first 8 threads at low CPU and GPU priority with a GPU memory limit of 6.2 GB; the remaining resources are reserved for live play.

## 12. Data

| Data | Location | Size |
|---|---|---|
| Expert replays | `repos/hastylmao_Hasty-CR/data/il_replay`, `il_replay_1115` | 252,000 and 156,000 matches, all from before the release of the Barbarian King |
| TV Royale replays | `data/tv/payloads` | 515 matches, updated daily |
| Real matches | `live/logs/bridge17_*.jsonl`, `_frames.jsonl` | 2,781 logs since 13 December, 2,092 of them with a recorded result (as of 26 December) |
| Opponent decks | `rl/data/opp_seen.jsonl`, `opp_decks.json` | 2,665 matches, 1,555 decks |
| Deck library | `rl/data/decks.json`, `deckshop.json` | 10,869 decks from November replays, 848 from TV Royale, 35 user decks, 923 popular decks |
| Disk usage | | `rl/runs` 95 GB, `live/logs` 36 GB, replays 14 GB, `rl/data` 1.2 GB |

Replays, logs and training checkpoints are not public.

## 13. Version history

![Model versions: main changes and evaluation results](img/generations.svg)

| Version | Date | Initial model | Parameters | Main changes | Result |
|---|---|---|---|---|---|
| Imitation and distillation | 14 to 22 Dec | Random | 2.93 M | Imitation learning, search distillation | 55%–61% against `full_bc` |
| ppo1 | 23 Dec | distill_r3 | 2.93 M | Start of self-play | Iteration 20: 78.5% against `full_bc`; iteration 300: 52.9% against iteration 180, plateau |
| ppo2 | 23 Dec | ppo1 transferred to the new architecture | 6.69 M | `NetV2` | Transitional version |
| ppo3 | 24 Dec | ppo1 iteration 310 | 2.93 M | Human behaviour model as training opponent | 58%–60% in the evaluation used at the time, plateau |
| ppo4 | 24 Dec | ppo2 iteration 90 | 6.69 M | New architecture with the human behaviour model as opponent | 63.9% in the same evaluation (ppo1: 53.0%) |
| ppo5 | 25 Dec | Averaged weights of ppo4 | 6.69 M | Lower learning rate | 71% in the same evaluation, plateau after iteration 300 |
| ppo6 | 25 Dec | Expanded ppo5 | 15.10 M | 10 instead of 6 layers, doubled feed-forward dimension | 53% against ppo5 |
| ppo7 | 25 to 26 Dec | ppo6 iteration 150 | 15.10 M | Observation v2 | No significant difference from ppo6 |
| ppo8 | 26 Dec | ppo7 iteration 180 | 15.10 M | Mixed opponents calibrated on real matches; 40% of matches start from real positions | Iteration 50: +2.7 ±1.9 percentage points over ppo6; plateau at iteration 200 |
| my1 | From 26 Dec | ppo8 iteration 204 | 15.11 M | Specialised training with the live decks | Iteration 300: +1.2 percentage points over ppo8; iteration 400: another +0.9 |

The evaluation was recalibrated on 26 December; absolute values before and after that date are not directly comparable.

## 14. Selected code

The following excerpts are taken from the training and search programs. Variable names and omitted parts have been tidied up.

### 14.1 Advantage estimation

Card plays, abilities and value targets use different values of λ. Steps at which no decision is possible, for example because of insufficient Elixir, have no value of their own; their reward is added to the previous decision step.

```python
def gae(batch):
    potential = own_tower_hp - opp_tower_hp                      # tower hitpoint difference
    reward = batch.reward + 0.1 * (next_potential - potential)
    for t in reversed(range(T)):
        alive, active = ~done[:, t], learnable[:, t]
        target = reward[:, t] + gamma * alive * next_value
        delta = torch.where(active, target - value[:, t], 0.0)
        adv_card = gamma * 0.80 * alive * adv_card + delta       # card plays
        adv_skill = gamma * 0.97 * alive * adv_skill + delta     # abilities pay off more than ten seconds later
        adv_value = gamma * 0.95 * alive * adv_value + delta     # value target
        next_value = torch.where(active, value[:, t], target)
        advantage[:, t] = torch.where(is_skill[:, t], adv_skill, adv_card)
        value_target[:, t] = next_value + adv_value
    return advantage, value_target
```

### 14.2 PPO loss and policy constraint

The log-probability of a card play is the sum of the action part and the placement part. The reference policy mixes the current averaged weights with 10% of `distill_r3`.

```python
log_prob = action_logp.gather(1, action[:, None])[:, 0]
log_prob = log_prob.index_add(0, placed, tile_logp.gather(1, tile[placed][:, None])[:, 0])
ratio = (log_prob - old_log_prob).clamp(-10, 10).exp()
adv = (advantage - adv_mean) / adv_std
policy_loss = -(torch.min(ratio * adv, ratio.clamp(0.8, 1.2) * adv) * keep).sum() / keep.sum()
loss = policy_loss + value_coef * value_loss - 0.002 * action_entropy - 0.0005 * tile_entropy

ref_logp = torch.logaddexp(ref_logp + math.log(0.9), human_logp + math.log(0.1))
kl_action = (ref_logp.exp() * (ref_logp - action_logp)).sum(1)
loss = loss + 0.02 * kl_action.mean() + 0.004 * kl_tile.mean()
```

### 14.3 Two-dimensional rotary position embedding

The query and key vectors of the attention are rotated by the coordinates of the unit, so that the attention scores directly reflect relative positions.

```python
freq = [2 * math.pi / (1.5 * 2 ** j) for j in range(6)]          # wavelengths from 1.5 to 48 tiles
freq_x = torch.tensor(freq + [0.0] * 10)                         # 16 components per attention head
freq_y = torch.tensor([0.0] * 6 + freq + [0.0] * 4)

def rotate(q, x, y):
    angle = x[..., None] * freq_x + y[..., None] * freq_y
    a, b = q.chunk(2, -1)
    return torch.cat([a * angle.cos() - b * angle.sin(), a * angle.sin() + b * angle.cos()], -1)
```

### 14.4 Two-stage forward search (pseudocode)

```python
candidates = policy.candidates(obs, k=14)                        # wait, placements of every hand card, play 1.5 s later
hands = deck_library.sample(visible_cards, n=2)                  # sampled opponent hands
score = rollout(candidates, hands, seconds=12)                   # both sides played by lightweight policy networks
finalists = top_k(candidates, score, k=5)

hands += deck_library.sample(visible_cards, n=4)
score = mean(value_net(rollout(finalists, hands, seconds=s)) for s in (9, 15, 18))
best = argmax(score)
action = best if score[best] > score[policy_choice] + 0.002 else policy_choice
```

### 14.5 Decision on automatic deployment

```python
diffs = []
for seed in (iteration, 7000 + iteration):                       # add a batch with a new random seed if the result is close
    diffs.append(paired_exam(new, current, games=700, seed=seed))
    x = np.concatenate(diffs)
    mean, z = x.mean(), x.mean() / (x.std() / len(x) ** 0.5)
    if not 0.3 < z < 2:
        break
if mean > 0 and z >= 1.3 and real_match_exam(new, current) > -0.015:
    deploy(new)                                                  # used from the next match
```

## 15. Known limitations

- The opponent's hand is not visible and can only be inferred. The next previously unseen card of the opponent is predicted correctly in 24.5% of cases (23 December, 311 matches).
- The latency from tap to deployment exceeds 1 second and is mainly caused by the game's network confirmation.
- The human behaviour model rarely uses newly popular cards, so deck evaluations may be optimistic.
- Training is close to a plateau, gaining about 1 percentage point per 100 iterations. The next steps are a larger network and additional input features.
- Several distillation experiments failed to transfer the benefit of search into the policy network; live play depends on real-time search.
- Card data and decks must be re-checked after every season update; the next one is expected around 4 January.
