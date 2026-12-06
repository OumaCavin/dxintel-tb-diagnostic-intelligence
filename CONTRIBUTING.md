# Contributing to DxIntel

This repository holds the DxIntel proposal and the supporting technical, evidence and governance documentation for the DxBridge AI team at the ATF AI Challenge. It will later hold the warm-up application and the MVP, so the conventions below are written to survive that growth.

## Commit message format

Every commit uses the human-readable conventional format:

    type(scope): description

Allowed types are feat, fix, docs, test, refactor, perf, build, ci, chore and revert. The scope names the area touched, for example docs, proposal, evaluation or partner. The description is written in the imperative mood and states what changed, not what was attempted.

Examples that meet the bar:

    docs(proposal): add Stage 3 proposal for the DxIntel TB diagnostic system
    docs(evaluation): define pilot success thresholds and shadow mode protocol
    chore(repo): add citation metadata and contribution conventions

Commit bodies explain the reason behind a change when the reason is not obvious from the diff. A one-line body that adds context is welcome; a body that restates the diff is not.

## Commit identity

Commits are authored under the repository identity, which the team lead configures locally:

    git config user.name "OumaCavin"
    git config user.email "cavin.otieno012@gmail.com"

The author line on GitHub therefore reads OumaCavin, with Cavin Otieno Ouma as the accountable person behind it. Document ownership inside the files follows the authorship record in [AUTHORS.md](AUTHORS.md).

## Content rules

English is the only language used in code, comments, documentation and user-facing text.

Do not add references to proprietary assistants, internal agent tooling, or undeclared third-party model names to any tracked file. The repository describes the work of DxBridge AI and cites published sources; nothing else belongs in it.

Every numeric claim about Kenya's TB programme, the two target counties, or the performance of any model carries a source citation. Claims without a retrievable URL do not go in.

No patient-identifiable data, credentials, tokens or .env files are committed. De-identified or synthetic examples only, and only where they are needed to explain a schema.

## Branches and reviews

Branches are named feature/<area>-<short-description>, for example feature/evaluation-thresholds. Direct pushes to main are limited to documentation corrections that fix a citation or a typo; everything else goes through a pull request with one reviewer.

## Adding sources

New sources are added to [docs/references.md](docs/references.md) with the full URL, the publisher, the publication date and the date it was retrieved. Reference numbers in the proposal are stable once assigned.
