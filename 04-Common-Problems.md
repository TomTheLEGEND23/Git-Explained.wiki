# Common Problems & Common Solutions

Snelle troubleshooting voor de meest voorkomende Git/GitHub problemen.

## 1) `fatal: not a git repository`
### Oorzaak
Je staat niet in een map met `.git`.

### Oplossing
- Ga naar juiste projectmap.
- Of initialiseer repo: `git init`.

## 2) `Permission denied (publickey)` bij SSH
### Oorzaak
SSH key ontbreekt of agent gebruikt verkeerde key.

### Oplossing
1. Check keys: `ls ~/.ssh`
2. Voeg key toe aan ssh-agent.
3. Voeg public key toe in GitHub account.
4. Test: `ssh -T git@github.com`

## 3) Push rejected (`non-fast-forward`)
### Oorzaak
Remote branch heeft nieuwe commits die jij nog niet hebt.

### Oplossing
- `git pull --rebase origin <branch>`
- Los conflicts op
- Push opnieuw

## 4) Verkeerde branch gebruikt
### Oorzaak
Commit gemaakt op `main` in plaats van feature branch.

### Oplossing
1. Maak alsnog branch vanaf huidige state: `git switch -c feature/naam`
2. Reset `main` terug als nodig (alleen lokaal en voorzichtig).

## 5) Merge conflicts
### Oorzaak
Zelfde regels aangepast op meerdere branches.

### Oplossing
1. Open conflict-bestanden.
2. Kies/merge inhoud handmatig.
3. Markeer opgelost: `git add <file>`
4. Rond merge/rebase af.

## 6) Te grote of rommelige commits
### Oorzaak
Te lang gewacht met committen.

### Oplossing
- Commit vaker en kleiner.
- Gebruik staging selectief (`git add -p`).

## 7) Per ongeluk gevoelige data gecommit
### Oorzaak
Secrets in code of config.

### Oplossing
1. Draai secret direct terug.
2. Revoke/rotate secret.
3. Verwijder uit historie met geschikte cleanup tool.
4. Voeg `.gitignore` regels toe.

## 8) Vergeten wat je hebt aangepast
### Oplossing
- `git status`
- `git diff`
- `git diff --staged`

## Preventie Checklist
- Doe `git status` voor elke commit.
- Gebruik branches per taak.
- Schrijf duidelijke commit messages.
- Pull regelmatig.
- Zet CI aan voor snelle feedback.

## Bronnen
- GitHub auth troubleshooting: https://docs.github.com/en/authentication/troubleshooting-ssh
- GitHub merge conflicts: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts
- Git docs (status/diff): https://git-scm.com/docs
