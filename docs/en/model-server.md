[简体中文](../模型服务器.md) | **English**

# Model server

Completed on 28 and 29 December 2026. The model server makes the model of this project available on other computers: the model, the battle engine and the search run on the server, while the client reads the match data and performs the taps. Related documents: [project home](../../README.en.md), [technical documentation](technical.md).

| [1 · Structure](#1-structure) | [2 · Strength tiers](#2-strength-tiers) | [3 · Data protection and access control](#3-data-protection-and-access-control) |
|:---|:---|:---|
| [4 · Load tests](#4-load-tests) | [5 · Client](#5-client) | |

## 1. Structure

![Structure of the model server: the user's computer reads the match and taps, the server calculates the actions](img/server.svg)

- **Calculation**: the server runs the live program directly, with a separate process for every match, and follows every update of the live model. In a decision-by-decision comparison on the same recorded match, 384 decisions were identical to those of the local program.
- **Transfer**: the client sends the match data frame by frame over a WebSocket connection. A frame has about 1.6 KB, or 110–130 bytes after streaming compression; one match sends about 2.2–2.5 KB per second.
- **Response**: only the card, its placement and the use of abilities, without probabilities or estimated win rates.
- **Reconnection**: if the network fails during a match, the server keeps the process of that match for a short time, and the client continues the same match after reconnecting.

## 2. Strength tiers

The client selects the tier at the start of a match. The tiers differ in the model and in the amount of search.

| Tier | Model | Search | Measured strength |
|---|---|---|---|
| Max | Live model | Same as live play, requires a GPU | 91.9% [86.6, 95.2] against Mid (160 matches) |
| High | Live model | About a quarter of live play | 80.0% [73.9, 85.0] against Mid (200 matches); 74.5% [68.0, 80.0] without a GPU (200 matches) |
| Mid | Live model | None | Reference |
| Low | Iteration 310 of the first self-play stage | None | Mid wins 72.7% [67.4, 77.4] against it (300 matches) |
| Easy | Imitation learning only | None | Mid wins 95.0% [91.9, 96.9] against it (300 matches) |

All tests used the same list of decks, with the sides exchanged. Square brackets give 95% confidence intervals.

## 3. Data protection and access control

- All data between the client and the server is encrypted in transit.
- The model server is available to authorised users only; access is managed by the administrator.
- The server checks incoming data and limits its rate, so a faulty connection does not affect other matches.
- Security tests were completed before release. A match running during the tests was not interrupted.

The implementation is not published.

## 4. Load tests

Recorded matches were replayed at real speed on the local computer (i7-11800H, limited to 8 threads, low priority, no GPU). The round-trip time is measured from sending a frame to receiving the decision, without the network.

| Tier | Simultaneous matches | Round trip (median / 90% / 99%, ms) | Above 100 ms | CPU in total |
|---|---|---|---|---|
| High | 20 | 24 / 76 / 125 | 2.7% | 2.55 cores |
| High | 24 | 27 / 79 / 154 | 5.5% | 3.01 cores |
| Mid | 32 | 26 / 36 / 72 | 0.1% | 1.82 cores |

- With the CPU version of PyTorch in the model processes, the memory per match fell from 0.7 GB to 0.42 GB; 620 decisions were identical to those of the original version.
- The search engine is available in an AVX-512 and an AVX2 version. Both reproduced the 686 decision records of the same recorded match exactly. The server selects the version according to the processor; the AVX2 version is used for Mid and the tiers below.

## 5. Client

- The client is a separate package of 23 MB (compressed) with its own runtime. It contains neither the model nor the engine.
- The deck is recognised from the card art in screenshots; the results for 960 archived screenshots of both clients agree with those of the live program.
- On 29 December 2026, three ladder matches on Global were played with the package on a real emulator to verify the complete procedure:

| Test | Decisions | Round trip (median / 90%, ms) |
|---|---|---|
| First use | 377 | 17 / 66 |
| Network cut for 3 seconds: reconnected and continued the same match | 371 | 18 / 70 |
| Use after a change of game account | 451 | 17 / 76 |
