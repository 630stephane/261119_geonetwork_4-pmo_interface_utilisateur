CONFIGURATION du JSON

Ce projet est co-construit avec Claude, aussi bien sur la méthodologie que sur les avancés techniques. Claude permet d'augmenter ma connaissance en codage (JSON) et n'etant pas développeur, de me proposer un cadre méthodologique. Ainsi de gagner en compétence

# 1. Architecture de travail proposé
## a. arborescence de dossier

geonetwork-ui-config/
├── README.md                  # ce document
├── src/ui-config.jsonc        # source commentée (// en début de ligne)
├── build/ui-config.json       # généré, ne pas éditer
├── scripts/deploy.sh          # validation + envoi via l'API
├── docs/DECISIONS.md          # journal : pourquoi tel réglage
└── docs/BACKLOG.md            # besoins, statut

## b. cycle de travail

Modifier une seule chose dans VS Code.
Vérifier qu'aucune ligne n'est soulignée en rouge.
Tout sélectionner (Ctrl+A), copier (Ctrl+C).
Coller dans la zone de texte de GeoNetwork, puis cliquer sur Enregistrer.
Ouvrir la page publique, faire Ctrl+F5 (rechargement complet) et vérifier le résultat.
Si c'est bon, enregistrer une copie datée. Sinon, annuler la modification.

