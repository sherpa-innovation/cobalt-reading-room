# Codebase map

Not written yet: the Knowledge Run distils the rest of this page from the code and the team. This page
currently holds only the `## Connections` section below, added because a change introduced a connection to
another repository of the Organization before the Knowledge Run produced the full map.

## Connections

### Provides

- `?` (interface): `reading_room.worklist` waiting-time functions (`waiting_time`, `is_overdue`) and
  per-priority target constants (`STAT_TARGET`, `URGENT_TARGET`, `ROUTINE_TARGET`), for the worklist-screen
  repository to compute and display, for each study `ordered()` returns, how long it has waited and whether
  it is overdue for its priority; paths: `src/reading_room/worklist.py` [cite: src/reading_room/worklist.py]
