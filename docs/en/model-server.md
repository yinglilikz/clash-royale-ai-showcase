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

All three tiers use the same live model and differ in the amount of search. The client selects the tier at the start of a match.

| Tier | Target | Search | Measured strength |
|---|---|---|---|
| Max | Top 10 of the Chinese ranking | Same as live play; without a GPU, a small model evaluates the simulated positions | With a GPU: 91.9% [86.6, 95.2] against Daily (160 matches); without a GPU: the average gain per search is about 7% lower (641 positions, measured on 23 December); no direct matches against the version with a GPU |
| High | League 7 (Ultimate Champion) | About 60% of live play | Without a GPU: 45.5% [38.7, 52.4] against the version that first reached League 7 (200 matches) |
| Daily | Regular play for completing daily tasks | None | Reference |

All tests used the same list of decks, with the sides exchanged. Square brackets give 95% confidence intervals. In League 7 on the Chinese server, the live version reached a maximum rating of 2,335 and rank 51; the top 10 has not been reached. The Max tier follows every update of the live model.

In its last 100 matches before the promotion, the reference version for the High tier won 64% against human players. The High tier first used about 30% of the search and won 35.0% against it; with about 60%, it won 45.5% of the same 200 matches. On the Elo scale, this converts to about 60% against the same human opponents, so the High tier is expected to reach League 7. This has not been tested in ranked play.

## 3. Data protection and access control

- All data between the client and the server is encrypted in transit.
- The model server is available to authorised users only; access is managed by the administrator.
- The server checks incoming data and limits its rate, so a faulty connection does not affect other matches.
- Security tests were completed before release. A match running during the tests was not interrupted.

The implementation is not published.

## 4. Load tests

Recorded matches were replayed at real speed on the local computer (i7-11800H, limited to 8 threads, low priority, no GPU). The round-trip time is measured from sending a frame to receiving the decision, without the network.

| Tier | Engine | Simultaneous matches | Round trip (median / 90% / 99%, ms) | Above 100 ms | CPU in total | Memory per match |
|---|---|---|---|---|---|---|
| Max | AVX-512 | 8 | 2 / 21 / 158 | 3.5% | 2.45 cores | 0.55 GB |
| Max | AVX2 | 6 | 2 / 21 / 174 | 4.3% | 2.05 cores | 0.55 GB |
| High | AVX-512 | 10 | 2 / 40 / 172 | 4.7% | 2.42 cores | 0.54 GB |
| High | AVX2 | 10 | 2 / 50 / 168 | 4.8% | 2.27 cores | 0.53 GB |
| Daily | AVX-512 | 28 | 32 / 57 / 162 | 3.2% | 2.09 cores | 0.42 GB |
| Daily | AVX-512 | 32 | 26 / 36 / 72 | 0.1% | 1.82 cores | 0.42 GB |

Except for the measurement with 32 Daily matches, a ladder match was running on the same computer. Max and High search ahead between decisions, so their median is below that of Daily, which does not search.

With only 4 threads (2 physical cores) and the AVX2 engine, the round trips of a single match are: Max 3 / 248 / 571 ms (11.1% above 100 ms), High 2 / 29 / 259 ms (4.8%), Daily 25 / 29 / 33 ms (0%).

- With the CPU version of PyTorch in the model processes, the memory per match fell from 0.7 GB to 0.42 GB; 620 decisions were identical to those of the original version.
- The search engine is available in an AVX-512 and an AVX2 version. Both support all tiers, and the server selects the version according to the processor. For 864 observations, the probabilities, values, placements and actions of both are bit-identical, and the results and final positions of 576 complete simulations are byte-identical; the AVX2 version simulates about 5% more slowly.

## 5. Client

- The client is a separate package of 23 MB (compressed) with its own runtime. It contains neither the model nor the engine.
- The deck is recognised from the card art in screenshots; the results for 960 archived screenshots of both clients agree with those of the live program.
- On 29 December 2026, three ladder matches on Global were played with the package on a real emulator to verify the complete procedure:

| Test | Decisions | Round trip (median / 90%, ms) |
|---|---|---|
| First use | 377 | 17 / 66 |
| Network cut for 3 seconds: reconnected and continued the same match | 371 | 18 / 70 |
| Use after a change of game account | 451 | 17 / 76 |
