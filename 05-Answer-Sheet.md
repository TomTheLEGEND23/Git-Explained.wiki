# Antwoordenblad Opdrachten

Dit is een modeluitwerking. Vergelijk je eigen uitkomst hiermee.

## Basic Antwoorden

## 1) Wat is Git?

### Opdracht 1
Verschil tussen onderdelen:
- Working directory: je actuele bestanden op je computer.
- Staging area: selectie van wijzigingen die in de volgende commit gaan.
- Repository (.git): de opgeslagen geschiedenis van commits, branches en metadata.

### Opdracht 2 (3 commits voorbeeld)
Voorbeeld van goede kleine commits:
1. `feat: add greeting function`
2. `test: add unit test for greeting`
3. `fix: handle empty name input`

Waarom goed:
- Elke commit heeft 1 duidelijk doel.
- Commitbericht zegt wat en waarom.

## 2) Authenticatie

### Opdracht 1-3
Verwachte uitkomst:
- SSH key aangemaakt (bijv. met `ssh-keygen`).
- Public key toegevoegd aan GitHub account.
- Test `ssh -T git@github.com` geeft een succesvolle authenticatieboodschap.
- Je ziet verschil in remote URL:
  - HTTPS: `https://github.com/<user>/<repo>.git`
  - SSH: `git@github.com:<user>/<repo>.git`

## 3) Eerste oefenrepo (Python)

### Opdracht 1-4
Model flow:
1. Nieuwe functie in `src/app.py`, bijv. `def greet(name): ...`
2. Commit: `feat: add greet function`
3. Bugfix commit: `fix: trim whitespace in greet input`
4. `git log --oneline --graph` toont commits in juiste volgorde

Wat je moet zien:
- Minimaal 3 commits totaal inclusief initial commit.
- Commitgeschiedenis is logisch leesbaar.

## 4) git log / git diff

### Opdracht 1
Na aanpassen zonder stagen toont `git diff` de wijziging in working directory.

### Opdracht 2
Na `git add` wordt `git diff --staged` gevuld met staged wijziging.

### Opdracht 3
`git diff <commit1> <commit2>` laat precies zien wat tussen die checkpoints veranderde.

## 5) Branches

### Opdracht 1-4 modeluitkomst
1. Branch gemaakt: `git switch -c feature/example`
2. 2 commits op die branch
3. Merge terug in main via merge of PR
4. Opruimen: `git branch -d feature/example`

Controle:
- `git branch` toont branch niet meer lokaal.
- `git log --graph` laat integratie naar main zien.

## 6) Fouten herstellen

### Opdracht 1-3 modeluitkomst
1. Verkeerde commit gemaakt
2. Hersteld met `git revert <commit>` (nieuw herstelcommit)
3. `git reset --soft HEAD~1` houdt wijzigingen staged
4. `git reset --mixed HEAD~1` houdt wijzigingen unstaged

Wanneer correct:
- Je begrijpt verschil tussen historie behouden (revert) en pointer verplaatsen (reset).

## 7) Git in VS Code

### Opdracht 1-2
Verwachte uitkomst:
- Je kunt stage, commit, sync en branch-switch in Source Control doen.
- Merge conflict opgelost via editor conflict-knoppen en commit afgerond.

---

## Advanced Antwoorden

## 1) Rebase vs Merge

### Opdracht modeluitkomst
- Branch A met merge geeft merge commit in geschiedenis.
- Branch B met rebase geeft lineaire geschiedenis zonder extra merge-vertakking.

Vuistregel correct toegepast als:
- Rebase op lokale feature branch.
- Merge op gedeelde branch.

## 2) Git stash

### Opdracht modeluitkomst
1. Wijzigingen gemaakt maar niet gecommit
2. `git stash push -m "wip"`
3. Branch gewisseld, fix gecommit
4. Terug op originele branch: `git stash pop`

Correct als:
- Je tijdelijke werk terug is en fix-commit apart blijft.

## 3) Forking workflow

### Opdracht modeluitkomst
1. Fork gemaakt op GitHub
2. Fork lokaal gecloned
3. Wijziging gedaan op feature branch
4. Push naar eigen fork
5. PR geopend naar upstream

Correct als PR zichtbaar is van fork-branch naar originele repo.

## 4) Pull Requests

### Opdracht modeluitkomst
- PR bevat minstens 2 commits
- Reviewcommentaar ontvangen
- Aanpassingen gepusht als extra commit(s), geen force-push nodig

Kwaliteit:
- PR beschrijving bevat wat, waarom, impact, teststatus.

## 5) Issues en Project Board

### Opdracht modeluitkomst
- 3 issues aangemaakt: bug, feature, chore
- Issues gekoppeld aan board
- Issues door kolommen verplaatst tijdens werk

Correct als board status je echte voortgang reflecteert.

## 6) GitHub Actions

### Opdracht modeluitkomst
- Workflow draait bij push en pull_request
- Test faalt bewust in stap 2 (rode status)
- Na fix weer groen

Minimum workflow voorbeeld:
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
          python-version: '3.11'
      - run: pip install -r requirements.txt
      - run: pytest
```

## Beoordelingsrubric (kort)
Gebruik deze snelle score per opdracht:
- 0: niet gedaan
- 1: deels gedaan
- 2: correct uitgevoerd
- 3: correct + je kunt uitleggen waarom

Doel: gemiddeld minstens 2.5 op Basic voordat je zwaar op Advanced focust.

## Extra Bronnen
- Git docs: https://git-scm.com/docs
- Pro Git: https://git-scm.com/book/en/v2
- GitHub Skills: https://skills.github.com/
