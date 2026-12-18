---
name: team-skills
description: Zet de CEDA-team-skills aan die bij deze repo horen. Vraagt het niveau (en bij een repository het type) en installeert de passende plugin uit ceda-skills, plus thema's naar keuze.
disable-model-invocation: true
allowed-tools: Bash(git rev-parse --show-toplevel) Bash(git remote get-url origin) Bash(claude plugin marketplace add cedanl/ceda-skills --scope project) Bash(claude plugin install * --scope project) Bash(claude plugin uninstall * --scope project) Read Write Edit
---

Zet de team-skills van CEDA aan voor de repo waarin je staat. Ze komen uit de marketplace `ceda-skills` (https://github.com/cedanl/ceda-skills): één plugin per niveau, zodat een repo alleen laadt wat er hoort, en thema's die je erbij zet. Werk stap voor stap en gebruik voor elke keuze `AskUserQuestion` met vaste opties.

1. **Ga naar de root van de repo.** Draai `git rev-parse --show-toplevel` en werk vanuit die map. Is het geen git-repo, meld dat en stop.
2. **Sla `cedanl/.github` over.** Eindigt `git remote get-url origin` op `cedanl/.github` of `cedanl/.github.git`, meld dan dat daar alle team-skills al als project-skills laden, en stop. Een plugin zou ze dubbel laden.
3. **Bepaal het niveau en het type.**
   - Bestaat `.ceda-os.json` en staat er een `niveau` in, gebruik dat (en `type`), meld het en vraag niets.
   - Staat er alleen een `type` in (oud formaat), dan is het niveau Repository.
   - Anders vraag je het niveau. Opties: Repository (één library, app of developer tool), Project (meerdere repo's, één doel), Samenwerking (met externe partners), CEDA (heel CEDA). Bij Repository vraag je ook het type. Opties: Library, App, Developer Tool.
4. **Kies de plugin bij het niveau:**

   | Niveau | Type | Plugin |
   |---|---|---|
   | Repository | Library | `library` |
   | Repository | App | `app` |
   | Repository | Developer Tool | `devtool` |
   | Project | | `project` |
   | Samenwerking | | `samenwerking` |
   | CEDA | | `ceda` |

5. **Kijk wat er al aan staat.** Lees `.claude/settings.json`, als die bestaat. Staat onder `enabledPlugins` al een van de zes plugins hierboven met `@ceda-skills`?
   - Is het dezelfde, meld dat en ga naar stap 7.
   - Is het een andere, vraag "Vervangen door `<plugin>`?" met opties Ja en Nee. Twee niveau-plugins naast elkaar laden dezelfde skills dubbel. Bij Nee stop je. Bij Ja draai je eerst `claude plugin uninstall <oude>@ceda-skills --scope project`.
6. **Zet de plugin aan**, met project-scope. Dat schrijft de marketplace en de plugin in `.claude/settings.json`, zodat collega's dezelfde skills krijgen.

   ```bash
   claude plugin marketplace add cedanl/ceda-skills --scope project
   claude plugin install <plugin>@ceda-skills --scope project
   ```

   Meld per commando of het slaagde, met de fout als het niet slaagde. Zeg niet dat de skills aan staan als een commando faalde.
7. **Bied thema's aan.** Toon deze tabel en vraag in gewone tekst welke de gebruiker erbij wil (geen is ook goed). Installeer elk gekozen thema met `claude plugin install <thema>@ceda-skills --scope project` en meld per thema of het slaagde.

   | Thema | Waarvoor |
   |---|---|
   | `cedapress` | Presentaties in Npuls/CEDA-huisstijl: HTML-deck en pptx |
   | `huisstijl` | Npuls-huisstijl buiten decks, schrijfwijzer, ontwerp van digitale producten |
   | `refactor` | Bestaande repo naar standaard: cookiecutter, vaste waarden, MkDocs naar Zensical |
   | `sdp` | SURF Data Platform: onboarding, Helm/Flux, beheer, secrets, GitLab CI |
   | `surf` | SURF-opslag: Object Store, SurfDrive, ETL naar MinIO |
   | `data` | Voorspellen en grafiekkeuze |
   | `design-thinking` | Brainstormen, sparren, inzichten, ideeën, trend- en concurrentieanalyse |
   | `hulpmiddelen` | Bondig schrijven in Cowork, uren in SAM, NotebookLM |

8. **Leg het niveau vast** in `.ceda-os.json` in de root: `niveau` (`repository`, `project`, `samenwerking` of `ceda`) en bij een repository `type` (`library`, `app` of `developer-tool`). Bestaat het bestand, voeg alleen ontbrekende velden toe en laat de rest staan.
9. **Rond af.** Meld dat de skills laden na `/reload-plugins` of in een nieuwe sessie, met de pluginnaam als prefix (bijvoorbeeld `/app:write-issue`). Commit niet: stel een commit-message voor in Conventional Commits-formaat voor `.claude/settings.json` en `.ceda-os.json`, en wacht op de gebruiker.
