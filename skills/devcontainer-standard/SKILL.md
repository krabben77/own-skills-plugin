---
name: devcontainer-standard
description: This skill should be used when Niclas wants a dev container in a repo, e.g. "lägg in dev container", "devcontainer", "sätt upp container för repot", "Reopen in Container", "standardcontainer", or when a dev container fails to start, loses its login or gives "Permission denied". Holds Niclas standard devcontainer.json (Ubuntu, Node, GitHub CLI, Claude Code, shared login volumes) and how to add it to a repo safely.
---

# Standard för dev containers

Senast ändrat: 2026-12-03

En enkel och stabil grundmall som ger samma miljö i varje projekt. Design och
vägval: `docs/specs/2026-12-03-devcontainer-standard-design.md` i det här
pluginet. Mallen: `templates/devcontainer.json` bredvid den här filen.

## Vad mallen ger

- Ubuntu 24.04 (Microsofts grundavbildning). Aldrig Alpine: den krånglar med
  Node och Claude Code.
- Node (LTS), GitHub CLI och Claude Code, som färdiga features.
- Två volymer som delas av alla projekt: `claude-config` (Claude-inloggning
  och inställningar) och `gh-config` (GitHub CLI). Logga in en gång, kvar
  efter ombyggnad.
- Ingen brandvägg och ingen Dockerfile, med flit: enkelt och stabilt.
  Containern når internet som vanligt. Claude ser bara projektmappen.

## Lägga in mallen i ett repo

Gör bara detta när Niclas ber om det. Skrivregeln gäller: beskriv, vänta på
ok, utför, rapportera.

1. Följ git-rutinen: står repot på `main`, skapa grenen `claude/<kort-namn>`
   i ett eget kommando först.
2. Finns `.devcontainer/` redan: visa vad som finns och fråga. Skriv aldrig
   över den.
3. Kopiera `templates/devcontainer.json` till `.devcontainer/devcontainer.json`
   i repot, oförändrad.
4. Visa filen för Niclas och förklara kort vad den gör.
5. Commit (svenska), push, PR. Niclas mergar.

## Första starten (Niclas gör)

1. Öppna repomappen i VS Code. Välj **Reopen in Container** (rutan nere till
   höger, eller kommandopaletten: "Dev Containers: Reopen in Container").
2. Första gången, i containerns terminal: kör `claude` och logga in, och kör
   `gh auth login`. Det behövs bara en gång för alla projekt.

## Viktigt

**Hooken Protect main finns inte i containern.** Den ligger i Windows-kontots
`~/.claude/settings.json`, som containern inte ser. Tills standarden för
inställningar är klar skyddas `main` där inne bara av git-rutinen och av
grenskyddet på GitHub. Säg det till Niclas när mallen läggs in.

## Felsökning

| Problem | Gör så här |
|---|---|
| "Permission denied" i `~/.claude` eller `~/.config/gh` | I containern: `sudo chown -R vscode:vscode /home/vscode/.claude /home/vscode/.config` |
| Mallen har ändrats men containern är gammal | Kommandopaletten: "Dev Containers: Rebuild Container" |
| Containern startar inte | Läs loggen (länken "show log" i VS Code). Kontrollera att Docker Desktop körs. Använd own-skills:systematic-debugging |
| Testa mallen utan VS Code | `devcontainer up --workspace-folder <mapp>` och `devcontainer exec --workspace-folder <mapp> bash -c '<kommando>'` |
