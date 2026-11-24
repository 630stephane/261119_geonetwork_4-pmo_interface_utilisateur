# CONFIGURATION de l'interface Geonetwork 4 (PMO)

Ce projet est co-construit avec Claude, aussi bien sur la méthodologie que sur les avancés techniques. Claude permet d'augmenter ma connaissance en codage (JSON) et n'etant pas développeur, de me proposer un cadre méthodologique. Ainsi de gagner en compétence

## Fichiers
- `ui-config.json` : la configuration de travail (seul fichier à modifier)
- `reference/reference_complete.json` : toutes les options disponibles (lecture seule)
- `archives/` : états précédents
- `DECISIONS.md` : journal des choix et de leurs raisons

# 1. Architecture de travail proposé
## a. arborescence de dossier

├── README.md
├── DECISIONS.md
├── ui-config.json              ← le seul fichier que subissant des modifications
├── reference/
│   └── reference_complete.json
└── archives/
    ├── 2026-11-24_initial.json
    ├── sauvegarde_parametrage_actuel.json
    └── ancien_projet_configuration.json



## Cycle de travail
1. Modifier UNE seule chose dans `ui-config.json` (avec VS Code).
2. Vérifier qu'aucune ligne n'est soulignée en rouge.
3. Copier tout le contenu (Ctrl+A, Ctrl+C).
4. Dans GeoNetwork : Administration > Interface utilisateur,
   coller, puis cliquer sur « Sauver la configuration ».
5. Page publique : Ctrl+F5, vérifier le résultat.
6. Si c'est bon : commit sur GitHub avec un message clair.
   Sinon : annuler la modification.

