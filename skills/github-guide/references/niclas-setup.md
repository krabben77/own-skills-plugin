# Niclas GitHub-setup och behov

Senast ändrat: 2026-12-01

Fylls på efterhand. Nya rader läggs överst i varje avsnitt, med datum.
Skriv bara hit efter Niclas ok.

## Konto och åtkomst

- GitHub-konto: `krabben77` (även organisationen `krabben77-Inc`).
- Anthropics GitHub-plugin i claude.ai: tillagd och ansluten (observerat 2026-11-27).
- Claude-appen på GitHub: når minst de repon `list_repos` visar (46 st 2026-11-27).
  Okänt om den har "alla repon" eller "valda repon".
- 2026-12-01: `gh` installerat och inloggat på Windows-datorn. Git-identitet satt globalt till `krabben77` med GitHubs anonyma adress (`57473467+krabben77@users.noreply.github.com`).
- 2026-12-01: GitHub-kontot är gratis; skydd för `main` (rulesets) kräver Pro för privata repon.

## Beslut

- 2026-12-01: Den fasta git-rutinen (se SKILL.md): Claude skapar gren, gör commit, push och PR; Niclas gör bara Merge på GitHub. Stoppet är hook-mallen Protect main i Claude Dashboard, installerad globalt. Rutinen står också i `~/.claude/CLAUDE.md`.
- 2026-12-01: Lokalt `gh` används nu (ersätter "valdes bort tills vidare" nedan).
- 2026-11-27: Nya repon skapas av Niclas på github.com/new (alternativ B).
  Lokalt `gh` och GitHubs eget MCP-plugin valdes bort tills vidare.
- 2026-11-27: Denna skill ligger i `own-skills-plugin`.

## Behov

- Automatisera allt han inte behöver kunna i förväg.
- Arbetar ofta från mobilen (claude.ai). Pluginkort syns inte där: svara i text.

## Hinderlogg

| Datum | Hinder | Orsak | Lösning |
|---|---|---|---|
| 2026-12-01 | Commit stoppades lokalt: "Author identity unknown" | Git saknade namn och e-post på datorn | Global identitet `krabben77` + anonym GitHub-adress |
| 2026-12-01 | GitHubs skydd för `main` gick inte att slå på | Kräver Pro för privata repon | Hook-mallen Protect main i stället |
| 2026-11-27 | Molnsession kunde inte skapa `test-repo` | `create_repository` spärrat i molnsessioner; `gh` bara för sökning | Skapa på github.com/new, sedan `add_repo` |
| 2026-11-27 | Anthropics GitHub-plugin kan inte skapa repon | Pluginet läser bara filer | Se ovan |
