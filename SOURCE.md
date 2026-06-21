# Source des données ROME

## Référentiel
- **Référentiel** : ROME — Répertoire Opérationnel des Métiers et des Emplois
- **Version** : ROME 4.0, version 61 (« 26M06 »)
- **Date de publication de la version** : 15/06/2026 (date de validation : 27/04/2026)
- **Producteur / attribution** : France Travail (ex-Pôle emploi)

## Licence
- **Licence Ouverte 2.0** (Etalab).
- Réutilisation libre, y compris commerciale, sous réserve de **mention de la paternité** :
  source « France Travail » et de la date de la version.

## URLs sources
- Jeu de données data.gouv.fr :
  https://www.data.gouv.fr/datasets/repertoire-operationnel-des-metiers-et-des-emplois-rome
  (identifiant : `58da857388ee384902e505f5`)
- Fichier « Arborescence principale » (XLSX, archivé ici sous
  `rome-arborescence-principale-juin-2026.xlsx`) :
  https://www.francetravail.org/files/live/sites/peorg/files/documents/Statistiques-et-analyses/Open-data/ROME/rome-arborescence-principale-juin-2026.xlsx
- Export complet officiel (ZIP de fichiers JSON) — **utilisé pour générer les fichiers normalisés** :
  https://api.francetravail.fr/api-nomenclatureemploi/v1/open-data/json
  - `unix_arborescence_principale_v461.json` → ossature (grands domaines → domaines pro → fiches)
  - `unix_referentiel_appellation_v461.json` → appellations (OGR)

## Date de téléchargement
- **2026-06-20**

## Fichiers produits
- `arborescence.json` — hiérarchie `grand_domaine → domaine_pro → fiche {code, libelle}`.
  - 14 grands domaines, 110 domaines professionnels, **1911 fiches métier**.
- `appellations.json` — `fiche → appellations {code_ogr, libelle}`.
  - **14 301 appellations** rattachées à **532 fiches**. Les autres fiches ROME 4.0
    ne disposent pas (encore) d'appellations OGR rattachées dans l'export officiel.
- `rome-arborescence-principale-juin-2026.xlsx` — fichier officiel brut conservé comme preuve de source.

### Étape 2 — Compétences, savoirs et liens (mêmes version/licence/source, téléchargés le 2026-06-20)
Générés à partir des fichiers contenus dans le même export JSON officiel gratuit
(`https://api.francetravail.fr/api-nomenclatureemploi/v1/open-data/json`, aucun compte requis) :
- `competences.json` — référentiel des compétences (savoir-faire), hiérarchisé
  `domaine → enjeu → objectif → macro-compétence → compétence` (codes `code_ogr` + `code_fonctionnel` + libellés).
  Source : `unix_arborescence_competence_v461.json` + `unix_referentiel_competence_v461.json`.
  - 6 domaines, 506 macro-compétences, 19 462 compétences, + 16 savoir-être professionnels.
- `savoirs.json` — référentiel des savoirs (connaissances) : `code_ogr` + libellé + catégorie + sous-catégorie.
  Source : `unix_referentiel_savoir_v461.json`. **15 627 savoirs.**
  Les savoir-faire ne sont pas dupliqués ici : ils correspondent aux compétences de `competences.json`.
- `fiche_competences.json` — liens fiche métier ↔ compétences/savoirs (codes OGR uniquement).
  Source : `unix_fiche_emploi_metier_v461.json`. Pour chaque fiche : `macro_competences` (déduites via le
  référentiel), `competences`, `savoir_etre_professionnel`, `savoirs`.

## Notes de traitement
- L'export JSON source est encodé en **CP1252/Latin-1** ; il a été ré-encodé en **UTF-8** propre.
- Aucun code ni libellé n'a été inventé : contenu strictement issu des fichiers officiels.
- Le champ source `libelle_nature` du référentiel compétences contient un mojibake (« CompÃ©tence ») ;
  la distinction macro-compétence / compétence est dérivée de la **structure** (présence de `code_macro_comp`)
  et de la hiérarchie de l'arborescence, qui couvre exactement les 506 macros et 19 462 compétences du référentiel.
- Les macro-compétences par fiche sont **déduites** (jointure officielle compétence → `code_ogr_macro_comp`),
  pas inventées ; 0 lien cassé sur les 19 462 compétences.
- Validation : tous les codes fiche respectent le format **1 lettre + 4 chiffres** (`^[A-Z][0-9]{4}$`),
  et la liste des codes de l'arborescence correspond exactement au référentiel des codes ROME (1911 codes).
- Hors périmètre : **salaires** (non récupérés). Le site (`app/`) n'est pas touché.
