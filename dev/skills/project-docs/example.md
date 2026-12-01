# Project docs: worked example

One project at one moment, shown across all three files and labelled with the UFFEM steps. Show this to the user when they ask what the system looks like, or when their docs start to drift.

## The system in one loop

The three files form one loop. Here is one lap:

```
U  overview.txt    MISSION, OBJECTIVES, MEASUREMENTS, SYSTEM  <- what the system is and how it's scored
                        |
F  overview.txt    CURRENT BOTTLENECK: sparse markets (rural MAPE 12.4%)
                        |
F  todolist.txt    NOW: ☐ pooling across geography cuts rural MAPE   <- one testable hypothesis
                        |
E  telemetry.txt   2026-12-01:
                     EXPERIMENT: spatial pooling
                       Setup:    district -> region target encoding
                        |
M                      RESULT:   rural MAPE 12.4% -> 10.8%
                       VERDICT:  WIN
                       DECISION: CONTINUE
                       NEXT:     check P90 error         <- becomes the new NOW
                        |
   overview.txt    CURRENT BASELINE updated; bottleneck re-checked -> repeat
```

## overview.txt

```
PROJECT: UK Residential AVM

MISSION:
  Reliable automated valuations for UK homes, including sparse rural markets.

OBJECTIVES:
  1. Accuracy:    MAPE < 6%
  2. Robustness:  geographic holdout within 1pp of random split

CURRENT BASELINE:  (set 2026-11-20)
  Model:  LightGBM v2.4
  MAPE:   7.4%   rural 12.4%

CURRENT BOTTLENECK:
  Sparse markets. Evidence: rural MAPE 12.4% vs urban 7.2%.

CURRENT STRATEGY:
  Pool information across geography.

OUT OF SCOPE:
  Commercial property.

MEASUREMENTS:
  MAPE = mean_i( |pred_i - price_i| / price_i ) * 100, on holdout sales with price > 50k
  Holdout: sales from 2026-07-01 onward, plus districts E1, M14, LS6 left out of training

SYSTEM:
  sales -> dedupe -> geocode -> features -> model -> evaluate
  dedupe      src/clean.py      Land Registry price-paid extract (data/raw/)
  geocode     src/geocode.py    UPRN join; needs the address-base lookup table
  features    src/features.py   42 features; EPC records for floor area
  evaluate    src/evaluate.py   MAPE on the holdout in MEASUREMENTS
```

## telemetry.txt

```
PROJECT: UK Residential AVM

2026-12-01:
  EXPERIMENT: hierarchical spatial pooling
    Hypothesis: pooling district estimates up to region helps sparse markets.
    Setup:      LightGBM v2.4 + district -> region target encoding, same holdout
    RESULT:     MAPE 7.4% -> 7.1%, rural 12.4% -> 10.8%
    VERDICT:    WIN
    DECISION:   CONTINUE - promote to baseline after checking P90 error.
    NEXT:       P90 error of the pooled model on the geographic holdout.

  DECISION: drop pre-2015 sales
    They add 0.2pp MAPE (7.6% vs 7.4%). Supersedes 2026-11-20 "keep all years".

2026-11-20:
  FINDING: LightGBM v2.4 baseline
    RESULT:      MAPE 7.4%, rural 12.4%, urban 7.2%
    Bottleneck:  sparse markets; rural error is 1.7x urban.
```

## todolist.txt

```
NOW:
  ☐ P90 error of the pooled model on the geographic holdout @perf

HYPOTHESES:
  ☐ Learned spatial embeddings beat pooling in sparse markets @dev
    Expected gain: 0.5-1pp rural MAPE
  ☐ Filling missing floor area from EPC records cuts overall MAPE @perf
    Expected gain: 0.1-0.3pp MAPE

BACKLOG:
  ☐ Calibrate prediction intervals @innov

Archive:
  ✔ Hierarchical spatial pooling (WIN: rural MAPE 12.4% -> 10.8%) @done(26-12-01)
  ✔ LightGBM v2.4 baseline (MAPE 7.4%) @done(26-11-20)
```
