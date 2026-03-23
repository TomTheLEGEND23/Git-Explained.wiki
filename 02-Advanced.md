# Git & GitHub Advanced

Deze pagina bouwt door op de basics en focust op workflow-keuzes in teams.

## 1) Rebase vs Merge

### Merge
- Behoudt exacte historie (inclusief merge commits).
- Vaak duidelijk in teamgeschiedenis.

### Rebase
- Herschrijft commitlijn zodat historie lineair wordt.
- Mooier log, maar gevaarlijk als je al gedeeld werk rebased.

### Vuistregel
- Lokale feature branch opschonen: rebase is prima.
- Gedeelde branch / publieke historie: liever merge.

### Opdracht
1. Maak twee branches vanaf dezelfde basis.
2. Integreer branch A met merge.
3. Integreer branch B met rebase.
4. Vergelijk `git log --graph` uitkomst.

## 2) Git stash
`git stash` zet tijdelijke wijzigingen opzij zodat je snel kunt switchen.

### Handige varianten
- `git stash push -m "wip: login form"`
- `git stash list`
- `git stash pop`
- `git stash apply stash@{0}`

### Opdracht
1. Start werk, maar commit nog niet.
2. Stash wijzigingen.
3. Wissel branch, doe een fix, commit.
4. Ga terug en herstel stash.

## 3) Forking workflow

### Fork vs Clone
- Clone: kopie van een bestaande repo naar jouw machine.
- Fork: kopie van iemands repo naar jouw GitHub-account.

### Contributie flow (open source)
1. Fork originele repo.
2. Clone je fork lokaal.
3. Maak feature branch.
4. Push naar je fork.
5. Open PR van fork -> upstream.

### Opdracht
1. Fork een kleine open source repo.
2. Doe een mini-documentatieverbetering.
3. Open een Pull Request.

## 4) Pull Requests en review workflow

### Best practices
- Kleine PR's zijn sneller reviewbaar.
- Schrijf duidelijke PR-beschrijving: wat, waarom, impact.
- Voeg screenshots/logs toe waar relevant.

### Review checklist
- Correctheid: doet de code wat bedoeld is?
- Leesbaarheid: naming, structuur, comments.
- Risico: breekt dit bestaande functionaliteit?
- Testen: zijn relevante tests aanwezig?

### Opdracht
1. Open PR met minimaal 2 commits.
2. Laat iemand reviewcommentaar geven.
3. Pas PR aan zonder force-push op shared branch.

## 5) GitHub Issues en Project Board

### Issues
- Gebruik templates voor bug report/feature request.
- Label slim: `bug`, `enhancement`, `good first issue`.

### Project Board
- Kolommen: Backlog, Todo, In Progress, In Review, Done.
- Link issues en PR's aan board items.

### Opdracht
1. Maak 3 issues (bug, feature, chore).
2. Zet ze op een project board.
3. Verplaats status tijdens de workflow.

## 6) GitHub Actions (CI/CD)

### Waarom
- Automatisch testen bij push/PR.
- Consistentie in kwaliteit.

### Minimale pipeline
- Trigger op pull_request en push.
- Install dependencies.
- Run tests/lint.

### Opdracht
1. Maak een workflow die Python tests draait.
2. Breek bewust een test en check CI-failure.
3. Fix test en bevestig groene pipeline.

## Bronnen
- Atlassian Git Tutorials (merge/rebase): https://www.atlassian.com/git/tutorials/merging-vs-rebasing
- GitHub Docs (forking): https://docs.github.com/en/get-started/quickstart/fork-a-repo
- GitHub Docs (pull requests): https://docs.github.com/en/pull-requests
- GitHub Docs (issues/projects): https://docs.github.com/en/issues
- GitHub Docs (actions): https://docs.github.com/en/actions
