---
slug: data-analyst
titre: "Prix de l'immobilier dans l'Hérault"
ordre: 3
categorie: 'Analyse et BI'
famille: analyse
resume: "Cinq ans de ventes immobilières de l'Hérault (Demandes de valeurs foncières, 412 496 lignes brutes) nettoyées règle par règle sous DuckDB, puis ramenées à des prix médians au m² avec intervalles de confiance. Le résultat se lit dans un rapport Power BI dont les 20 mesures DAX sont contrôlées contre le SQL, dans une démo Streamlit qui tourne dans le navigateur, et par un assistant Claude qui répond en langage naturel à partir de ces 20 mesures."
statut: publie
motif: bars
stack: ['Python', 'DuckDB', 'SQL', 'pandas', 'Power BI', 'DAX', 'TMDL', 'Claude (API)', 'Streamlit', 'stlite', 'uv']
liens:
  github: 'https://github.com/yzasmin/dvf-herault-immobilier'
  demo: 'https://yzasmin.github.io/dvf-herault-immobilier/demo/'
  notebook: 'https://yzasmin.github.io/dvf-herault-immobilier/notebook.html'
teaser: 'video/projets/data-analyst.mp4'
metriques:
  - { label: 'Ventes retenues sur 178 905 mutations', valeur: '105 463' }
  - { label: 'Prix médian au m², appartements, 2025', valeur: '3 483 €' }
  - { label: 'Évolution 2021-2025, appartements (IC 95 % : +8,8 à +11,6 %)', valeur: '+10,2 %' }
  - { label: 'Ventes en 2024 par rapport à 2021', valeur: '-30,9 %' }
  - { label: "Questions de test réussies par l'assistant Claude (Opus 5.5)", valeur: '26/26' }
---

## Contexte et problème

« Est-ce le bon moment pour acheter, et à quel prix dans ma commune ? » Un acheteur ne pose pas cette question
pour la même raison qu'une agence ou qu'une collectivité : arbitrer un achat, fixer un prix de mise en vente,
suivre la tension du marché local. La réponse existe en open data : les Demandes de valeurs foncières (DVF) contiennent toutes
les ventes immobilières enregistrées par la DGFiP.

Elles sont inexploitables telles quelles. Une vente s'étale sur plusieurs lignes (une par local et par nature de
culture du terrain) et la valeur foncière est répétée sur chacune : la sommer compte le prix deux, trois ou dix
fois. Les ventes de garages, de terrains nus et de lots de dix appartements se mélangent aux ventes de logements.
Des prix au m² à 50 euros côtoient des prix à 50 000 euros.

J'ai fait le trajet complet sur le département de l'Hérault, de 2021 à 2025. Chaque retrait du nettoyage est
justifié et compté, chaque indicateur arrive avec son incertitude, et le résultat existe sous deux formes :
un modèle Power BI documenté et une démo publique qui ne demande rien à installer.

## Données

- **Source** : DVF géolocalisées d'Etalab, fichiers départementaux annuels `34.csv.gz`, téléchargés par script et
  jamais commités. Millésimes disponibles au 22/09/2026 : 2021 à 2025 (le serveur conserve cinq années
  glissantes), fichiers publiés le 18/05/2026. Les empreintes SHA-256 des cinq fichiers sont dans
  `results/sources.json`.
- **Volume** : 412 496 lignes brutes, 178 905 mutations, 342 communes ; les ventes retenues vont du 04/01/2021 au
  31/12/2025 (`results/resume.json`).
- **Licence et contraintes** : Licence Ouverte 2.0, assortie des conditions générales d'utilisation DVF
  (art. R. 112 A-3 du Livre des procédures fiscales) : pas de réidentification des personnes, pas d'indexation des
  données par les moteurs de recherche. Conséquences concrètes : aucune vente individuelle n'est publiée, tout est
  agrégé avec un seuil de 30 ventes par commune, et les pages en ligne portent une balise `noindex`.
- **Nettoyage, neuf règles chiffrées** (journal complet dans `results/journal_nettoyage.csv`) : doublons exacts
  (20 254 lignes), nature « Vente » uniquement (16 767 mutations retirées, dont 14 343 ventes en l'état futur
  d'achèvement), valeur foncière positive (156), aucun local commercial dans la mutation (8 414), au moins un
  logement (37 962, la règle la plus lourde : terrains, parkings et caves vendus seuls), un seul logement
  (5 229, faute de pouvoir ventiler un prix global), surface bâtie entre 9 et 1 000 m² (19), puis prix au m²
  aberrants (4 891). Il reste 105 463 ventes, soit 58,9 % des mutations.
- **Règle des aberrants** : bornes de Tukey (Q1 - 1,5 IQR ; Q3 + 1,5 IQR) appliquées au logarithme du prix au
  m², par type de bien et par année. Sans logarithme, la borne basse serait négative et ne retirerait rien ; avec,
  90 % des retraits (4 405 sur 4 891) se font par le bas, là où se trouvent les cessions entre proches, les parts
  indivises et les erreurs de surface.
- **Biais assumés** : pas de VEFA donc pas de marché du neuf, pas de caractéristiques qualitatives (étage, état,
  DPE, vue), terrain inclus dans le prix des maisons, prix nominaux.

## Approche

1. Le téléchargement est scripté (`scripts/telecharger.py`) : il lit l'index du serveur pour découvrir les
   millésimes et écrit un manifeste avec taille et empreinte.
2. Le nettoyage et l'agrégation à la mutation se font en SQL DuckDB, lu directement dans les `.csv.gz`, mémoire
   limitée à 600 Mo. Chaque règle est un pas séparé, compté avant et après.
3. Le modèle en étoile alimente le rapport Power BI : `fait_ventes` (105 463 lignes), `dim_date`, `dim_commune`,
   `dim_type_bien`, exportés en Parquet, et un projet Power BI versionnable (`.pbip`) dont le modèle sémantique est
   écrit en TMDL et les 20 mesures DAX générées depuis `powerbi/mesures.dax`, ouvert et actualisé dans Power BI
   Desktop 2.157.1354.0.
4. Les indicateurs sont calculés sur ce modèle, avec les mêmes définitions que les mesures DAX : médianes par
   année, type et commune, volumes, évolutions, seuil de publication à 30 ventes.
5. Chaque médiane et chaque évolution reçoit un intervalle de confiance à 95 % par bootstrap (2 000
   rééchantillons, graine fixée), calculé par lots de 100 pour tenir dans la mémoire disponible.
6. Côté livraison : un notebook exécuté de bout en bout, quatre graphiques, et la démo Streamlit publiée via
   stlite (Streamlit compilé en WebAssembly) sur GitHub Pages, donc sans serveur ni compte tiers.
7. Ajouté le 01/12/2026 : un assistant conversationnel (`assistant/`) répond aux questions posées en français. Claude
   reçoit les 20 mesures lues dans le fichier TMDL du modèle et compose une requête : des mesures, des axes (année,
   mois, commune, type de bien), des filtres et un tri. Il n'écrit ni SQL ni DAX. Un moteur Python calcule ces mesures
   sur les tables du modèle, en lecture seule, renvoie à Claude les valeurs déjà formatées comme dans Power BI, et
   donne à l'utilisateur la requête DAX équivalente, qu'il peut coller dans Power BI Desktop pour vérifier le chiffre.

## Choix techniques

| Choix                                              | Plutôt que                                | Pourquoi                                                                                                                                                         |
| -------------------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DuckDB sur les `.csv.gz`                           | pandas en mémoire                         | 412 496 lignes lues sans décompression sur disque, avec `memory_limit='600MB'` sur un poste où il reste souvent moins de 1 Go libre                              |
| Analyse à la mutation                              | analyse ligne à ligne                     | La valeur foncière est répétée sur chaque ligne d'une mutation : agréger d'abord évite de compter un prix plusieurs fois                                         |
| Médiane et quartiles                               | moyenne                                   | La distribution du prix au m² a une longue queue à droite : la moyenne 2025 (3 602 €/m² pour les appartements) dépasse la médiane (3 483 €/m²)                   |
| IQR sur le log du prix au m²                       | bornes fixes en euros                     | Une borne fixe vieillit mal et dépend du type de bien ; le log symétrise la distribution et rend la règle comparable d'une année à l'autre                       |
| Seuil de 30 ventes par commune                     | publier toutes les communes               | Une médiane sur 5 ventes n'est pas un indicateur ; le seuil laisse 25 communes sur 143 pour les appartements 2025, mais 93 % des ventes                          |
| stlite sur GitHub Pages                            | Streamlit Community Cloud                 | Démo publique sans compte tiers ni serveur à maintenir, hébergée dans le même dépôt que le code                                                                  |
| Projet Power BI `.pbip` (modèle TMDL)              | fichier `.pbix` binaire                   | Le modèle et les mesures sont du texte : relecture, diff et génération depuis `mesures.dax`, une seule définition des mesures dans le dépôt                      |
| Mesures DAX contrôlées contre le SQL               | croire le rapport sur parole              | Les 20 mesures sont interrogées dans le moteur de Power BI puis comparées au même calcul DuckDB : 129 comparaisons, aucune différence                            |
| Claude choisit parmi les mesures du modèle         | Claude écrit sa propre requête SQL ou DAX | Une mesure validée dans le rapport n'est jamais recalculée autrement, et le schéma de l'outil refuse toute mesure absente du fichier TMDL                        |
| Moteur Python qui reproduit les mesures DAX        | interroger Power BI Desktop ouvert        | L'assistant tourne sans Power BI ni licence ; les tests recalculent chaque valeur renvoyée par Power BI Desktop pour les quatre requêtes de contrôle, sans écart |
| Réponses de Claude enregistrées avec une empreinte | rappeler l'API à chaque test              | L'évaluation se rejoue sans clé ni coût, et un test échoue si les instructions, le catalogue des mesures ou un résultat ont changé depuis                        |

## Résultats et métriques

![Prix médian au m² dans l'Hérault de 2021 à 2025, appartements et maisons, avec intervalle de confiance](/images/projets/data-analyst/prix-m2-herault.png)

Le prix médian au m², tous logements, part de 3 006,67 € en 2021, culmine à 3 355,77 € en 2023 et retombe à
3 301,08 € en 2025 : la hausse s'arrête au milieu de la période. Sur cinq ans, cela donne +10,2 % pour les
appartements (IC 95 % : +8,8 % à +11,6 %) et +7,5 % pour les maisons (+6,0 % à +9,1 %). Ces pourcentages sont en
euros courants : la chaîne n'intègre aucun indice de prix, donc l'évolution en euros constants est plus faible, et
je ne peux pas dire de combien.

Les volumes, eux, ont bougé beaucoup plus que les prix : 24 809 ventes retenues en 2021, 17 147 en 2024 (-30,9 %),
puis 19 453 en 2025 (+13,4 %). Après ce rebond, le nombre de ventes reste loin de celui de 2021, alors que le prix
médian est repassé au-dessus.

![Nombre de ventes retenues par année et par type de bien](/images/projets/data-analyst/volumes-annuels.png)

Le haut du classement est littoral, et Montpellier n'y figure pas. En 2025, parmi les 25 communes publiables pour
les appartements, La Grande-Motte est à 5 232 €/m² et Palavas-les-Flots à 4 895 €/m², contre 1 833 €/m² à Béziers,
soit un rapport de 2,9 entre les extrêmes. Montpellier (3 425 €/m²) n'est que 17e, dépassée par Sète
(3 497 €/m²), qui était 277 €/m² en dessous en 2021 (2 898 contre 3 175 €/m²).

![Prix médian au m² des appartements à Montpellier, Sète et Béziers de 2021 à 2025](/images/projets/data-analyst/trois-villes.png)

**Les communes les moins chères sont celles qui ont le plus augmenté.** Corrélation de rang de Spearman
-0,61 [-0,71 ; -0,47] pour les appartements (22 communes) et -0,25 [-0,38 ; -0,13] pour les maisons (82 communes),
le prix de départ et le dénominateur de l'évolution étant estimés sur deux moitiés disjointes des ventes de 2021
(200 tirages, `results/rattrapage_split_sample.csv`). Ce détour est nécessaire : la corrélation brute entre le prix
de 2021 et l'évolution `prix_2025 / prix_2021 - 1` (-0,65 et -0,32) fait apparaître le prix de 2021 dans les deux
variables, au numérateur de l'une et au dénominateur de l'autre. Ce couplage mathématique suffit à produire une
corrélation négative par le seul bruit d'échantillonnage, et un test de permutation ne l'écarte pas, puisqu'il
détruit justement le couplage qu'il faudrait tester. Estimer les deux quantités sur des ventes disjointes rend les
bruits indépendants, et la corrélation reste négative sur les 200 tirages.

Le rapport Power BI affiche les mêmes chiffres. Le projet `.pbip` ouvert dans Power BI Desktop 2.157.1354.0 charge
les 105 463 ventes et évalue ses 20 mesures DAX ; interrogées directement dans le moteur puis comparées au même
calcul en SQL, elles donnent 129 comparaisons, 15 mesures, 10 contextes de filtre et aucune différence (écart
relatif maximal 4,8e-14, soit l'arrondi des flottants).

![Le rapport Power BI ouvert dans Power BI Desktop : cartes, courbe des prix, volumes et tableau par année](/images/projets/data-analyst/rapport-power-bi.png)

L'assistant a été évalué le 01/12/2026 sur 26 questions que j'ai rédigées (`assistant/questions.json`). Pour les 20
questions chiffrées, la réponse attendue vient des sorties de Power BI Desktop ou du pipeline SQL, jamais du moteur
évalué. Les 6 autres sortent du périmètre (loyers, logement social, Lyon, 2027, terrains à bâtir, adresse d'une
vente) et l'assistant doit refuser d'y répondre. Une réponse chiffrée est comptée juste quand toutes les valeurs
attendues y figurent au format de Power BI (`results/assistant/evaluation_claude-opus-5-5.json` et
`evaluation_claude-haiku-5-5.json`).

| Modèle           | Réponses chiffrées justes | Refus corrects | Délai médian | Coût moyen par question |
| ---------------- | ------------------------- | -------------- | ------------ | ----------------------- |
| Claude Opus 5.5  | 20 sur 20                 | 6 sur 6        | 4,0 s        | 0,027 $                 |
| Claude Haiku 5.5 | 19 sur 20                 | 6 sur 6        | 3,4 s        | 0,0007 $                |

L'erreur de Haiku porte sur « l'évolution du prix médian entre 2021 et 2025 ». Il a filtré les deux années à la
fois, si bien que la médiane porte sur 2021 et 2025 réunies et que l'évolution calculée tombe à 4,3 %, au lieu des
9,8 % que donne 2025 seule. Il a relevé l'incohérence dans sa réponse et n'a donné aucun pourcentage, en citant les
deux prix justes (3 007 € et 3 301 €). Pour un coût environ 38 fois plus faible, Haiku suffirait aux questions
simples d'un usage en libre-service ; les questions composées gagnent à passer par Opus.

Chaque chiffre de cette fiche existe dans `results/` du dépôt (`resume.json`, `ind_annee_type.csv`,
`ic_evolutions.csv`, `ind_commune_annee_type.csv`, `chiffres_cles.json`, `rattrapage_split_sample.csv`,
`assistant/`). Dix-huit tests pytest contrôlent l'enchaînement du journal de nettoyage, le respect du seuil de
publication, l'égalité entre les mesures recalculées et les tables d'indicateurs, et, pour l'assistant, la
concordance de son moteur avec Power BI et le rejeu des réponses enregistrées.

![Classement des communes de l'Hérault par prix médian au m² des appartements en 2025](/images/projets/data-analyst/communes-appartements.png)

## Impact métier

Pour un responsable d'agence immobilière qui fixe un prix de mise en vente, ou pour le service habitat
d'une collectivité qui suit la tension du marché, la question est toujours la même : à quel prix au m² se
situe vraiment une commune cette année, et sur combien de ventes repose ce chiffre.

- **Mesuré** : 105 463 ventes de logements sur cinq ans et 342 communes du département passent dans la
  chaîne ; au seuil de 30 ventes, 83 communes restent publiables pour les maisons en 2025 et 25 pour les
  appartements (`results/resume.json`, `results/couverture_communes.csv`).
- **Mesuré** : la chaîne se rejoue en environ 1 min 30 sur un portable ordinaire, téléchargement exclu
  (`scripts/pipeline.py`). À chaque nouvelle publication DVF, les indicateurs sont refaits le jour même.
- **Mesuré** : les 20 indicateurs du rapport Power BI ont été comparés au même calcul SQL sur
  129 combinaisons, sans aucune différence (`results/concordance_dax_powerbi.csv`), donc un chiffre montré
  en réunion se retrace jusqu'à sa source.
- **Estimé, au conditionnel** : en supposant qu'un analyste mette une demi-journée à refaire ce
  dédoublonnage et ces médianes à la main à chaque millésime, ordre de grandeur courant dans un service
  d'études, la chaîne ramènerait ce travail à une minute et demie de calcul, plus la relecture.
- **Mesuré** : un chargé d'études peut aussi poser sa question en français sans ouvrir le rapport. Sur 26 questions
  de test, l'assistant fondé sur Claude Opus 5.5 donne les 20 réponses chiffrées justes et refuse les 6 questions
  hors périmètre, pour 0,027 $ par question en moyenne (`results/assistant/evaluation_claude-opus-5-5.json`).
  Non démontré : aucun utilisateur ne l'a encore essayé en dehors de ce jeu de questions.

## Limites et pistes d'amélioration

- **Le rapport Power BI tient en une page.** Les pages « Communes » et « Comparaison de villes » prévues dans
  `powerbi/MODELE.md` restent à construire. Le fichier `.pbix` n'est pas versionné : il embarquerait les 105 463
  ventes ligne à ligne dans un dépôt public indexable, ce qu'interdisent les conditions d'utilisation DVF suivies
  partout ailleurs dans ce projet ; le `.pbip` contient la définition complète, sans donnée. Enfin, Power BI
  n'accepte pas de chemin relatif vers un fichier local : le dossier des données passe par un paramètre de requête
  à adapter après un clone.
- **DVF ne décrit pas les biens** : ni état, ni étage, ni DPE. Comparer deux communes, c'est comparer des prix et
  des biens en même temps. La suite naturelle est un modèle hédonique (prix expliqué par surface, pièces, terrain,
  commune, année) pour isoler l'effet de localisation.
- **Prix nominaux** : ajouter l'indice des prix à la consommation de l'INSEE donnerait des évolutions en euros
  constants, plus honnêtes à lire.
- **59 % des mutations conservées** : le neuf (VEFA) et les ventes en bloc sont hors périmètre, alors qu'ils pèsent
  sur l'offre réelle. Les traiter demanderait une méthode de ventilation des prix par lot.
- **Périmètre DVF** : l'Alsace, la Moselle et Mayotte ne sont pas couvertes par ces fichiers (livre foncier propre) ;
  l'Hérault l'est intégralement. La publication est semestrielle, avec plusieurs mois de décalage et des mutations
  qui peuvent s'ajouter rétroactivement sur les années passées.
- **Assistant** : 26 questions écrites par moi ne disent rien des formulations que je n'ai pas prévues ; il faudrait
  un jeu de questions posées par de vrais utilisateurs. Le moteur recalcule les 20 mesures actuelles en Python, donc
  une mesure ajoutée dans Power BI n'est proposée à Claude qu'une fois son calcul écrit et testé. Seuls des agrégats
  partent vers l'API, mais la mesure « Prix m² médian » d'une commune qui n'a qu'une vente donne le prix de cette
  vente : le seuil de 30 ventes ne s'applique qu'à la mesure « publiable », dans l'assistant comme dans le modèle. Il
  faudrait masquer les médianes calculées sur moins de 30 ventes avant tout envoi. Enfin, l'assistant demande une clé
  d'API et ne figure donc pas dans la démo publique. Prochaine étape pour Haiku : préciser dans la description de
  l'outil qu'une évolution se lit sur la seule année d'arrivée, puis relancer l'évaluation.
- **Démo** : stlite télécharge Python dans le navigateur (environ 30 Mo au premier accès). C'est le prix d'une démo
  publique sans serveur ; une version hébergée classique démarrerait plus vite mais demanderait un compte tiers.
