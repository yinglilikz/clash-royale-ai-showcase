[简体中文](README.md) | **English**

![Clash Royale AI](docs/en/img/banner.svg)

Clash Royale AI is a system that plays *Clash Royale* automatically. It supports the global version (Global) and the Chinese version (CN) of the game and works with any deck. The system reads the match state in real time, generates candidate actions with a policy network, evaluates them by forward search in a battle engine and executes the action with the highest value. Its playing strength improves continuously through self-play reinforcement learning.

| 15.11 M | 2,560 | 2.42 M | 0.5 s |
|:---:|:---:|:---:|:---:|
| Parameters of the main model | Parallel training matches | Player-matches trained | Decision period |

This repository describes the features, technical design, development process and experimental results of the project and includes excerpts of the core code. The complete source code is not public.

## Documents

| Document | Content |
|---|---|
| [Technical documentation](docs/en/technical.md) | System architecture, observation and action design, network, training, forward search, evaluation and deployment, core code excerpts |
| [Development log](docs/en/development-log.md) | Work, experimental data, rejected approaches and conclusions from 13 to 29 December 2026 |
| [Model server](docs/en/model-server.md) | Remote use of the model: strength tiers, access control, load tests |
| [How it works](docs/en/how-it-works.html) | Illustrated introduction for beginners; download and open in a browser |

## Screenshots

Taken on 26 and 27 December 2026. Player names are blurred.

| Global ladder | Global challenge, 12 wins and 0 losses | CN, rank 51 | CN, League 7, rating 2,335 |
|:---:|:---:|:---:|:---:|
| <img src="docs/shots/battle.jpg" width="200" alt="Ladder match on the global server"> | <img src="docs/shots/win12.jpg" width="200" alt="Challenge lobby on the global server, 12 wins and 0 losses"> | <img src="docs/shots/rank.jpg" width="200" alt="Leaderboard of the Chinese server, rating 2329, rank 51"> | <img src="docs/shots/lobby.jpg" width="200" alt="Lobby of the Chinese server, League 7, rating 2335"> |

## Features

| Feature | Description |
|---|---|
| Automatic play | Continuous ladder play and challenge modes on Global and CN, with both clients running in parallel |
| Any deck | The model works with any deck; decks can be evaluated and selected according to card levels |
| Forward search | Simulates candidate actions 12 to 18 seconds ahead and executes the one with the highest average value |
| Precomputed search | Upcoming positions are searched in advance; 80% of the card plays use precomputed results directly |
| Opponent prediction | The human behaviour model is trained on 310,000 human decisions; the opponent network used in search is updated daily |
| Continuous training | Self-play runs continuously; new models are deployed automatically after passing evaluation |
| Daily tasks | Collects rewards, upgrades cards, claims free shop items and completes daily tasks |
| Replay collection | Collects TV Royale replays every day for training opponents and deck analysis |
| Remote use | The model runs on a server, and the client reads the match and performs the taps; several strength tiers, for authorised users only |
| Match analysis | Win rate, deployment latency, reaction time, Elixir usage and the attack and defence performance of every card |
| Runtime protection | Monitors frame rate, memory and GPU memory and resumes interrupted tasks |

## Technology

| Category | Technology | Use |
|---|---|---|
| Deep learning | Python 3.12, PyTorch 2.11 (CUDA 12.8) | Policy network, value network and training program |
| Reinforcement learning | PPO, implemented in this project | Self-play training |
| Network | Transformer, two-dimensional rotary position embedding (RoPE), dilated convolution | Main model and value network |
| Battle engine | Rust, PyO3, AVX-512 | Training environment and forward search |
| State reading and touch input | C, Android NDK r27c | Device-side programs in the Android emulator |
| Screen recognition | NumPy, Pillow, template matching | Lobby, reward pages, shop and deck page |
| Model server | Python asyncio, WebSocket | Simultaneous matches, encrypted transfer, access control and reconnection |
| Data processing | NumPy, pyarrow | Replay conversion and sample generation |
| Scheduling | Windows Task Scheduler | Continuous play, training, evaluation and daily tasks |
| Runtime | Windows 11, MuMu emulator (Android 15) | Runs both clients at the same time |
| Hardware | i7-11800H, 32 GB RAM, RTX 3080 Laptop 16 GB | One computer for both training and live play |

## Decision pipeline

![Decision pipeline: read, encode, policy, search, act](docs/en/img/flow.svg)

The policy network proposes candidate actions, the battle engine simulates each of them, and the value network evaluates the resulting positions. Of 2,352 card plays recorded on 27 December 2026, search changed the card, timing or placement in 73%, and 80% used the result of the precomputed search directly.

![Decision example: search moves the Firecracker 3 tiles back and raises the value from 0.323 to 0.450](docs/en/img/decision.svg)

## Network

![Network: 69 input tokens, 10 Transformer layers, outputs for action, placement and position value](docs/en/img/network.svg)

Units on the field, hand cards, towers, cards played by the opponent and spells in flight each correspond to one input token. Hitpoints, damage, range, speed and other attributes come from data tables, so new cards can be handled as soon as they are added to the tables.

## Forward search

![Two-stage forward search: 14 candidate actions are reduced to 5, and the action with the highest average value is executed](docs/en/img/search.svg)

The search uses only information visible to the player. Opponent hands are sampled from a deck library and the order of the cards played, and the results are averaged over several samples. With search enabled, the model wins 87.5% against the same model without search.

## Training

![The four stages of training: imitation learning, search distillation, self-play, specialised training](docs/en/img/training.svg)

Training runs continuously, and the model is evaluated every 100 iterations. A new model that beats the current one by the required margin is deployed automatically.

![Model versions: main changes and evaluation results](docs/en/img/generations.svg)

## System structure

![System structure: match logs are used for training, and new models are deployed to live play after passing evaluation](docs/en/img/system.svg)

## Main work and results

| Work | Method | Result |
|---|---|---|
| Self-play training | PPO training with the same latency and information as in live play | 78.5% against the imitation model after 20 iterations, compared with 55%–61% for the earlier search distillation |
| Real-time forward search | Reconstructs the position from visible information, samples the opponent's hand several times and simulates the following play with lightweight policy networks | 87.5% against the same model without search (160 matches) |
| Precomputed search | Searches the next expected position in the background after every decision | Time from screen update to tap reduced from 130–170 ms to about 1 ms |
| Lower deployment latency | Writes directly to the touch device, shortens the interval between the two taps and taps early when the Elixir is about to suffice | CN: from 30.7 to 27.8 ticks; Global: from 24.3 to 20.4–22 ticks (50 ms each) |
| Tap reliability | Sends every tap twice | Plays that did not land: Global from 5.1% to 2.0%, CN from 4.3% to 1.0% |
| Comparing the engine with real matches | Reconstructs real matches frame by frame and compares the following changes | More than ten differences corrected; mismatches in unit hitpoints reduced from 47.8 to 16.1 per thousand |
| Faster search | Matrix operations of the policy network in AVX-512, memory reuse and batched stepping | Time per position and step reduced from 832 to 397 microseconds |
| Faster training environment | Environment stepping and observation building ported to Rust and compared bit by bit with Python over 56,000 steps | Time per iteration reduced from 30 to 21 seconds with identical results |
| Human behaviour model | 310,000 decisions extracted from 2,148 real matches | Used for training opponents, search opponents and evaluation opponents |
| Evaluation calibration | Uses the decks and levels of 841 real matches and adjusts opponents to human skill | Evaluation agrees better with real matches and serves as the basis for automatic deployment |
| Opponent Elixir estimation | Derived from the times at which cards and abilities are paid | Mean deviation reduced from 0.51 to 0.07 Elixir |
| Elixir usage | Search compares playing now, playing later and waiting | Elixir wasted at the maximum: 0.03–0.17 per minute, against 0.7–2.1 for opponents in the same matches (179 matches) |
| Model server | A separate process per match runs the live program; encrypted transfer; authorised users only | 384 decisions identical to the local program; median round trip of 24 ms with 20 simultaneous matches |
| Reaction speed | Self-play training includes the real latency | Median time until the next card lands after an enemy charging unit: 1.7 seconds, against 2.0 seconds in expert replays |

The process and complete data are described in the [development log](docs/en/development-log.md).

## Known limitations and plans

- The delay from tap to deployment exceeds 1 second, mainly because of the network confirmation of the game.
- The opponent's hand is hidden and can only be inferred from the deck library and the order of the cards played.
- Training is close to a plateau, with about 1 percentage point per 100 iterations. Plans include a larger network, more input features and updating the human behaviour model with new real matches.

## Third-party components

| Component | Use | Licence |
|---|---|---|
| [RoyaleSim](https://github.com/RoyaleGym/RoyaleSim) | Battle engine, modified in this project | MIT; parts ported from crforge are under Apache-2.0 |
| [Hasty-CR](https://github.com/hastylmao/Hasty-CR) | Initial network architecture and replay conversion tools | MIT |
| [IL_Replay](https://huggingface.co/datasets/VanguardX101/IL_Replay) | Dataset of 252,000 replays used for imitation learning | See the dataset page |

The name, cards and icons of *Clash Royale* belong to Supercell.
