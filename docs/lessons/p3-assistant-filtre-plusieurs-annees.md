Un modèle de langage qui filtre plusieurs années à la fois change le sens des mesures « N-1 » et « Évolution » : le dire dans la description de l'outil.

# Assistant DVF : une évolution se lit sur l'année d'arrivée seule

- Symptôme (évaluation du 01/12/2026, Claude Haiku 5.5, question q12) : pour « l'évolution entre 2021 et 2025 », la
  requête filtre `annees: [2021, 2025]`. La mesure « Évolution depuis 2021 % » compare alors la médiane de 2021 et
  2025 réunies à celle de 2021 et donne 4,3 % au lieu de 9,8 %. Opus 5.5 filtre 2025 seule et répond juste.
- Ce n'est pas un défaut du moteur : d'après la formule DAX (non exécutée dans Power BI pour ce cas), Power BI
  renverrait le même 4,3 % dans ce contexte de filtre
  (`MAX(dim_date[annee])` vaut 2025, `MEDIAN` porte sur les deux années).
- Piste retenue, non appliquée : ajouter à la description de l'outil qu'une évolution se lit en filtrant la seule
  année d'arrivée. Toute modification de la description invalide les réponses enregistrées (l'empreinte couvre les
  outils), donc il faut relancer l'évaluation des deux modèles, environ 0,72 $.
