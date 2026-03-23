# Git & GitHub Basics

Deze pagina is de kern. Als je alleen dit beheerst, kun je al in bijna elk team meedraaien.

## Praktische Leerroute (aanrader)
Volg voor snelle progressie deze volgorde:
1. Commits
2. Branches
3. Remotes
4. Merge
5. Pull Requests

Gebruik continu:
- `git status` voor je actuele werkstatus.
- `git log --oneline --graph --decorate` voor context en historie.

Per stap: doe 1 oefening en beantwoord daarna een paar korte controlevragen.

### Mini-controlevragen per stap
1. Commits: is je commit klein en beschrijft de message precies wat er veranderde?
2. Branches: werk je op de juiste branch voordat je begint?
3. Remotes: push je naar de juiste remote en branch?
4. Merge: snap je waarom een conflict ontstond en hoe je het oplost?
5. Pull Request: staat in de PR duidelijk wat, waarom en hoe getest?

## 1) Wat is Git?
Git is een distributed version control system.

- Git bewaart snapshots van je projectgeschiedenis.
- Elke commit is een vast checkpoint met auteur, tijd en bericht.
- Je kunt veilig experimenteren via branches.

### Hoe werkt een repo?
- Working directory: je bestanden op schijf.
- Staging area (index): waar je kiest wat in de volgende commit komt.
- Local repository (.git): volledige geschiedenis lokaal.
- Remote repository (bijv. GitHub): gedeelde online kopie.

### Git alternatieven
- SVN: centraal model, minder flexibel voor branches.
- Mercurial: vergelijkbaar concept, minder mainstream dan Git.
- Perforce: vaak in game/enterprise omgevingen.

### Opdracht
1. Leg in je eigen woorden uit wat het verschil is tussen working directory, staging area en repository.
2. Maak 3 kleine commits en beschrijf wat je in elke commit wilde vastleggen.

## 2) Authenticatie: HTTPS vs SSH vs PAT

### HTTPS
- Makkelijk te starten.
- Login meestal via browser + token (PAT), niet via wachtwoord.

### SSH
- Werkt met keypair (private/public key).
- Fijn voor frequente Git-gebruikers: geen token steeds invoeren.

### PAT (Personal Access Token)
- Nodig voor HTTPS-auth op GitHub.
- Gebruik minimale rechten (least privilege).

### Aanrader
- Beginners: start met HTTPS + PAT.
- Dagelijks gebruik: SSH instellen.

### Opdracht
1. Genereer een SSH key en voeg de public key toe aan GitHub.
2. Test: `ssh -T git@github.com`.
3. Clone dezelfde repo via HTTPS en via SSH, vergelijk de remote URL.

## 3) Eerste oefenrepo (Python)
Doel: een simpele codebase om Git-workflows op te oefenen.

### Structuur
```text
hello-git/
  src/
    app.py
  tests/
    test_app.py
  README.md
  .gitignore
```

### Stappen
1. Maak map en initialiseer Git: `git init`.
2. Voeg bestanden toe.
3. Eerste commit: `git add .` + `git commit -m "Initial commit"`.
4. Koppel remote: `git remote add origin <url>`.
5. Push: `git push -u origin main`.

### Opdracht
1. Voeg een nieuwe functie toe in `app.py`.
2. Maak een commit met duidelijke boodschap.
3. Maak nog een commit die een bug fixt.
4. Bekijk geschiedenis met `git log --oneline --graph`.

## 4) Core commands: log en diff

### `git log`
- `git log --oneline --graph --decorate --all`
- Laat branch-structuur en commits compact zien.

### `git diff`
- `git diff`: unstaged wijzigingen.
- `git diff --staged`: staged wijzigingen.
- `git diff main..feature-branch`: branch-verschil.

### Opdracht
1. Pas 1 bestand aan zonder te stagen en bekijk `git diff`.
2. Stage wijziging en bekijk `git diff --staged`.
3. Vergelijk twee commits met `git diff <commit1> <commit2>`.

## 5) Branches

### Basis
- Nieuwe branch: `git switch -c feature/login`
- Wisselen: `git switch main`
- Lijst: `git branch`

### Workflow
1. Start op `main` (up-to-date).
2. Maak feature branch.
3. Commit in kleine stappen.
4. Open Pull Request.

### Opdracht
1. Maak een feature branch.
2. Doe minimaal 2 commits.
3. Merge terug in `main`.
4. Verwijder oude branch.

## 6) Fouten herstellen: revert, reset, restore

### `git restore`
- Herstel file in working directory of staging area.
- Veilig voor lokale file-terugdraai acties.

### `git revert`
- Maakt nieuwe commit die eerdere commit ongedaan maakt.
- Veilig op gedeelde branches.

### `git reset`
- Verplaatst branch pointer (kan geschiedenis herschrijven).
- Gebruik voorzichtig, vooral met `--hard`.

### Snelle keuzehulp
- Gedeelde branch fout: gebruik `revert`.
- Lokale nog-niet-gepushte cleanup: eventueel `reset`.
- Bestand terugzetten: `restore`.

### Opdracht
1. Maak opzettelijk een verkeerde commit.
2. Herstel met `git revert`.
3. Maak lokale testcommits en oefen `git reset --soft` en `--mixed`.

## 7) Git in VS Code

### Belangrijkste functies
- Source Control panel voor stage/commit/push/pull.
- Inline diff view.
- Branch picker onderin.
- Conflict resolver bij merges.

### Opdracht
1. Doe een volledige commit-flow in VS Code zonder terminal.
2. Los een mergeconflict op via de editor UI.

## Bronnen
- Pro Git Book: https://git-scm.com/book/en/v2
- Git Docs: https://git-scm.com/docs
- GitHub Docs (auth): https://docs.github.com/en/authentication
- GitHub Docs (repos): https://docs.github.com/en/repositories
