# djing

Agent DJ qui analyse une bibliothèque, choisit les morceaux et improvise les transitions en pilotant Mixxx par MIDI,
sous Ubuntu, avec la Hercules DJControl Inpulse 300 MK2. C'est le seul sujet du dépôt : pas de visuels, pas de
logiciel de mix. Tout ce qui est vrai de l'agent, du matériel et de Mixxx est dans `README.md` : le lire avant d'agir.

## Stack

- Agent en Python 3.12 via `uv` (`agent/` : `mido`, `python-rtmidi`, `librosa`). `agent/protocol.py` est la source
  unique du protocole MIDI ; `make agent-mapping` en génère le mapping Mixxx. Fiches d'analyse et notes d'écoute dans
  `analysis/`, locales, jamais versionnées.
- Scripts Bash (`scripts/`), lintés par shellcheck. Configuration et mappings Mixxx dans `mixxx/`, fichier système
  dans `system/`.
- Prose en français, code et commentaires en anglais, Conventional Commits en français (cadre du workspace).

## Règles

- Ne jamais modifier `~/.mixxx` sans sauvegarde : passer par `scripts/apply-mixxx-config.sh`, qui la fait.
- Ne pas lancer `apply` pendant que Mixxx tourne : il réécrit sa configuration en quittant.
- Tout ce qui exige `sudo` est laissé à l'utilisateur (`scripts/install-realtime.sh`).
- Les faits sur Mixxx (format des fichiers, noms de clés) se vérifient dans la branche `2.5` du dépôt
  `mixxxdj/mixxx`, pas de mémoire.

## Workflow agent

- **Mode** : poc.
- **Vérification** : `make check` (shellcheck, `bash -n`, compilation Python, XML des mappings), puis `make test`
  (catalogue, patterns et boucle MIDI, sans Mixxx ; exige les fiches de `make analyze` dans `analysis/`) ;
  `make hardware` en plus si la platine est branchée.
- **Branches** : `issue/<n>-<slug>` sur `main`.
- **Fusion** : le mainteneur.
