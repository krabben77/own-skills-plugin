# Design: handoff per gren

Senast ändrat: 2026-12-03 · Status: val godkända av Niclas 2026-12-03

## Syfte

Överlämning mellan sessioner (moln, lokalt, dev container) saknade fast plats
och fast mall. Målet: samma dokument på samma ställe, samma rubriker varje
gång, inläst automatiskt i nästa session.

## Källa

`claude-handoff` av Florian Koch, v1.0.0, MIT
(https://github.com/TheFlow0360/claude-handoff). Läst rad för rad, se
`KALLOR.md`. Idéer från katalogens beskrivningar av andra plugins (inte deras
kod): rubriken **Bortvalt** (Context Handoff).

## Niclas val (2026-12-03)

| Fråga | Val | Bortvalt |
|---|---|---|
| Plats | `docs/handoff/<gren>.md` i repot, committas | En `HANDOFF.md` i roten (konflikter mellan grenar); inne i `.git` som källan (försvinner i molnsessioner, syns inte på GitHub) |
| Hooks | Läses in vid start och påminner | Bara inläsning; ingen hook |
| Rubriker | Svenska | Engelska |

## Följder av valen

- Stämpeln `<!-- commit: <sha> -->` pekar på den commit dokumentet beskriver.
  Commits som bara rör `docs/handoff/` räknas inte, annars vore dokumentet
  alltid "gammalt" direkt efter att det committats.
- Dokumentet följer med till `main` vid merge och blir historik. Ingen
  städning (källans `prune` och workstreams togs inte med).
- Hookarna kräver bara `bash` och `git`. `jq` används om det finns.
