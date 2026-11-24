# AGENDA des DECISIONS

## 2026-11-24 : intégrer les facettes INSPIRE et thématique
- Changement : ajout des facettes : "th_thematiques.default" et "th_type.default" dans "search" / "facetConfig" après "resourceType"
- Pourquoi : Pas de possibilité de filtrer avec ces facettes dans la recherche
- Résultat : Non fonctionnel
    

## 2026-11-24 : menu carte retiré
- Changement : suppression de "gn-map-menu" dans header.topCustomMenu
- Pourquoi : la carte est désactivée (map.enabled: false), l'entrée menait nulle part
- Résultat : OK, l'entrée a disparu du menu (pour les sous-catalogues)

## 2026-11-24 : langue par défaut
- Changement : langDetector.default "eng" → "fre"
- Pourquoi : l'interface n'est proposée qu'en français
- Résultat : OK, l'entrée n'a pas de conséquence notable
    
