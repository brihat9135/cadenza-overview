# Cadenza

[cadenza.cafe](https://cadenza.cafe) - interactive music theory and improvisation platform.

Solo-built. The code is private; this repo is an overview of the technical work.

## What it does

Example: Cadenza helps musicians practice chord progressions and improvisation with real-time interactive backing tracks generated from music-theory primitives. Users pick a key, mode, and progression style and get an interactive practice loop with chord changes, scale suggestions, and improvisation prompts.

<!-- Add 3–4 screenshots from the live site here:
![Home](./screenshots/home.png)
![Practice view](./screenshots/practice.png)
![Chord generator](./screenshots/generator.png)
-->

## Tech stack

- Next.js, TypeScript (strict mode)
- Approximately 35 routes
- Custom Web Audio engine with dual-scheduler architecture
- 5-layer AI-assisted chord progression generator
- Full iOS audio routing support
- End-to-end SEO infrastructure

## Architecture highlights

### Dual-scheduler Web Audio engine

Two independent lookahead loops share a single bar grid. One scheduler handles chord-level timing (longer lookahead, lower frequency); the other handles intra-bar events like swing and groove (tighter lookahead, higher frequency). They synchronize on the bar grid rather than competing for the same audio clock, which gives sub-10ms timing accuracy on chord changes without the dropouts you get from a single-loop scheduler.

### 5-layer chord progression pipeline

The AI-assisted progression generator combines five stages:

1. **Curated templates.** Hand-built progressions across modes, used as priors and as guard rails.
2. **LLM generation.** Conditional generation from style, mode, and section constraints.
3. **Music-theory refinement.** Voice-leading rules, modal interchange checks, cadence validation.
4. **8-dimensional scoring.** Each candidate is scored on tension contour, modal stability, voice-leading smoothness, harmonic surprise, cadential strength, motif use, length appropriateness, and stylistic fit.
5. **Final selection.** Top-k diversity sampling to avoid over-converging on a single shape.

The pipeline structure exists because pure LLM generation drifts away from idiomatic music theory and pure rule-based generation is rigid. Layering them gives both novelty and harmonic correctness.

## Status

Live at [cadenza.cafe](https://cadenza.cafe). Active development.
