# Hydra

**Multi-model routing, panels, and evaluation stack** — built and operated
by [KetchupPancake](https://github.com/KetchupPancake) .

Hydra gets answers at top-model quality on the cheapest adequate (ideally
free) compute, by cross-checking many distinct models instead of trusting
one — and, in the same motion, treats the evaluations that requires as a
data asset in their own right.

> This is the public showcase for Hydra. The working system is private;
> what follows is what it is, how it works, and the principles it runs on.

## What it is

Hydra is not a router. It does not flatten models into interchangeable
endpoints or stateless calls. Each model keeps its own state, strengths,
and product features — the differences are the point. Hydra is the way to
use the full weight of one operator's compute in whatever shape a task
needs: a mega-swarm, a coder/reviewer pair, an expert panel.

The operator works the switchboard: Hydra is built for its operator, who
sits inside it like an old-timey telephone operator, plugging lanes and
models in and out by hand. The system's job is to make the whole board
visible and the plugging easy — never to route around him.

## How it works

- **The cross-check engine.** A multi-model engine that keeps getting
  smarter: abstention, independent grading, track-record-weighted votes,
  expert panels per field. No model reviews its own work — drafting and
  checking are always different models.
- **The data engine.** Running the swarm requires evaluations;
  evaluations produce the data — model, harness, provider, and failure
  performance — and that data is itself an asset. Evaluations are the
  hinge: verdicts are kept as standing evidence, and paper-born tests
  from a companion research pipeline run as evals here.
- **Routing as a discipline.** Routing the free models is the elaborate
  part: expiring labels, family mixing, rate budgets, re-ranking by
  independently checked outcomes. The paid subscriptions are simpler:
  pace, role, reason. Every crossing between the free roster and the
  paid/local side is noted and recorded — the line itself is information.

## Principles

- A disconnect or timeout is never a vote or a wrong answer.
- "Not sure" beats a confident bluff.
- Experts get one weighted vote and cite checked sources.
- Fail loudly — no silent fallback to another lane.
- Switches change only on the operator's word.

## Where it sits

Hydra is one node of a larger personal system: a local layer it runs
across, a source-of-truth index it consults, a creative hub, a research
pipeline that feeds it tests, and an overnight engine that spends free
compute where it justifies itself. The wider system is presented on
[KetchupPancake's GitHub](https://github.com/KetchupPancake).

## Status

In daily operation by its operator. The swarm's problem-attack patterns —
including one developed in-house, the Custom Swarm — are working assets,
maintained rather than redesigned. Good looks like: verified accuracy at
or above a single frontier model on sealed sets, the swarm beating its
best single member on real tasks at equal or lower cost, and an evidence
base that grows with every ordinary run.
