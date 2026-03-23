# Git-Explained Wiki

Deze wiki is opgezet als leerpad met focus op core Git-commando's en workflow.

## Snelle Start

Als je nog geen repo klaar hebt: zet 1 oefenrepo op (bijv. Python) en preload een paar simpele bestanden.

## Dependencies

Vereist:
- Git X64 for Windows: https://git-scm.com/install/windows

Installatie-instelling (belangrijk):
- Bij "Choosing the default editor used by Git": kies "Use Visual Studio Code as Git's default editor".
- Alle andere installer-opties: laat op de default waarde staan.


Sterk aanbevolen (VS Code extensies):
- GitHub Actions: https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-github-actions
- GitHub Pull Requests and Issues: https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github
- Git Graph: https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph

Aanpak:
1. Maak repo aan op GitHub.
2. Clone lokaal.
3. Voeg simpele code toe (`src`, `tests`, `README`).
4. Maak 2-3 commits om historie te hebben voor `log` en `diff`.

## Leerpad

## 1) [Basic (must-have)](01-Basic)

Onderwerpen:
- Wat is Git? Hoe een repo werkt. Alternatieven.
- SSH keys / authenticatie: HTTPS vs SSH, PAT tokens.
- Repo opzetten en clonen met simpele code.
- `git log` en `git diff`.
- Branches aanmaken/switchen/beheren.
- Fouten herstellen met `revert`, `reset`, `restore`.
- Git in VS Code.

## 2) [Advanced (team workflow)](02-Advanced)

Onderwerpen:
- Rebase vs merge.
- Stash workflow.
- Forking en contributieflow.
- Pull Requests en reviewsamenwerking.
- GitHub Issues en Project Board.
- GitHub Actions (CI/CD) basis.

## 3) [Extra / Verdieping (optioneel)](03-Extra)

Onderwerpen:
- Tags en Releases (nice-to-have).
- Local-only repos zonder remote.
- CLI verdieping (`reflog`, `bisect`, `blame`, `cherry-pick`).
- Git in CLion en andere IDE's.
- Video samenvatting.

## 4) [Common Problems](04-Common-Problems)

Snelle oplossingen voor veelvoorkomende fouten zoals auth issues, push rejects, conflicts en verkeerde branch.

## 5) [Antwoordenblad Opdrachten](05-Answer-Sheet)

Modelantwoorden voor alle opdrachten uit Basic en Advanced.

## Focusadvies
Jouw prioriteit is goed gekozen: eerst core commandos + workflow.

Aanrader volgorde:
1. Basic volledig afmaken.
2. Advanced onderdelen doen rond branchen, PR's en samenwerking.
3. Extra alleen waar relevant.

## Externe Bronnen
- Pro Git Book: https://git-scm.com/book/en/v2
- Git Reference: https://git-scm.com/docs
- GitHub Docs: https://docs.github.com/
- Atlassian Git Tutorials: https://www.atlassian.com/git/tutorials
- Video: https://youtu.be/hwP7WQkmECE
