# Meta hub: owners it reads

Written 2026-12-02.

## Current reality
- `repository-mapping/owners.jsonl` registers `avadisabelle/avadisabelle`, Ava's owner hub, on branch `claude/ava-soul-observability-thcn42`.
- `mw-repomap hub .` reports that hub "not read": it reads the default branch, and Ava's hub is not on `main` yet.

## Next steps (local agent)
1. After Ava's branch reaches `main` (see `avadisabelle/avadisabelle/.miadi/NEXT.md` Q1), merge this branch and confirm `mw-repomap hub .` reads it with 0 errors.
2. When Mia's hub exists (`miadisabelle/miadisabelle/.miadi/NEXT.md`), register it here with one line in `owners.jsonl`.

## Questions, and who settles them
- Q1 (Guillaume): merge this branch.
