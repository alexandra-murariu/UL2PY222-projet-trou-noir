# Dilatation du temps autour d'un trou noir

Projet de modélisation numérique, en binôme : Alexandra Murariu et Benoist Laforge

**Problématique.** Une horloge en orbite stable autour d'un trou noir sans rotation peut-elle retarder autant que sur la planète de Miller d'*Interstellar* (1 h sur place = 7 ans sur Terre), et sinon, quel retard maximal peut-elle atteindre ?

On intègre les géodésiques de Schwarzschild par RK4, en unités relatives (G = c = 1, distances en unités de M), dans deux scénarios : orbite circulaire, puis chute libre radiale. Le même code, appliqué à la Terre, est confronté à l'avance mesurée des horloges GPS.

## Contenu

| Fichier | Rôle |
|---|---|
| `trou_noir_dilatation_temps.ipynb` | Le compte-rendu : formules avec références, code, figures |
| `TACHES.md` | Liste des tâches, cochée au fur et à mesure |
| `requirements.txt` | Bibliothèques Python nécessaires |

## Lancer le notebook

```bash
pip install -r requirements.txt
jupyter notebook trou_noir_dilatation_temps.ipynb
```

## Suivi

- Avancement : `TACHES.md`, mis à jour à chaque séance.
- Les cellules encore à compléter sont marquées `TODO`.


## Références et code externe

La bibliographie complète est à la fin du notebook. Toute formule et toute donnée y renvoient par un numéro entre crochets.

Le squelette initial et le prototype RK4 ont été préparés avec l'aide d'un assistant IA (Claude, Anthropic), puis relus, testés et complétés par le binôme.