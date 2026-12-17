# Générateur de PDPS SwissRenov

Création des fiches PDPS (passeports digitaux de produits et de services) du projet SwissRenov, pour toutes les catégories du guide G-ACV, alignées sur la note « Normalisation » de la maquette BIM. Version 1.10.0, données KBOB 2009/1:2022 v8.02, aligné sur le guide G-ACV v6 (décembre 2026).

L'outil tient en une seule page : ouvrir `index.html` dans un navigateur. Il fonctionne sans serveur et sans connexion.

## Ce qu'il fait

- **Catégorie et identité** : catégorie de PDPS, type P (produit) ou S (service), catégories et statuts BIM (EXISTANT, A_DEMOLIR, NOUVEAU, TEMPORAIRE, manuel M-BIM), quantité de référence (`SR_Quantites`) et unité déclarée, identifiant `{Type}_{n° IDE}_{texte libre}`.
- **Inventaire en sept blocs**, rapporté à l'unité déclarée ; chaque bloc est lié à un lieu et à un moment, et la phase vient du bloc :
  1. déconstruction de l'existant (A5.1) : dépose, démontage, démolition, énergie des engins, transport et élimination des déposes ;
  2. matériaux mis en place ou conservés : fabrication A1–A3 et élimination future C1–C4 ;
  3. fabrication en usine ou en atelier (A1–A3) : procédés, reconditionnement, stockage, transport vers l'usine ou le stock (A2) ;
  4. transport vers le chantier (A4) ;
  5. mise en œuvre et travaux sur place (A5 ; démontage futur en C1) ;
  6. PDPS de la bibliothèque : une fiche complète de Mes fiches, reprise avec une quantité par UD ;
  7. valeurs d'autres outils : Rechner, PDPS hors de Mes fiches, donnée hors KBOB, avec les trois indicateurs.
- **Masses** : masse volumique KBOB proposée selon l'unité de saisie. Quand la KBOB donne une plage (laine de roche, EPS…), l'utilisateur doit choisir une valeur. Une valeur hors KBOB demande une justification.
- **Contrôles** : masse des matériaux comparée à la masse surfacique déclarée, cadres de fenêtre KBOB v8 (séries 2 et 7), phase et donnée incohérentes, caractéristiques techniques vides, élimination future manquante, valeur Rechner ou PDPS sans les trois indicateurs (GES, NRE, UBP), numéro IDE d'exemple, valeur d'impact issue d'une IA, champs manquants. Une alerte rouge bloque la validation.
- **Mes fiches** : les fiches restent dans le navigateur. On peut les filtrer (y compris par état de la saisie : erreurs, manques, complète), les trier, les dupliquer en variante (paramètre d'épaisseur e), les exporter en lot (.zip) ou les supprimer toutes.
- **Glisser-déposer** : un fichier JSON ou PDF déposé sur la page s'ouvre ; plusieurs fichiers, ou un dépôt dans Mes fiches, sont ajoutés à la liste.
- **Fiche PDPS** : un .zip par fiche, avec la fiche A4 en PDF et le PDPS en JSON. Le PDF emporte la saisie complète : le générateur et le convertisseur d'inventaire peuvent le relire.
- **Ouvrir** :
  - une fiche du générateur, en JSON ou en PDF ;
  - un PDPS du calculateur fenêtre SwissRenov : JSON PDPS, lot JSON ou fiche PDF de la version 1.2.1 ou suivante. L'inventaire par UD est repris ligne par ligne, avec les mêmes résultats.
- **Documents justificatifs** (facultatifs) : PDF, Word ou Excel, plusieurs fichiers ou un dossier entier, joints dans l'onglet 3, Fiche PDPS, au-dessus du bouton de téléchargement (rappel en fin d'onglet Inventaire). Chaque fichier a une empreinte SHA-256, un titre, une version, une diffusion (expert.e SwissRenov seulement ou publique) et les points qu'il justifie. Les fichiers restent dans le navigateur (IndexedDB) ; à l'ouverture d'un dossier, ils sont reliés à leur fiche par l'empreinte, et un fichier modifié ou manquant est signalé.
- **Exports** : PDPS en JSON (format `swissrenov.pdps` 1.2 ; les fiches 1.0 et 1.1 du générateur et du calculateur fenêtre s'ouvrent) et en PDF, un .zip par fiche avec le dossier `<identifiant>_justificatifs` ; résultats à copier dans un tableur. L'inventaire ACV (SimaPro, Brightway, EcoSpold 1) se tire du PDF ou du JSON avec le convertisseur PDPS → inventaire ACV SwissRenov.
- **Catégories** : 13 catégories du G-ACV v6 ; « Poutre ou poteau » se déclare au m³, au kg ou au m² de surface traitée (protection, peinture).

Les phases suivent le guide G-ACV ; dans l'inventaire, elles viennent du bloc : fabrication A1–A3, transport complémentaire A4, activités de chantier A5 (dépose et élimination aujourd'hui de l'existant, montage, pose et mise en œuvre), élimination (future) C1–C4. Pas de module D. Une fiche enregistrée avant la version 1.6.0 est reprise à l'ouverture : la phase A5.1 devient A5 et la masse linéique passe dans les remarques générales.

## Versions

- **1.10.0** (17 décembre 2026) : codes de catégorie BIM à trois lettres (DAL dalle, POU poutre, POT poteau, MUR mur, CHP charpente, FEN fenêtre, POR porte, CVT couverture, DIS système de distribution) ; une fiche aux anciens codes à deux lettres est convertie à l'ouverture (fichier, dossier, Mes fiches) ; format PDPS 1.3. Aucun résultat ne change.
- **1.9.0** (17 décembre 2026) : documents justificatifs (PDF, Word, Excel ; plusieurs fichiers ou un dossier) reliés à la fiche par leur empreinte SHA-256, dans le .zip de la fiche et l'export de Mes fiches, cités sur la fiche PDF ; champ « Version de la fiche » ; format PDPS 1.2. Un texte qui renvoie au justificatif sans justificatif joint met la fiche en « Manques ». Aucune fiche existante ne change de résultat ni d'état.
- **1.8.0** (16 décembre 2026) : inventaire en sept blocs, chacun lié à un lieu et à un moment (déconstruction de l'existant ; matériaux mis en place ou conservés ; fabrication en usine ou en atelier ; transport vers le chantier ; mise en œuvre et travaux sur place ; PDPS de la bibliothèque ; valeurs d'autres outils). La phase vient du bloc ; aucune fiche ne change de résultat. Correctifs du même jour : la masse des matériaux reste juste quand Mes fiches ou la bibliothèque sont ouvertes ; pied de fiche sans date vide.
- **1.7.0** (16 décembre 2026) : onglet Inventaire en six blocs, dans l'ordre du chantier ; « Déconstruction de l'existant » en premier ; nouveau bloc « PDPS de la bibliothèque » (une fiche complète de Mes fiches, reprise avec une quantité par UD, toutes phases ; le JSON donne `pdpsInclus` et l'inventaire repris).
- **1.6.0** (16 décembre 2026) : phase « Activités de chantier » (A5) au lieu de « Fin de vie (présent) » (A5.1) ; fiches « Montage ou démontage » ; champ « Remarques générales » ; masse volumique au lieu de la masse linéique (poutre ou poteau) ; champs de caractéristiques techniques obligatoires (« N/A » si un champ ne s'applique pas) ; format PDPS 1.1.
- **1.5.1** : ouverture de dossiers ; fiches du calculateur fenêtre sans fausses erreurs ; alerte sur les valeurs d'impact issues d'une IA.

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
- SIA 2032:2020 ; RICS, *Whole life carbon assessment for the built environment*, 2e éd. (module A5, figure 2) ; EN ISO 6946.

La documentation complète (méthode, contrôles, corrections par rapport au calculateur Excel v2.0, glossaire) se trouve dans la page, sous le bouton Documentation.

## Mentions légales

© 2026 HEIG-VD, Institut des énergies (IE). Tous droits réservés. Toute reproduction ou diffusion de l'outil, totale ou partielle, est soumise à l'accord de l'éditeur.

Flagship SwissRenov, avec le soutien d'Innosuisse.

Contact : Mija Frossard, Institut des énergies, HEIG-VD.
