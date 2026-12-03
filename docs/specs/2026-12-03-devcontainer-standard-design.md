# Design: standard för dev containers

Senast ändrat: 2026-12-03 · Status: godkänd av Niclas 2026-12-03

## Syfte och varför

Niclas vill ha en enkel och stabil grundmall för dev containers som ger
samma miljö i varje projekt och som återanvänds i alla repon. Ett första
försök (Alpine-avbildning, klonat i volym) gick sönder. Webbåtkomst utöver
det vanliga sköts via molnet och GitHub vid behov.

## Mål

- En mall som startar i VS Code med "Reopen in Container" utan handpåläggning.
- Claude Code, git, GitHub CLI och Node finns direkt i containern.
- Inloggningen till Claude överlever omstart och ombyggnad av containern.
- En skill i `own-skills` lägger in mallen i ett repo när Niclas ber om det.

## Icke-mål

- Inga nätverksspärrar eller brandvägg (Anthropics referensmall, alternativ B).
- Ingen egen Dockerfile (alternativ C).
- Standarden för Claude Code-inställningar: nästa steg, egen design.
- Dokumentationsmallar, överlämningsskill och eventuellt plugin: senare.

## Anti-mål (misslyckande även om det tekniskt fungerar)

- Containern går sönder vid ombyggnad eller efter en uppdatering.
- Inloggning försvinner vid varje omstart.
- Mallen är så krånglig att Niclas inte kan förstå vad den gör.

## Begränsningar

- Windows 11, Docker Desktop 29.9 med WSL 2, VS Code med Dev Containers.
- Containern måste nå internet: Claude Code pratar med Anthropic, git med GitHub.
- **Hooken Protect main finns i Windows-kontots `~/.claude` och följer inte
  med in i containern.** Tills inställningsstandarden (nästa steg) löser
  det skyddar bara git-rutinen och grenskyddet på GitHub `main` där inne.

## Vägval

| | Sätt | Avvägning |
|---|---|---|
| **A (valt)** | Microsofts Ubuntu-avbildning + färdiga features, bara `devcontainer.json` | Minst att förstå, underhålls av Microsoft och Anthropic; mindre kontroll |
| B | Anthropics referensmall (Dockerfile + brandväggsskript) | Säker men spärrar som inte behövs, svårare att felsöka |
| C | Egen Dockerfile | Full kontroll, mest underhåll och mest att lära |

Niclas valde A 2026-12-03: passar "enkelt och stabilt".

## Hur (beslutat)

En fil, `.devcontainer/devcontainer.json`, i varje repo:

- Avbildning: `mcr.microsoft.com/devcontainers/base:ubuntu` (inte Alpine).
- Features: `node` (LTS), `github-cli`,
  `ghcr.io/anthropics/devcontainer-features/claude-code:1`.

## Claudes egna val (Niclas kan ändra)

- **Inloggning sparas i en gemensam volym** för alla projekt
  (`claude-config` → `/home/vscode/.claude`, med `CLAUDE_CONFIG_DIR` satt dit).
  Skäl: logga in en gång, samma miljö överallt. Samma sak för GitHub CLI
  (`gh-config` → `/home/vscode/.config/gh`).
- **Repot öppnas från Windows-mappen** ("Reopen in Container"), inte klonat
  i en volym. Skäl: enklast, filerna syns i Windows som vanligt. Nackdel:
  något långsammare filåtkomst, oviktigt för små repon.
- **Placering:** `skills/devcontainer-standard/SKILL.md` + mallen i
  `skills/devcontainer-standard/templates/devcontainer.json`.
- **Skillen** lägger bara in mallen när Niclas ber om det, visar filen,
  och följer git-rutinen (gren, commit, PR).

## Kvar åt byggaren

- Exakt versionslåsning av avbildning och features.
- Verifiering: bygg mallen i en testmapp med `devcontainer up`, kontrollera
  `claude --version`, `gh --version`, `node --version`, och att inloggningen
  finns kvar efter ombyggnad.
