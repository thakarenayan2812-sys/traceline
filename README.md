# Traceline

**Indoor positioning that works with only a few anchors.**

GPS does not work well inside buildings. Traceline estimates where a person or object is from a few fixed radio anchors, even when signals are noisy, blocked or missing.

Built by a team of four for the VCA hackathon (Track 4, Technology for Social Cause).

## What is in this repo

| Part | What it is |
|---|---|
| Website (`index.html` and the other pages) | Product site with an interactive console preview |
| [`planner/`](planner/README.md) | Upload a floor plan, trace the walls, and find how few anchors cover it, allowing for crowded areas |
| [`demo/`](demo/README.md) | Dashboard that replays a tracked walk while you change noise, dropouts and crowding |

## Try it

You need Node 20+, Python 3 and `make`.

```bash
cd planner
make plan    # then open http://localhost:8080/planner/
```

```bash
cd demo
make demo    # then open http://localhost:8080/demo/
```

Run the tests with `make test` in either folder. There are 105 planner tests and 49 demo tests.

## Current status

This is a prototype. The demo runs on **simulated data** with a placeholder position predictor, so its numbers are not real-world results. The trained model and the full simulator are not in this repo.

## Tech stack

HTML, CSS and plain JavaScript, with no runtime dependencies in the planner or demo
