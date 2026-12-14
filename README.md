# Générateur de PDPS SwissRenov

Création des fiches PDPS (passeports digitaux de produits et de services) du projet SwissRenov, pour toutes les catégories du guide G-ACV, alignées sur la note « Normalisation » de la maquette BIM. Version 1.4.0, données KBOB 2009/1:2022 v8.02.

L'outil tient en une seule page : ouvrir `index.html` dans un navigateur. Il fonctionne sans serveur et sans connexion.

## Ce qu'il fait

- **Catégorie et identité** : catégorie de PDPS, type P (produit) ou S (service), catégories et statuts BIM (EXISTANT, A_DEMOLIR, NOUVEAU, TEMPORAIRE, manuel M-BIM), quantité de référence (`SR_Quantites`) et unité déclarée, identifiant `{Type}_{n° IDE}_{texte libre}`.
- **Inventaire en cinq blocs**, rapporté à l'unité déclarée :
  1. composition du produit (couches et produits de mise en œuvre), qui compte la fabrication A1–A3 et l'élimination future C1–C4 ;
  2. énergie et procédés ;
  3. transport complémentaire A4 ;
  4. élimination de l'existant A5.1 ;
  5. autre flux, pour une valeur Rechner ou PDPS saisie à la main.
- **Masses** : masse volumique KBOB proposée selon l'unité de saisie. Quand la KBOB donne une plage (laine de roche, EPS…), l'utilisateur doit choisir une valeur. Une valeur hors KBOB demande une justification.
- **Contrôles** : masse des matériaux comparée à la masse surfacique déclarée, cadres de fenêtre KBOB v8 (séries 2 et 7), phase et donnée incohérentes, champs manquants.
- **Mes fiches** : les fiches restent dans le navigateur. On peut les filtrer, les trier, les dupliquer en variante (paramètre d'épaisseur e) et les exporter en lot (.zip).
- **Fiche PDPS** : fiche A4 en PDF ou HTML. Le PDF emporte la saisie en pièce jointe (`pdps.json`).
- **Ouvrir** :
  - une fiche du générateur, en JSON ou en PDF ;
  - un PDPS du calculateur fenêtre SwissRenov : JSON PDPS, lot JSON ou fiche PDF de la version 1.2.1 ou suivante. L'inventaire par UD est repris ligne par ligne, avec les mêmes résultats.
- **Exports** : PDPS en JSON (format `swissrenov.pdps` 1.0, commun avec le calculateur fenêtre) et en CSV, inventaire en EcoSpold 1, résultats à copier dans un tableur.

Les phases suivent le guide G-ACV : fin de vie (présent) A5.1, fabrication A1–A3, transport complémentaire A4, élimination (future) C1–C4. Pas de module D.

## Contenu du dépôt

| Chemin | Contenu |
| --- | --- |
| `index.html` | le générateur complet, identique à la version publiée |
| `donnees/kbob_v802.json` | données KBOB v8.02 utilisées (801 jeux, plus les cadres 05.029–05.032 de la v8.0) |
| `donnees/kbob_plages.json` | plages de masse volumique de la KBOB, pour les jeux sans valeur unique |

## Outil associé

Pour une fenêtre neuve, conservée ou réemployée, le [calculateur fenêtre SwissRenov](https://github.com/mijafro/Swissrenov-Calculateur-Fenetre) tire l'inventaire des dimensions de la fenêtre. Il produit des PDPS au même format, que ce générateur peut ouvrir et compléter.

## Sources principales

- KBOB, *Données des écobilans dans la construction 2009/1:2022*, version 8.02.
- Guide G-ACV SwissRenov ; note « Normalisation » (champs PDPS, catégories et statuts BIM) ; manuel M-BIM v1.0.
- SIA 2032:2020 ; RICS, *Whole life carbon assessment for the built environment*, 2e éd. (sous-module A5.1) ; EN ISO 6946.

La documentation complète (méthode, contrôles, corrections par rapport au calculateur Excel v2.0, glossaire) se trouve dans la page, sous le bouton Documentation.

## Mentions légales

© 2026 HEIG-VD, Institut des énergies (IE). Tous droits réservés. Toute reproduction ou diffusion de l'outil, totale ou partielle, est soumise à l'accord de l'éditeur.

Flagship SwissRenov, avec le soutien d'Innosuisse.

Contact : Mija Frossard, Institut des énergies, HEIG-VD.
