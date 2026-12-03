---
name: handoff
description: This skill should be used when Niclas wants to hand over or pick up work on a branch, e.g. "handoff", "/handoff", "skriv överlämning", "spara läget", "vad var vi på", "fortsätt där vi slutade", or when a chunk of work on a branch is done, a plan has been executed, a session is about to end or the context is getting long. Writes and refreshes the branch's handoff document in docs/handoff/ from a fixed template, so every session reads and writes the same document in the same place.
argument-hint: '[fokus: vad som ska betonas eller utelämnas]'
---

# Handoff: ett dokument per gren, samma mall varje gång

Senast ändrat: 2026-12-03

Fångar det som inte går att läsa ut ur diffen, så att nästa session (moln,
lokalt eller i dev container) kan fortsätta direkt. Bygger på
`claude-handoff` av Florian Koch (MIT), se `KALLOR.md`. Design:
`docs/specs/2026-12-03-handoff-design.md` i det här pluginet.

## Var dokumentet ligger

`docs/handoff/<gren>.md` i repot, där `/` i grennamnet blir `__`
(`claude/fix-x` → `docs/handoff/claude__fix-x.md`). Filen committas och
pushas, så den finns kvar i alla appar och syns på GitHub. När grenen
mergas följer den med till `main` och blir historik. Ingen städning behövs.

Hooken `hooks/handoff-load` läser in dokumentet vid varje ny session på
grenen. Hooken `hooks/handoff-nudge` påminner efter ett svar när dokumentet
har blivit gammalt (högst en gång per läge).

## Argument

$ARGUMENTS

Text här är fokus: vad som ska betonas, fördjupas eller utelämnas. Den
ändrar aldrig plats, mall eller regeln att skriva över.

## Skriv inte på huvudgrenar

`main`, `master`, `dev`, `develop`, `trunk`, `release/*`, `hotfix/*` får
inget dokument. Står sessionen på en sådan: följ git-rutinen i
`own-skills:github-guide` (skapa `claude/<kort-namn>` först) eller säg till
Niclas och stoppa.

## Steg

1. **Committa koden först.** Finns ändringar som inte är committade: följ
   git-rutinen och committa dem innan dokumentet skrivs. Dokumentet ska
   beskriva en commit.
2. Ta fram sökvägen och stämpeln:
   ```bash
   branch=$(git rev-parse --abbrev-ref HEAD)
   note="$(git rev-parse --show-toplevel)/docs/handoff/${branch//\//__}.md"
   head=$(git rev-parse HEAD)
   mkdir -p "$(dirname "$note")"
   ```
3. Läs `templates/handoff.md` bredvid den här filen, och det befintliga
   dokumentet om det finns.
4. **Skriv över** `$note` utifrån grenens läge nu, som en PR-beskrivning.
   Ingen logg över vad som ändrats sedan sist.
   - Första raden exakt: `<!-- commit: <$head> -->`. Hookarna räknar
     ändringar efter den.
   - Alla rubriker i mallen, i samma ordning, inga nya. Saknas innehåll:
     skriv `Inget.`.
   - Kort: text och pekare (`fil:rad`), ingen inklistrad kod. Under ca 150
     rader.
   - Finns plan eller design (`docs/plans/`, `docs/specs/`): peka dit i
     **Karta**. Skriv inte av dem. Värdet är det som lärts under arbetet.
   - Aldrig hemligheter, nycklar eller lösenord. Filen hamnar på GitHub.
5. Committa bara dokumentet, med meddelandet `Handoff: <gren>`, och pusha
   enligt git-rutinen.
6. Säg till Niclas med en rad att dokumentet är sparat och att nästa session
   på grenen läser in det automatiskt.

## Ta upp arbetet (ny session)

Dokumentet läses in av hooken. Varnar hooken att det är gammalt: stäm av mot
`git log` och diffen sedan stämpeln innan du agerar, och kör handoff igen när
läget är klart. Börja med **Nästa steg**.

## Bra att veta

- `HANDOFF_SKIP=1` stänger av båda hookarna för en session.
- Byter du gren mitt i en session läses dokumentet inte om. Kör `/clear`
  eller starta en ny session.
- Hookarna behöver `bash` och `git` (finns i dev container-mallen). `jq`
  används om det finns, annars projektmappen.
