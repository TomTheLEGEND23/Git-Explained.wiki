# Antwoordenblad Opdrachten (Uitgebreid)

Dit is een stap-voor-stap modeluitwerking met:
- Windows PowerShell commands
- VS Code knoppen/flow
- Controlepunten (hoe weet je dat het goed is)


## Basic Antwoorden

## 1) Wat is Git?

### Opdracht 1: leg de drie lagen uit
Goed antwoord in eigen woorden:
- Working directory: alle actuele bestanden waar je nu in werkt.
- Staging area: tijdelijke verzamelplek voor wijzigingen die je in de volgende commit wilt.
- Repository (.git): lokale database met commits, branches, tags en geschiedenis.

Controle:
- Je kunt uitleggen waarom een bestand wel in working directory kan staan, maar nog niet in staging.

### Opdracht 2: maak 3 kleine commits
Stap voor stap (terminal):
1. Maak een kleine wijziging in code.
2. Controleer status:
```powershell
git status
```
3. Stage alleen relevante file(s):
```powershell
git add src/app.py
```
4. Commit:
```powershell
git commit -m "feat: add greeting function"
```
5. Herhaal voor test en bugfix commit.

Goede voorbeeldreeks:
1. feat: add greeting function
2. test: add unit test for greeting
3. fix: handle empty name input

VS Code flow:
1. Open Source Control (zijbalk Git-icoon).
2. Klik + naast file om te stagen.
3. Vul commit message in bovenaan.
4. Klik Commit.

Controle:
```powershell
git log --oneline -n 3
```

## 2) Authenticatie (SSH/HTTPS/PAT)

### Opdracht 1-3
Stap voor stap (SSH):
1. Genereer key:
```powershell
ssh-keygen -t ed25519 -C "jouw-email@example.com"
```
2. Start ssh-agent en add key (Windows PowerShell):
```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```
3. Kopieer public key uit bestand met .pub en voeg toe in GitHub Settings > SSH and GPG keys.
4. Test connectie:
```powershell
ssh -T git@github.com
```

Stap voor stap (remote URL vergelijken):
```powershell
git remote -v
```

Verwacht:
- HTTPS: https://github.com/<user>/<repo>.git
- SSH: git@github.com:<user>/<repo>.git

VS Code knoppen:
1. Command Palette.
2. Git: Clone.
3. Plak HTTPS of SSH URL.
4. Kies folder.

## 3) Eerste oefenrepo (Python)

### Opdracht 1-4
Stap voor stap:
1. Maak structuur:
```powershell
New-Item -ItemType Directory -Path hello-git, hello-git\src, hello-git\tests -Force
Set-Location hello-git
git init
```
2. Maak bestanden: README.md, src/app.py, tests/test_app.py.
3. Initial commit:
```powershell
git add .
git commit -m "chore: initial project structure"
```
4. Voeg functie toe en commit:
```powershell
git add src/app.py
git commit -m "feat: add greet function"
```
5. Bugfix en commit:
```powershell
git add src/app.py
git commit -m "fix: trim whitespace in greet input"
```
6. Bekijk historie:
```powershell
git log --oneline --graph --decorate
```

VS Code flow:
1. New Folder openen.
2. Terminal in VS Code gebruiken voor git init.
3. Files maken in Explorer.
4. Source Control gebruiken voor commits.

Controle:
- Minimaal 3 commits aanwezig.
- Commit messages zijn specifiek.

## 4) git log en git diff

### Opdracht 1: unstaged diff
1. Wijzig iets in een file.
2. Run:
```powershell
git diff
```
Resultaat:
- Je ziet regels met + en - voor niet-gestagede wijzigingen.

### Opdracht 2: staged diff
1. Stage wijziging:
```powershell
git add src/app.py
```
2. Bekijk staged diff:
```powershell
git diff --staged
```

### Opdracht 3: commit-vergelijking
```powershell
git diff <commit1> <commit2>
```

VS Code knoppen:
1. Klik op een gewijzigde file in Source Control voor side-by-side diff.
2. Gebruik Timeline in file view om eerdere versies te zien.

## 5) Branches

### Opdracht 1-4
Terminal stappen:
1. Maak en switch branch:
```powershell
git switch -c feature/example
```
2. Doe 2 commits op branch.
3. Terug naar main:
```powershell
git switch main
```
4. Merge:
```powershell
git merge feature/example
```
5. Branch opruimen:
```powershell
git branch -d feature/example
```

VS Code flow:
1. Klik branch-naam linksonder.
2. Create new branch.
3. Commit wijzigingen.
4. Switch terug naar main via branch picker.
5. Merge branch via Source Control menu.

Controle:
```powershell
git branch
git log --oneline --graph --decorate -n 12
```

## 6) Fouten herstellen (revert/reset/restore)

### Opdracht 1-3
Situatie A: fout al gedeeld
1. Zoek commit:
```powershell
git log --oneline
```
2. Revert:
```powershell
git revert <commit>
```

Situatie B: lokale cleanup
1. Soft reset (houdt staged):
```powershell
git reset --soft HEAD~1
```
2. Mixed reset (houdt unstaged):
```powershell
git reset --mixed HEAD~1
```

Situatie C: bestand terugzetten
```powershell
git restore src/app.py
```

VS Code knoppen:
1. In Source Control: file rechtsklik > Discard Changes (vergelijkbaar met restore op bestand).
2. In commit history-extensies kun je een commit reverten via context menu.

Controle:
- Je kunt uitleggen waarom revert veiliger is op shared branches.

## 7) Git in VS Code

### Opdracht 1: volledige commit-flow zonder terminal
1. Edit file.
2. Source Control openen.
3. File stagen (+).
4. Commit message invullen.
5. Commit klikken.
6. Sync Changes klikken.

### Opdracht 2: merge conflict oplossen in UI
1. Open conflicterend bestand.
2. Gebruik knoppen:
- Accept Current Change
- Accept Incoming Change
- Accept Both Changes
3. Handmatig opschonen waar nodig.
4. File saven, stage, commit merge.

Controle:
- Geen conflicts meer in Source Control.

---

## Advanced Antwoorden

## 1) Rebase vs Merge

### Opdracht: twee branches integreren
Stap voor stap:
1. Maak branch A en B vanaf dezelfde basis.
2. Branch A integreren met merge:
```powershell
git switch main
git merge feature/A
```
3. Branch B integreren met rebase:
```powershell
git switch feature/B
git rebase main
git switch main
git merge feature/B
```

Controle:
```powershell
git log --oneline --graph --decorate --all
```

Wat je ziet:
- Merge: meestal expliciete merge commit.
- Rebase: lineaire geschiedenis.

## 2) Git stash

### Opdracht
1. Maak wijzigingen zonder commit.
2. Stash:
```powershell
git stash push -m "wip: opdracht stash"
```
3. Doe hotfix op andere branch en commit.
4. Ga terug en herstel:
```powershell
git stash list
git stash pop
```

VS Code flow:
1. Command Palette.
2. Git: Stash.
3. Later Git: Stash Pop.

Controle:
- WIP wijzigingen zijn terug en hotfix blijft aparte commit.

## 3) Forking workflow

### Opdracht
1. Fork op GitHub via knop Fork.
2. Clone je fork lokaal.
3. Maak branch en wijzig docs.
4. Push branch naar eigen fork.
5. Open PR fork -> upstream.

Terminal basis:
```powershell
git clone <jouw-fork-url>
git switch -c docs/improve-readme
git add README.md
git commit -m "docs: improve wording"
git push -u origin docs/improve-readme
```

Controle:
- PR zichtbaar met juiste source en target.

## 4) Pull Requests

### Opdracht
1. Open PR met minimaal 2 commits.
2. Voeg duidelijke beschrijving toe:
- Wat veranderd?
- Waarom?
- Hoe getest?
3. Verwerk reviewcomments met extra commits.

VS Code knoppen:
1. Met GitHub PR-extensie: Create Pull Request.
2. Vul titel/body in.
3. Push updates na review.

Controle:
- Reviewcommentaar is opgelost of beantwoord.

## 5) Issues en Project Board

### Opdracht
1. Maak 3 issues: bug, feature, chore.
2. Label ze correct.
3. Voeg toe aan project board.
4. Verplaats status tijdens werk.

Controle:
- Board reflecteert echte flow: Backlog -> Todo -> In Progress -> Done.

## 6) GitHub Actions (CI/CD)

### Opdracht
1. Maak workflowbestand in .github/workflows/ci.yml.
2. Voeg testjob toe.
3. Push en check Actions-tab.
4. Breek test expres, push opnieuw, zie failure.
5. Fix test, push, zie groene run.

Voorbeeldworkflow:
```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install -r requirements.txt
      - run: pytest
```

Controle:
- Rode run bij kapotte test.
- Groene run na fix.

## Beoordelingsrubric
- 0: niet gedaan
- 1: deels gedaan
- 2: correct uitgevoerd
- 3: correct uitgevoerd en goed uitgelegd

Aanrader:
- Mik op gemiddeld 2.5+ op Basic.
- Daarna Advanced verdiepen.

## Extra Bronnen
- Git docs: https://git-scm.com/docs
- Pro Git: https://git-scm.com/book/en/v2
- GitHub Skills: https://skills.github.com/
