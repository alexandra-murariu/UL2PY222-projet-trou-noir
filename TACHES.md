# Tâches

Cocher une case : remplacer `[ ]` par `[x]`, puis commit (ex. `T09 : horloge statique`).

## S1 — Planification

- [x] **T01** Former le binôme, choisir le sujet
- [x] **T02** Rédiger la problématique et la fiche projet
- [x] **T03** Prototype RK4 pour vérifier la faisabilité
- [x] **T04** Partager la fiche avec l'enseignante, choisir l'outil de suivi (GitHub)
- [ ] **T05** Mettre en place le partage du code + squelette du notebook
  - Fait : notebook, README, `requirements.txt`, `.gitignore`.
  - Reste : créer le dépôt GitHub et l'ouvrir à l'enseignante ; ajouter `docs/fiche_projet.pdf`.
- [ ] **T06** Réunion S1 : valider sujet et problématique

## S2 — Modèle et premier scénario

- [x] **T07** Mise en équation : métrique, géodésiques, unités relatives, chaque formule avec sa référence (§ 1)
- [ ] **T07b** Bibliographie complète, demandée pour S2
  - Fait : 9 références à la fin du notebook.
  - Reste : vérifier les références [2], [6], [8] et [9] dans les sources.
- [ ] **T07c** Compléter la description physique du sujet (§ 1.1 Métrique de Schwarzschild)
  - Expliquer ce qu'est une métrique.
  - Partir du déplacement élémentaire en coordonnées polaires.
  - Expliquer le passage de dl à ds.
  - Expliquer les différents paramètres de l'équation.
- [ ] **T08** Fonction RK4 générique, testée sur un oscillateur harmonique (§ 2.1, cellule `TODO`)
- [ ] **T09** Horloge statique : dτ/dt en fonction de r/M (§ 3, cellule `TODO`)
- [x] **T10** Orbite circulaire (r = 6,5M à 50M), comparaison à l'analytique (§ 4)
- [x] **T11** Validation : conservation de E et L, convergence en h⁴ (§ 8)
  - Fait : E conservé à < 10⁻¹² (orbite circulaire, orbite elliptique, chute libre) ; pente 4 sur l'orbite elliptique et sur la chute libre (§ 5.2).
  - Note : l'orbite exactement circulaire ne permet pas de mesurer la convergence (RK4 la reproduit exactement) ; on utilise une orbite elliptique.
- [x] **T12** Réunion S2 : point d'avancement

## S3 — Chute libre, Interstellar, GPS

- [ ] **T12b** Terminer les tâches de S2 encore en cours
- [x] **T13** Chute libre radiale : τ vs t jusqu'à l'horizon (§ 5)
  - Fait : prototype pour r₀ = 10M (S1).
  - Fait : pas proportionnel à r − 2M près de l'horizon (le dernier pas sautait sous r = 2M) ; plusieurs r₀ de 3M à 50M (§ 5.1) ; convergence en h⁴ (§ 5.2) ; effet de ε, t ≈ −2M ln ε (§ 5.3).
- [x] **T14** Interstellar : facteur maximal en orbite stable vs 61 000 (§ 6)
  - Fait : calcul du facteur du film et du plafond √2 (S1).
  - Fait : figure dt/dτ (statique, orbite, chute libre) et conclusion (§ 6.1) : 61 000 seulement à ≈ 80 m de l'horizon de Gargantua, en statique.
- [ ] **T15** Application à la Terre : avance des horloges GPS (§ 7)
  - Fait : calcul de l'avance (+38,5 µs/jour).
  - Reste : figure de l'avance en fonction de l'altitude (cellule `TODO`).
- [ ] **T16** Figures finales homogènes
- [ ] **T17** Réunion S3 : valider les résultats

## S4 — Synthèse

- [ ] **T18** Rédiger le compte-rendu (notebook)
  - Reste : conclusion (§ 9), relecture ; supprimer la note « Reste à faire » en haut du notebook.
- [ ] **T19** Références et citation de tout code externe
- [ ] **T20** Diaporama de l'oral
- [ ] **T21** Réunion S4 et répétition chronométrée

## S5 — Restitution

- [ ] **T22** Présentation orale devant le groupe
