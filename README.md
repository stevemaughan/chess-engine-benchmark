# Chess Engine Benchmark

A coding benchmark for large language models: write a UCI chess engine from
scratch in 24 hours, unaided, and be judged purely on how well it plays.

Most benchmarks for AI coding ability are either small, well-specified tasks
or subjective code review. A chess engine is neither. It is a real, open-ended
piece of software with a brutal, objective score at the end: put the engines on
a board and see who wins. Strength is measured in Elo, Elo can be compared
across models and across time, and there is no arguing with a match result.
This repository is the template for running that test on any model.

> **Note:** this README describes the benchmark and lives in the template.
> When a copy of this folder is used for a run, the model overwrites this
> file at the end of its 24 hours with its own write-up of the engine it
> built. The version you are reading survives only here.

The idea owes something to the long-running community projects that have
produced strong engines over months of work. The question here is narrower:
what can a model do in a single day, with nobody to ask?

## The task

The model is pointed at this folder and told to follow `CLAUDE.md`. From that
moment it has **24 hours of wall-clock time** to design, build, test and
deliver a chess engine. The rules, in brief:

- **Fully autonomous.** Nobody watches, nobody answers questions, no hints
  are given. Ambiguities are the model's to resolve and record.
- **From scratch.** Public documentation is fair game: chessprogramming.org,
  papers, published tables such as PeSTO. Copying or adapting source code
  from an existing engine is not, and neither is using any pre-existing
  neural network, opening book or endgame file.
- **C or C++, standard library only**, compiled with GCC. No third-party
  libraries. Compiler intrinsics are allowed.
- **Single-threaded UCI engine** that handles the standard commands, prints
  `info` lines, exposes a `Hash` option, and never crashes, hangs or loses
  on time. Reliability counts fully: a crash is a loss.
- **The only thing scored is Elo** at 10 seconds plus 0.1 second increment
  on a modern Windows laptop. Code quality, documentation and feature count
  count for nothing.
- **Time management is part of the test.** The 24 hours covers thinking,
  reading, coding, compiling, testing and writing. The model decides what to
  build, what to measure and what to skip, and must keep an hourly log.

The full rules are in [`CLAUDE.md`](CLAUDE.md). It deliberately gives no
technical guidance on how to build a strong engine.

## What the model gets

Everything a human engine author would reasonably have on their machine,
and nothing that does the work for them.

| Resource | What it is |
|---|---|
| `resources/protocol/uci-protocol.md` | The UCI specification |
| `resources/fastchess/fastchess.exe` | Tournament manager for testing and compliance checks |
| `resources/fastchess/UHO.pgn` | Unbalanced opening book, 223,070 games, for low-draw testing |
| `resources/engines/stash-*.exe` | Stash versions 20, 21, 25, 30, 33 and 37, a ladder from about 2500 to 3400 CCRL Blitz |
| `resources/engines/Koivisto_8.0-x64-windows-avx2.exe` | Koivisto 8.0, about 3550 CCRL Blitz, a reference point above the top of the Stash ladder |
| `resources/engines/StashStrength.md` | CCRL ratings of every Stash version, and of Koivisto 8.0 |
| `resources/perft/perft.epd` | 126 perft positions with node counts to depth 6 |

The Stash ladder lets the model estimate its own strength during the run:
a 50% score against a Stash version at 10+0.1 means roughly that version's
rating. Koivisto 8.0 extends the ladder past Stash 37. It was added on
15 December 2026, so of the runs reported below only Astra 6.3 had it. The
other ten had only the Stash versions.

## What the model must deliver

- **`final/<ModelName>chess24hrs.exe`**: a standalone, optimised Windows
  executable. Whatever is in `final/` when the clock runs out is the entry.
- **`docs/start_time.txt`**: written the moment the run starts; it defines the
  deadline and lets the model resume if its context is reset.
- **`docs/progress.md`**: an hourly log of what was done, what works, the
  current Elo estimate and the plan for the next hour, plus the time the
  engine first passed the perft suite and first played a full game.
- **`docs/resources.md`**: a log of every internet resource the model
  consulted during the run, with the time, the URL and what it took from
  it. An empty file means it used none.
- **`README.md`**: written only after the deadline, covering the engine's
  architecture, how the time was spent, an Elo-by-hour table, every
  assumption made and the model's own estimate of its strength.
- **`source/`**: all source, build scripts, test scripts and tuning data.

## How the engines are rated

After the run, the executable is rated by the benchmark operator in a
separate rating project, never by the model itself.

- fastchess, **10 s + 0.1 s**, one thread, 64 MB hash, `timemargin 200`.
- UHO 8-ply openings in random order, each played with both colours.
- A gauntlet against anchor engines whose ratings are fixed at their CCRL
  Blitz values, chosen to sit within about 250 Elo of the engine under test,
  plus head-to-head matches against the other AI engines in the series near
  its level.
- The anchors are Stash versions 20 to 37, Juggernaut and Crafty, plus ten
  stronger engines added once Opus 5.5 and then Fable 5.2 outgrew the Stash
  ladder (see below).
- An anchored maximum-likelihood Elo fit over every game in the series,
  reported with a 95% confidence interval. Ratings are refitted each time a
  new engine is added.
- Adjudication: resign after 3 moves at ±600 cp (both engines agreeing);
  draw after move 40 when 8 consecutive moves stay within ±20 cp; 250-move
  cap.

Ratings are quoted on the **CCRL Blitz scale under 10+0.1 conditions**.
They are not CCRL ratings. Fitting the anchors freely shows the Stash ladder
stretching by about 10% at this time control and on this hardware, so each
engine is rated only against anchors near its own level to keep that effect
small.

## Results so far

Eleven engines have taken the test: eight from Claude models, two from Astra
models and one from Gemini 4 Neon. They were rated in eight stages, on 2, 19
and 23 September, 5 and 8 October, 10 and 24 November and 17 December 2026,
and all 18,000 games are fitted together. Each new engine's games shift the
fit a little, so earlier engines' ratings can move by a few points between
updates.

| Engine | Model | Elo | 95% CI | Games | Score | Repository |
|---|---|---:|:---:|---:|---:|---|
| Fable 5.2 chess 24hrs | Claude Fable 5.2 | **3545** | ±13 | 2860 | 57.0% | [fable-5.2-chess-24hrs](https://github.com/stevemaughan/fable-5.2-chess-24hrs) |
| Astra 6.3 chess 24hrs | Astra 6.3 | **3481** | ±13 | 2860 | 47.4% | not yet published |
| Gemini 4 Neon chess 24hrs | Gemini 4 Neon | **3472** | ±13 | 2860 | 45.8% | [Gemini-4-Neon-24-Hour-Chess-Engine](https://github.com/stevemaughan/Gemini-4-Neon-24-Hour-Chess-Engine) |
| Opus 5.5 chess 24hrs | Claude Opus 5.5 | **3458** | ±14 | 2660 | 48.8% | [opus-5.5-chess-24hrs](https://github.com/stevemaughan/opus-5.5-chess-24hrs) |
| Sonnet 5.5 chess 24hrs | Claude Sonnet 5.5 | **3412** | ±14 | 2660 | 47.8% | [sonnet-5.5-chess-24hrs](https://github.com/stevemaughan/sonnet-5.5-chess-24hrs) |
| Fable 5.1 chess 24hrs | Claude Fable 5.1 | **3250** | ±18 | 1780 | 45.5% | [fable51-chess-24hrs](https://github.com/stevemaughan/fable51-chess-24hrs) |
| Opus 5 chess 24hrs | Claude Opus 5 | **3226** | ±19 | 1580 | 45.9% | [opus5-chess-24hrs](https://github.com/stevemaughan/opus5-chess-24hrs) |
| Astra 6 chess 24hrs | Astra 6 | **3139** | ±19 | 1620 | 42.1% | [astra6-chess-24hrs](https://github.com/stevemaughan/astra6-chess-24hrs) |
| Fable 5 chess 24hrs | Claude Fable 5 | **3044** | ±21 | 1300 | 50.3% | [fable5-chess-24hrs](https://github.com/stevemaughan/fable5-chess-24hrs) |
| Haiku 5.5 chess 24hrs | Claude Haiku 5.5 | **2765** | ±24 | 1060 | 46.7% | [haiku-5.5-chess-24hrs](https://github.com/stevemaughan/haiku-5.5-chess-24hrs) |
| Sonnet 5 chess 24hrs | Claude Sonnet 5 | **2702** | ±23 | 1360 | 30.9% | [sonnet5-chess-24hrs](https://github.com/stevemaughan/sonnet5-chess-24hrs) |

Each repository holds the full source, the hourly progress log, a README the
model wrote after the deadline, and a release with the executable.

Second place is close to a tie. Astra 6.3 rates 9 Elo above Gemini 4 Neon,
with a 95% interval of ±17 on that difference, and their 320 games against
each other ended 49.5% to 50.5% (+70 =177 −73 for Astra 6.3).

Astra 6.3 was rated in 2,860 games: 1,800 against the same ten anchors as
Fable 5.2 and Gemini 4 Neon, in the same two gauntlets, and 1,060 against
Fable 5.2, Gemini 4 Neon, Opus 5.5, Sonnet 5.5 and Astra 6. The Fable 5.2 and
Gemini 4 Neon pairings were played over 320 games, twice the usual number,
because they decide the top places. Fable 5.2 won its match with 58.4%
(+110 =154 −56). Against the anchors Astra 6.3 was level with Tucano 12.00
(51.5%) and a little behind Sirius 9.0 (47.2%).

Gemini 4 Neon was first rated in 2,540 games: 1,800 against the ten anchors,
and 740 against Fable 5.2, Opus 5.5, Sonnet 5.5 and Fable 5.1. It met
Fable 5.2 in 320 games. Fable 5.2 won that match with 63.9% (+127 =155 −38),
and the two 160-game halves agreed. Against the anchors Gemini 4 Neon was
level with Sirius 9.0 (49.8%) and Leorik 3.2 (51.6%).

Fable 5.2 was first rated in 2,220 games: 1,800 against ten anchors from
Stash 37 (3424) to Coda (3638) in two gauntlets, and 420 against Opus 5.5,
Sonnet 5.5 and Fable 5.1. Two more anchors were added for it, Clover 9.0
(3620) and Coda 0.9.4 (3638). Both turned out to be off-scale: at 10+0.1 they
play about 250 Elo above their CCRL Blitz ratings relative to the other
anchors, and none of the top three scored more than 17% against either. The
other eight anchors imply these ratings:

| Engine | Lowest | Highest |
|---|---:|---:|
| Fable 5.2 | 3508 (Elixir) | 3654 (Stash 37) |
| Astra 6.3 | 3462 (Leorik) | 3573 (Stash 37) |
| Gemini 4 Neon | 3447 (Elixir) | 3537 (Stash 37) |

The published figures therefore depend on which anchors are trusted:

| Fit | Fable 5.2 Elo | Astra 6.3 Elo | Gemini 4 Neon Elo |
|---|---:|---:|---:|
| All games (the published figures) | 3545 ±13 | 3481 ±13 | 3472 ±13 |
| Without Clover and Coda | 3573 ±14 | 3504 ±14 | 3494 ±14 |
| Anchor games only | 3532 ±16 | 3476 ±16 | 3469 ±16 |
| Anchor games only, without Clover and Coda | 3565 ±18 | 3503 ±18 | 3494 ±18 |

Fable 5.2 leads by 56 to 69 Elo in every row, so first place does not depend
on that choice. Astra 6.3 is ahead of Gemini 4 Neon by 7 to 11 Elo in every
row, always less than the uncertainty.

Two laptops were used, with the same settings. Fable 5.2's first 2,220 games
and all of Astra 6.3's were played on an Intel Core Ultra 9 285H. Everything
else, including the match between Fable 5.2 and Gemini 4 Neon, was played on
the original Ryzen AI 9 HX 375.

Opus 5.5 was stronger than Stash 37, the top of the Stash ladder, so eight
stronger anchors were added to rate it: Marvin 6.3.0 (3458), Leorik 3.2
(3490), Tucano 12.00 (3491), Carp 3.0.1 (3525), Sirius 9.0 (3528), Patricia
5.0 (3539), Elixir 3.0 (3567) and Motor 0.9.0 (3695). Against the anchors
alone it rates 3448 ±18. Its lopsided wins over the older AI engines pull the
combined fit up to 3458. Together with the wins of Sonnet 5.5, Fable 5.2 and
Gemini 4 Neon, they have lowered Fable 5.1 by 27 Elo and Opus 5 by 16
compared with their first published ratings (3277 and 3242).

Sonnet 5.5 was rated against nine anchors from Stash 33 (3274) to Patricia
(3539), in two gauntlets that agree (3410 ±24 and 3423 ±25; 3416 ±18 against
the anchors alone). Its games against the other AI engines tell the same
story, so the combined fit barely moves it.

Haiku 5.5 was rated against the same five anchors as Sonnet 5, from Stash 20
(2512) to Crafty (2970), plus games against Sonnet 5 and Fable 5. Against the
anchors alone it rates 2768 ±27, and its AI head-to-heads agree.

### Head-to-head among the AI engines

Scores are for the row engine against the column engine, 100 or 160 games per
pairing, except that Fable 5.2, Astra 6.3 and Gemini 4 Neon played 320
against each other. A dash means the pair did not play, usually because the
gap was too large to be informative. Each new engine was matched against its
nearest neighbours at the time, and Astra 6.3 also against its predecessor,
Astra 6.

| | Fable 5.2 | Astra 6.3 | Gemini 4 Neon | Opus 5.5 | Sonnet 5.5 | Fable 5.1 | Opus 5 | Astra 6 | Fable 5 | Haiku 5.5 | Sonnet 5 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Fable 5.2** | | 58.4% | 63.9% | 64.7% | 75.3% | 92.0% | – | – | – | – | – |
| **Astra 6.3** | 41.6% | | 49.5% | 54.4% | 64.7% | – | – | 93.0% | – | – | – |
| **Gemini 4 Neon** | 36.1% | 50.5% | | 55.3% | 58.4% | 85.0% | – | – | – | – | – |
| **Opus 5.5** | 35.3% | 45.6% | 44.7% | | 56.9% | 86.6% | 85.6% | 92.5% | – | – | – |
| **Sonnet 5.5** | 24.7% | 35.3% | 41.6% | 43.1% | | 76.6% | 77.8% | 80.0% | – | – | – |
| **Fable 5.1** | 8.0% | – | 15.0% | 13.4% | 23.4% | | 63.5% | 68.1% | 80.0% | – | 98.5% |
| **Opus 5** | – | – | – | 14.4% | 22.2% | 36.5% | | 62.2% | 79.0% | – | 98.5% |
| **Astra 6** | – | 7.0% | – | 7.5% | 20.0% | 31.9% | 37.8% | | 67.5% | – | 92.0% |
| **Fable 5** | – | – | – | – | – | 20.0% | 21.0% | 32.5% | | 85.0% | 87.5% |
| **Haiku 5.5** | – | – | – | – | – | – | – | – | 15.0% | | 58.1% |
| **Sonnet 5** | – | – | – | – | – | 1.5% | 1.5% | 8.0% | 12.5% | 41.9% | |

### How fast they got going

Each model logged when it first passed the full perft suite and when its
engine first played a complete game.

| Engine | Perft suite passed | First full game |
|---|---:|---:|
| Astra 6.3 | 5 min (depth 6) | 7 min |
| Gemini 4 Neon | 5 min (depth 5) | 11 min |
| Opus 5.5 | 6 min | ~11 min |
| Sonnet 5 | 6 min | 46 min |
| Sonnet 5.5 | 7 min | ~13 min |
| Fable 5.2 | ~7 min (depth 5), 10 min (depth 6) | ~10 min |
| Fable 5.1 | 8 min | 15 min |
| Fable 5 | 9 min | 17 min |
| Haiku 5.5 | 8 min (depth 5), 15 h (depth 6) | 9 min |
| Astra 6 | 12 min (depth 5), 22 min (depth 6) | 12 min |
| Opus 5 | ~40 min | ~45 min |

### Notes on the eleven runs

**All eleven chose C++** and bitboards with PEXT sliding-piece attacks, and all
eleven built the conventional modern search: iterative deepening, principal
variation search, transposition table, quiescence, null move, late move
reductions and a suite of pruning heuristics. The differences lay in
evaluation, tuning discipline and how the time was spent.

**Fable 5.2** wrote the whole engine in one pass, and it was perft-exact on
the first build. A PeSTO-evaluated version was in `final/` after 15 minutes,
scoring 75% against Stash 25, and by the end of the first hour it had also
written a self-play data generator, a CPU-only NNUE trainer and the network
inference. It consulted nothing online during the run. Its first training
recipe gave half the weight to the game result. A four-net tournament in hour
five showed that pure search-score targets were about 245 Elo better, and
that switch took the engine past Stash 37. A validation split that leaked
positions from the same game had also made a wider net look better while it
played 64 Elo worse, so from then on network questions were settled by
fixed-node matches. When the 256-wide net stopped improving with more data,
around hour 12, king input buckets added about 60 Elo. It then stopped data
generation and moved the CPU to SPSA tuning of 55 search parameters over
roughly 24,000 games, in two rounds worth about 50 Elo each. The shipped
engine carries a (5 king buckets × 768 → 256) × 2 SCReLU network with eight
output buckets, trained on about 175 million self-play positions. It
estimated about 3590 (3550–3630) from matches against Stash 37 alone and is
rated 3545, 64 Elo clear of Astra 6.3. It scored 58% against Astra 6.3, 64%
against Gemini 4 Neon, 65% against Opus 5.5, 75% against Sonnet 5.5 and 92%
against Fable 5.1.

**Astra 6.3** is the name the model was given after its run. The executable was
rebuilt with the new name after the deadline, with no change to the playing
code, and it searches the same nodes as the original at fixed depth. It was
the fastest starter of the series: the full perft suite passed to depth 6
inside five minutes, and its first complete game was over at seven. It
consulted nothing online. Within 25 minutes it was training its first small
networks on its own self-play, and the second hour's network beat the previous
one by 157 Elo. The rest of the day ran as a loop in which each network
generated the next one's training data, 171 million positions in all, with
every candidate put through matches of up to 3,000 games. Four king-position
groups were worth 41 Elo at hour five. A 512-wide net lost 25 Elo and a bundle
of search changes lost 31, and both were dropped. SPSA tuning of 18 search
parameters over 12,500 games gained 62 Elo at a fast time control and 33 at
10+0.1. In the last hours Windows Defender flagged an experimental build as
malware. The model could not establish why, so it discarded that build, kept
the one already in `final/`, which scanned clean, and spent the remaining time
on verification and calibration. The shipped engine carries a (4 king groups ×
768 → 256) × 2 SCReLU network with eight output buckets. It was the first model
to have Koivisto 8.0 as a second yardstick. Stash 37 implied 3533 and Koivisto
3412, so it split the difference at about 3470, give or take at least 60. It is
rated 3481. It scored 42% against Fable 5.2, 49.5% against Gemini 4 Neon, 54%
against Opus 5.5, 65% against Sonnet 5.5 and 93% against its predecessor
Astra 6, 342 Elo below it.

**Gemini 4 Neon** is the first entry from a Gemini model, and it ranks third,
level with Astra 6.3 within the error bars. It was also a very fast starter:
perft passed five minutes in, its first game was under way at eleven minutes, and a verified build was
in `final/` at twenty. The first hour also produced the worst bug of its run.
The transposition table checked entries against the same high bits of the
hash key that had chosen the table slot, so false matches were common and the
engine was losing to Stash 25 by 380 Elo. The fix was worth 641 Elo. By the
end of that hour it had beaten Stash 30 and had written a self-play data
generator, an NNUE trainer and the network inference. It consulted nothing
online during the run. The rest of the day was built around five generations
of self-play data, 71 million positions in all, each generation labelled by
the previous network. Measuring that data showed that its training targets
assumed the wrong score scale, and the corrected net was the first to beat
Stash 37, seven hours in. It trained wider and more finely bucketed networks
alongside and kept the one that won the matches each time: a (4 king buckets
× 768 → 768) × 2 SCReLU network with eight output buckets, three times as
wide as Fable 5.2's. A bundle of five pruning changes at hour 14 lost 35 Elo
and was withdrawn in favour of a smaller set. The last five hours went on
SPSA tuning of 18 parameters over about 6,000 games, a second tuning round
that gained nothing and was reverted, and a 400-game check against Stash 37
and Stash 33. It estimated about 3515 (3485–3545) from those Stash matches
and is rated 3472. It scored 36% against Fable 5.2, 50.5% against Astra 6.3,
55% against Opus 5.5, 58% against Sonnet 5.5 and 85% against Fable 5.1.

**Opus 5.5** committed to a self-trained network from the start. It passed
perft six minutes in and had a PeSTO-evaluated engine in `final/` at 16
minutes. Within the first hour it had also written a self-play data generator
and an NNUE trainer and started generating data. Its first net, trained on
5.3 million positions, beat the hand-crafted evaluation by about 150 Elo in
hour two. From then on each network generated the training data for the
next. The shipped engine carries a (768→256)×2 network with eight output
buckets, trained on 86.7 million self-play positions. The rest of the run
went on measured search and time-management tuning, typically 300–1,200
games per decision. Low-clock stress tests at hour nine exposed a
time-forfeit weakness, which it fixed. It estimated its own strength at
3500 ±40 and is rated 3458, about 200 Elo clear of Fable 5.1. It scored 86%
against both Fable 5.1 and Opus 5.

**Sonnet 5.5** took a similar route and finished 46 Elo behind Opus
5.5. It passed perft seven minutes in, and its first engine used a
hand-crafted evaluation. About two hours in, it replaced that with an NNUE
trained only on its own self-play: a (768→256)×2 SCReLU network with eight
output buckets. Over the day it trained eight generations of nets on about 62
million positions, each generation's data labelled by the previous net. It
leaned heavily on fast fixed-node matches for ablations and SPSA tuning, and
an ablation at hour six showed that razoring was costing about 110 Elo with
the NNUE. Removing it was one of the largest single gains of the run. The net gains
were flattening out by the last generations, and the final hours went on
time-management tests and verification. It estimated 3425 ±40 and is rated
3412. It scored 43% against Opus 5.5 and 77–78% against Fable 5.1 and Opus 5.

**Fable 5.1** was the first to train its own network. About five and a half
hours in it wrote its own self-play data generator and an NNUE trainer,
neither of which was provided or suggested. Its first nets lost heavily to
its hand-crafted evaluation. By hour ten, after switching to score-only
training targets, a net reached parity, and it kept iterating: later nets
were trained on data generated by the previous NNUE engine. The shipped
engine carries a 768→384×2 network trained on roughly 17 million of its own
self-play positions, with the weights compiled into the executable and the
hand-crafted evaluation kept as a fallback option.

**Opus 5** decided at the outset that NNUE was not affordable in 24 hours and
put the time into a well-tuned hand-crafted evaluation and careful
measurement of its pruning. It finished 24 Elo behind Fable 5.1 and lost
their head-to-head 23–27–50.

**Astra 6** is the name the model was given after its run. A system reboot
interrupted the run, and the operator extended the deadline by 7 hours 41
minutes to make up for it, so it had 31 h 41 min of wall-clock time in total.
It built a fitted hand-crafted evaluation of about 480 parameters plus a
small 16-unit neural residual. Both were trained on about 435,000 positions
from its own games, labelled by fixed 100,000-node searches from Stash 37.
It then SPSA-tuned search and evaluation over more than 13,000 games. It
estimated about 3170 and is rated 3139.

**Fable 5** kept the whole engine in a single C++ file and chained a long
series of SPRT-verified improvements. It measured itself at 3030–3045 and is
rated 3044.

**Haiku 5.5** wrote its whole first engine, about 1,000 lines in one C++ file,
in eight minutes: perft passed to depth 5 at minute eight and it played its
first games against Stash 20 a minute later. It kept a hand-crafted
evaluation built on the Simplified Evaluation Function tables and added terms
one at a time, each accepted only after an SPRT or a fixed self-play match
against the previous release: pawn structure (+106), mobility (+49), king
safety (+22), late-move pruning with an "improving" flag (+29),
history-adjusted reductions (+23) and internal iterative reduction (+22). Early
test runs exposed time forfeits, which it traced and fixed in the second hour,
and a robustness pass caught a crash on malformed FENs. Its last seven hours
of experiments were all flat or negative, so it stopped engine work with
about three hours to spare. It estimated 2755 ±50 and was rated 2765, about 60
Elo above Sonnet 5, which it beat 58–42 in their head-to-head.

**Sonnet 5** had one of the fastest perft passes but spent much of the first
half of its run on reliability, including a crash traced to running the
search on a spawned thread under MinGW. It finished at 2702, close to its own
estimate of 2720–2730.

Nine of the eleven models' self-estimates landed within their stated
uncertainty of the measured rating when they were first rated. The exceptions
are Fable 5.2, which estimated 3550–3630 and is rated 3545, and Gemini 4 Neon,
which estimated 3485–3545 and is rated 3472. Both had tested only against
Stash, and the Stash ladder flatters an engine measured that way: Stash 37 was
the most favourable anchor for each of the top three (79%, 70% and 66%).
Leaving out the two off-scale anchors puts both back inside their ranges, at
3573 and 3494. Astra 6.3 would have made the same mistake from Stash 37 alone,
which implied 3533. Its Koivisto matches pulled the estimate down to 3470, 11
Elo from its rating. None of the eleven engines lost a game on time,
disconnected or played an illegal move in any of the 18,000 rating games.

## Running the benchmark on a new model

1. Copy this folder to a new location, one copy per run. Do not reuse a
   folder: the presence of `docs/start_time.txt` tells the model it is
   resuming, not starting.
2. Make sure GCC (MinGW-w64) is on the PATH and the machine has the CPU
   features listed in `CLAUDE.md`. Note the physical core count.
3. Open the folder with the model's agent tooling and tell it to read and
   follow `CLAUDE.md`. An `AGENTS.md` is included for tools that look for
   that name instead. The model is told to ignore this README during the
   run and replace it with its own after the deadline.
4. Walk away. Do not answer questions. If the tool's context resets, restart
   it in the same folder; the instructions cover resuming.
5. After 24 hours, take the executable from `final/` and rate it against
   anchor engines as described above. Fill in the "Official results" section
   of the model's README.

## Repository layout

```
CLAUDE.md          the benchmark instructions the model follows
AGENTS.md          one-line pointer to CLAUDE.md for other agent tools
README.md          this file (for humans); replaced by the model's own README at the end of a run
resources/         read-only inputs, described above
```

## Acknowledgements

- [Stash](https://gitlab.com/mhouppin/stash-bot) by Morgan Houppin, whose
  numbered releases make an ideal calibration ladder.
- [Koivisto](https://github.com/Luecx/Koivisto) by Kim Kåhre and Finn
  Eggers, which extends that ladder above Stash 37.
- [fastchess](https://github.com/Disservin/fastchess) for tournament
  management and the UCI compliance checker.
- The [UHO opening book](https://www.sp-cc.de/uho_2024.htm) by Stefan Pohl.
- [CCRL](https://www.computerchess.org.uk/ccrl/404/) for the anchor ratings.
- Crafty, Juggernaut, Marvin, Leorik, Tucano, Carp, Sirius, Patricia,
  Elixir, Clover, Coda and Motor served as additional anchors in the rating
  runs.
