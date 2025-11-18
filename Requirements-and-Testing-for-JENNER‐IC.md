# List of JENNER-iC prompts which should should produce excellent code responses:

This page is intended to capture our actual expectations (verging on requirements) for the LASER (-generic) AI known as JENNER-IC, as a set of prompts which need to "work", where "work" means produce "good answers". In the case of code, "good answers" are working code which fully exploit LASER documents.

Expected code responses will be (usually) measured by whether they run and produce good results, not by code inspection, except in a few specific cases.

## "Introduce me to LASER" (not code).

Example response: TBD.


## "Give me a working example of laser code. A hello world. Just to get me started."

## "Now that we've confirmed we can build and run a model quickly, introduce me to the laser model-building API."

### This looks good. Let's focus on model structure. Let's say I want an SIR model. No demographics. What components would I need for that?
### Sounds good. Let's put it all together in a single script. For the scenario, let's have 3 nodes (because 1 is boring) and a linear migration structure. We'd want infection to start in node 0 and move through nodes 1 and 2. Let's output data and visualize S,I, and R channels by node too see if we get a wave of some kind.
### That's great. Except that it looks like we only had an outbreak in node 1. We should probably have bigger populations since LASER is made for large scale light agents.

Notes: I had to comment out the call to initialize() -- it's not a member function, just use the constructor -- and now it runs fast with smooth I curve, but there is no migration from what I can tell. Just an infection in node 0. It is giving:

```model.network = G  # attach migration network```
instead of this
```model.patches.network = G  # attach migration network```

## "Give me a step-by-step guide to learning LASER (with code)"


# Points of Emphasis

- Different model types (SI, SIS, SIR, etc.)
- Demographics:
  - Age structrue
  - Births
  - Mortality
- All things spatial:
  - Scenario creation
  - Migration
  - Reporting
  - Visualization
