# Standard för dev containers – plan för bygget

> **For agentic workers:** REQUIRED SUB-SKILL: Use own-skills:subagent-driven-development (recommended) or own-skills:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Mål:** En skill `devcontainer-standard` i `own-skills` med en färdig, testad `devcontainer.json` som läggs in i ett repo på begäran.

**Arkitektur:** En mallfil (ingen Dockerfile) som bygger på Microsofts Ubuntu-avbildning plus tre features. Två namngivna volymer håller Claude- och gh-inloggning kvar mellan ombyggnader. Skillen beskriver när och hur mallen läggs in.

**Teknik:** Dev Containers-specifikationen, devcontainer CLI 0.91, Docker Desktop (WSL 2).

**Design:** `docs/specs/2026-12-03-devcontainer-standard-design.md`

## Globala krav

- Avbildning: Ubuntu, aldrig Alpine.
- Ingen Dockerfile, ingen brandvägg, inga nätverksspärrar.
- Features: `node` (LTS), `github-cli`, `ghcr.io/anthropics/devcontainer-features/claude-code:1`.
- Volymer delas av alla projekt: `claude-config` → `/home/vscode/.claude`, `gh-config` → `/home/vscode/.config/gh`.
- `CLAUDE_CONFIG_DIR=/home/vscode/.claude`.
- Git-rutinen: arbete på `claude/devcontainer-standard`, commit-meddelanden på svenska, Niclas mergar.
- Skill-description på engelska (som `github-guide`), innehållet på svenska.

## Att granska särskilt

1. **Volymen ägs av root** när Docker skapar den. Användaren `vscode` måste kunna skriva i den, annars kan Claude inte spara inloggning. Testas i uppgift 1, steg 4.
2. **Repot har redan en `.devcontainer/`.** Skillen får inte skriva över den utan att fråga. Står i uppgift 2.
3. **Inloggningen ska finnas kvar efter ombyggnad.** Testas med en markörfil i uppgift 1, steg 5.
4. **Hooken Protect main finns inte i containern.** Skillen ska säga det rakt ut när mallen läggs in (uppgift 2).
5. **Radslut på Windows (CRLF)** får inte förstöra något. Mallen har inga skript, bara JSON, och kommandot står inline. Kontrolleras i uppgift 1 eftersom testmappen skapas från Windows.

---

### Uppgift 1: Mallen `devcontainer.json`

**Filer:**
- Skapa: `skills/devcontainer-standard/templates/devcontainer.json`
- Test: testmapp i scratchpad, `<scratch>/dc-test/.devcontainer/devcontainer.json` (kopia av mallen)

**Gränssnitt:**
- Producerar: mallfilen på exakt sökvägen ovan, som uppgift 2 hänvisar till.

- [ ] **Steg 1: Kör testet utan mall, se att det misslyckas**

Skapa tom testmapp `<scratch>/dc-test`. Kör: `devcontainer up --workspace-folder <scratch>/dc-test`
Väntat: FEL, ingen konfiguration hittas.

- [ ] **Steg 2: Skriv mallen**

Innehåll som ska finnas:
- `"name": "${localWorkspaceFolderBasename}"`
- `"image": "mcr.microsoft.com/devcontainers/base:ubuntu-24.04"`
- `"features"`: `ghcr.io/devcontainers/features/node:1` med `"version": "lts"`, `ghcr.io/devcontainers/features/github-cli:1`, `ghcr.io/anthropics/devcontainer-features/claude-code:1`
- `"mounts"`: `source=claude-config,target=/home/vscode/.claude,type=volume` och `source=gh-config,target=/home/vscode/.config/gh,type=volume`
- `"containerEnv": { "CLAUDE_CONFIG_DIR": "/home/vscode/.claude" }`
- `"remoteUser": "vscode"`
- `"postCreateCommand": "sudo chown -R vscode:vscode /home/vscode/.claude /home/vscode/.config"`
- Korta `//`-kommentarer på svenska som förklarar varje del (JSONC tillåts).

- [ ] **Steg 3: Kopiera mallen till testmappen och starta**

Kör: `devcontainer up --workspace-folder <scratch>/dc-test`
Väntat: `"outcome":"success"`.

- [ ] **Steg 4: Kontrollera verktyg och skrivrätt**

Kör: `devcontainer exec --workspace-folder <scratch>/dc-test bash -c 'claude --version && gh --version | head -1 && node --version && echo $CLAUDE_CONFIG_DIR && touch ~/.claude/markor ~/.config/gh/markor && whoami'`
Väntat: tre versionsrader, `/home/vscode/.claude`, inget "Permission denied", `vscode`.

- [ ] **Steg 5: Bygg om och kontrollera att volymen finns kvar**

Kör: `devcontainer up --workspace-folder <scratch>/dc-test --remove-existing-container`, sedan
`devcontainer exec --workspace-folder <scratch>/dc-test ls ~/.claude/markor ~/.config/gh/markor`
Väntat: båda filerna listas.

- [ ] **Steg 6: Städa testet**

Ta bort testcontainern (`docker rm -f` på containern med etiketten `devcontainer.local_folder=<scratch>/dc-test`) och markörfilerna. Volymerna `claude-config` och `gh-config` får ligga kvar, de är standardens egna.

- [ ] **Steg 7: Commit och push**

```bash
git add skills/devcontainer-standard/templates/devcontainer.json
git commit -m "Mall: devcontainer.json för standarden"
git push
```

### Uppgift 2: Skillen `devcontainer-standard`

**Filer:**
- Skapa: `skills/devcontainer-standard/SKILL.md`
- Ändra: `README.md` (strukturlistan + antal skills), `CHANGELOG.md` (ny version 0.4.0), `.claude-plugin/plugin.json` (version `0.4.0`, description nämner devcontainer-standard)

**Gränssnitt:**
- Använder: `templates/devcontainer.json` från uppgift 1.

- [ ] **Steg 1: Skriv `SKILL.md`**

Frontmatter: `name: devcontainer-standard`, description på engelska med utlösare: "lägg in dev container", "devcontainer", "sätt upp container för repot", "Reopen in Container", och när en dev container krånglar.
Innehåll på svenska, med `Senast ändrat: 2026-12-03`:
- Vad mallen ger (verktyg, volymer, varför Ubuntu och ingen brandvägg), med länk till designen.
- Steg: kontrollera git-rutinen (gren först) → finns `.devcontainer/` redan: visa den och fråga, skriv aldrig över → kopiera mallen till `.devcontainer/devcontainer.json` → visa filen → commit, push, PR.
- Första start för Niclas: "Reopen in Container" i VS Code, sedan en gång `claude` (logga in) och `gh auth login` i containerns terminal.
- Varning: hooken Protect main finns inte i containern förrän inställningsstandarden är klar.
- Felsökning: "Permission denied" i `~/.claude` → kör om `postCreateCommand`; ändrad mall → "Rebuild Container".

- [ ] **Steg 2: Verifiera skillen**

Kör: `claude plugin validate C:/Users/dev/own-skills-plugin`
Väntat: inga fel. Kontrollera också att sökvägen till mallen i `SKILL.md` finns.

- [ ] **Steg 3: Uppdatera README, CHANGELOG och plugin.json**

README: raden `devcontainer-standard/       eget: mall för dev containers` och "15 skills". CHANGELOG: `## 0.4.0 – 2026-12-03` med Tillagt.

- [ ] **Steg 4: Commit, push, PR**

```bash
git add skills/devcontainer-standard/SKILL.md README.md CHANGELOG.md .claude-plugin/plugin.json
git commit -m "Skill: devcontainer-standard, version 0.4.0"
git push
gh pr create --title "Standard för dev containers" --body "<sammanfattning på svenska>"
```

Testet i ett av Niclas riktiga repon är nästa steg efter merge, inte en del av den här planen.
