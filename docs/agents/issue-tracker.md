# Issue tracker: Other (vault work records, hub #1903)

Specs, tickets and their attachments for this repo do not live in this repo. They live as markdown files in the
Obsidian vault on MINI-PC: `/home/ideacode/vault/작업기록/velog-assets/` (Obsidian 「06 작업기록」, synced to Mac). Work records are not source of truth,
so they stay out of the codebase. This repo keeps only source of truth: code, tests, `GLOSSARY.md`, `docs/adr/`, `HUMAN.md`.

## Conventions

- One feature per directory: `/home/ideacode/vault/작업기록/velog-assets/<hub>-<short-english-name>/`
- The spec is `/home/ideacode/vault/작업기록/velog-assets/<hub>-<short-english-name>/spec.md`
- Implementation issues are one file per ticket at `/home/ideacode/vault/작업기록/velog-assets/<hub>-<short-english-name>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first), never a single combined tickets file
- Attachments (screenshots, logs, review notes, raw evidence) go in the same folder
- Triage state is recorded as a `Status:` line near the top of each issue file (see `triage-labels.md` for the role strings)
- Comments and conversation history append to the bottom of the file under a `## Comments` heading

## When a skill says "publish to the issue tracker" (or says to write under `.scratch/<feature-slug>/`)

Write under `/home/ideacode/vault/작업기록/velog-assets/<hub>-<short-english-name>/` instead (create the folder). Do not create `.scratch/` or `docs/work/`
in this repo (both are in `.gitignore`), and do not `git add` specs or tickets.

## When a skill says "fetch the relevant ticket"

Read the file at the referenced path. The hub number finds the folder: `ls -d /home/ideacode/vault/작업기록/velog-assets/<hub>-*/`.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a file with one **child** file per ticket.

- **Map**: `/home/ideacode/vault/작업기록/velog-assets/<effort>/map.md` (the Notes / Decisions-so-far / Fog body).
- **Child ticket**: `/home/ideacode/vault/작업기록/velog-assets/<effort>/issues/NN-<slug>.md`, numbered from `01`, with the question in the body. A `Type:` line records the ticket type (`research`/`prototype`/`grilling`/`task`); a `Status:` line records `claimed`/`resolved`.
- **Blocking**: a `Blocked by: NN, NN` line near the top. A ticket is unblocked when every file it lists is `resolved`.
- **Frontier**: scan `/home/ideacode/vault/작업기록/velog-assets/<effort>/issues/` for files that are open, unblocked, and unclaimed; first by number wins.
- **Claim**: set `Status: claimed` and save before any work.
- **Resolve**: append the answer under an `## Answer` heading, set `Status: resolved`, then append a context pointer (gist + link) to the map's Decisions-so-far in `map.md`.

## Older records

Records that used to be committed here were moved (hub #1903): `.scratch/<x>/…` → `/home/ideacode/vault/작업기록/velog-assets/<x>/…`,
`docs/work/<id>/…` → `/home/ideacode/vault/작업기록/velog-assets/work-<id>/…`. List: `/home/ideacode/vault/작업기록/_목록.md`.
