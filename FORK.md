# Ce fork : suivi et décisions

Ce que `florentongit/sokki` change par rapport à `feynnon/sokki`, pourquoi, et ce
qui reste à faire. À lire avant de coder ici, à mettre à jour dans le même commit
que le changement. Le code lui-même est décrit par `AGENTS.md` et `ARCHITECTURE.md`.

**Dépôt public** : aucune donnée privée (nom, entreprise, client, réunion), ni ici,
ni dans le code, les tests ou les commits. Les exemples sont inventés.

## Branches

| Branche | Rôle |
|---|---|
| `main` | Copie exacte de l'amont, jamais de commit à nous |
| `custom` | Ce qu'on installe : `main` + nos changements + ce fichier |
| `feat/…`, `fix/…` | Un sujet chacune, partie de `main`, pour rester proposable en PR |

`FORK.md` et `custom-windows.yml` n'existent que sur `custom` : ils ne doivent
jamais entrer dans une branche destinée à une PR.

## Nos changements

| Sujet | Branche | Base | État |
|---|---|---|---|
| Build de l'installateur Windows, sans mise à jour automatique | `custom` seulement | 0.2.175 | En service |
| Notes de réunion en français (lot 1) | `feat/french-notes` | 0.2.175 | Dans `custom` le 22/12/2026, à vérifier sur une vraie réunion |

## Reste à faire

- [ ] Français, lot 1 : vérifier une vraie réunion, puis décider d'une PR.
- [ ] Français, lot 2 : textes fixes (message dans le chat d'appel, notifications,
      workflows). Plusieurs fonctions prennent encore `german: bool`
      (`commands/meeting.rs`, `voice_data.rs`, `meeting/indicator.rs`).
- [ ] Français, lot 3 : traductions de l'interface, dans une PR séparée
      (`CONTRIBUTING_TRANSLATIONS.md`).

## Décisions

**25/12/2026, mises à jour automatiques coupées**
- Depuis la 0.2.174, Sokki se met à jour seul sous Windows : la version officielle
  suivante remplacerait notre build. `SOKKI_DEV_BUILD` dans `custom-windows.yml`
  l'empêche. Seul autre effet : `test_build` dans les rapports d'usage.
- Nos mises à jour passent donc par une fusion de `main` et une installation à la main.
- Le correctif des fenêtres de console (PR 1) est chez l'amont depuis la 0.2.172.

**22/12/2026, langue des notes**
- Les titres écrits dans une note sont relus par l'index, les hooks, les mails et
  Slack. Source : `ALL` dans `crates/meeting-core/src/note.rs`. Trois listes
  restent séparées et sont à compléter pour toute nouvelle langue :
  `sokki-index/src/parse.rs`, `sokki-engine/src/hooks/content.rs`,
  `meeting-mail/src/html.rs`. En oublier une découpe mal les notes, sans erreur.
- Transcription sans indice de langue : la langue de l'appli décide, et l'anglais
  si les notes n'existent pas dans cette langue. L'amont choisit l'allemand.
- Les mots français partagés avec l'espagnol ou l'italien (« la », « que », « un »)
  sont exclus de la détection, sinon ces langues passeraient pour du français.
- Les prompts allemands et anglais restent identiques à ceux de l'amont.
- Limites acceptées : la version officielle ne reconnaît pas les titres français ;
  la page de copie ouverte depuis un mail français reste en anglais.
- Écartés : correcteur de frappe, prompts du profil, phonétique allemande.

## Construire et installer

- Un push sur `custom` lance `custom-windows.yml` (45 min environ) **et annule le
  build en cours**. Pour un changement de doc seul : `[skip ci]` dans le message.
- L'installateur est l'artifact `installer`, conservé 14 jours. Il n'est pas signé,
  et sans Gmail ni Google Agenda (pas de secrets Google dans le fork).
- Avant d'installer : quitter Sokki et tout programme qui utilise `sokki mcp` (il
  verrouille `sokki.exe`), puis copier `%APPDATA%\org.sokki.app` sans
  `meeting-models` ni `models`. Appli ouverte, la copie de `index.sqlite` peut être
  incomplète.

## Tester sous Windows

- Pas de workspace : `cargo test --manifest-path crates/<nom>/Cargo.toml`.
  `sokki-slack` se teste avec `--lib`, son exemple ne compile que sous Unix.
- `src-tauri` demande la chaîne C++, CMake et Bun ; sans eux, seule la CI le compile.
- `cargo fmt` reformate aussi des fichiers de l'amont : ne garder que les nôtres.
- Avec `core.autocrlf=true`, les références `crates/meeting-core/tests/golden/*.md`
  passent en CRLF et `note_golden` échoue : les remettre en LF.
- Échecs constatés sous Windows sans rapport avec nos changements (22/12/2026) :
  - `meeting-core` : `cli_fake` (17), `cli_two_logins` ;
  - `sokki-engine` : 4 dans la lib (`llm::tests` ×2, `workflows::handoff`,
    `hooks::exec`), plus `cleanup_claude`, `cli_fallback`, `cli_install`,
    `cli_limit_fallback`, `cli_two_logins_fallback`, `window_context_fake`, et
    `runner_thread` par intermittence ;
  - `sokki` : `reads_and_finds_inside_the_code_only` (`\` au lieu de `/`).

## Suivre l'amont

`git fetch upstream`, avancer `main` en fast-forward, puis fusionner `main` dans
`custom`. Relancer les tests et mettre à jour la colonne « Base ». Quand l'amont
accepte une PR, retirer la ligne correspondante.
