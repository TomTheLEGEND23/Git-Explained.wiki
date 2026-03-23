# Extra / Verdieping

Deze onderdelen zijn nuttig, maar niet verplicht voor je kernworkflow.

## 1) Tags en Releases

### Tags
- Marker op specifieke commit (bijv. `v1.0.0`).
- Vaak gebruikt voor versies.

### Releases (GitHub)
- Publiceer changelog + assets bovenop tags.

### Wanneer relevant?
- Bibliotheken, tools en productversies.
- Minder belangrijk als je nog vooral workflow oefent.

## 2) Git zonder remote (local-only repos)
Je kunt Git volledig lokaal gebruiken zonder GitHub.

### Gebruiksscenario's
- Persoonlijke notities/projecten.
- Snelle prototypes.
- Veilig experimenteren met commits/branches.

### Basis
1. `git init`
2. commits lokaal
3. branchen/mergen lokaal

## 3) Git CLI verdieping
Focus op command line snelheid en precisie.

### Handige extra commands
- `git reflog` (herstelt verloren referenties)
- `git bisect` (zoek commit die bug introduceerde)
- `git blame` (wie veranderde welke regel)
- `git cherry-pick` (selectieve commit overnemen)

## 4) Git in CLion en andere IDE's
Concepten blijven gelijk:
- stage/commit
- branch/switch/merge
- diff/history

Verschil zit alleen in UI en sneltoetsen.

## 5) Samenvattingsvideo
- Git summary video: https://youtu.be/hwP7WQkmECE

## Bronnen
- Git Tagging: https://git-scm.com/book/en/v2/Git-Basics-Tagging
- GitHub Releases: https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases
- Git Reflog: https://git-scm.com/docs/git-reflog
- Git Bisect: https://git-scm.com/docs/git-bisect
