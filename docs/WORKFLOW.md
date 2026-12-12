# NextFlow · Versioned processes and stop gates

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Module page](../README.md)

Proposed workflow. This repository contains documentation; it does not verify a running service, automation or production deployment.

![Versioned processes and stop gates](../assets/workflow.en.svg)

## Steps

1. Identify the process owner, exact definition revision, permitted trigger and scope; distinguish a planned definition from permission to execute.
2. Map permitted state transitions, dependencies, errors and human stop gates before any run.
3. Dry-run authorized examples against the exact revision without real side effects. Include denied authority and incomplete inputs.
4. For a real run, verify the trigger and each acting role. Pause where the current definition requires an exact human decision that has not been recorded.
5. Record the real outcome or the reason the process stopped. Resume only from an authorized state after checking the definition revision and last completed step.

## Stop condition

Do not advance when inputs, permissions or a required human decision are missing, stale or scoped to a different definition.

## Proposed acceptance checks

- A dry-run starts no real workflow.
- Missing approval holds the current state instead of skipping the gate.
- An invalid transition cannot be recorded as a successful step.

Reviewed source: [`main` README](https://github.com/human-centered-computing/nextflow/blob/f0ce9433ab4073db8e481c5b3d8b843f485a9e28/README.md) · [NextHumanAI](https://github.com/human-centered-computing/nexthumanai/tree/main/Modules/NextFlow).
