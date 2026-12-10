# CI05 — Prévision du prix du phosphate de roche

**Étudiant :** EL MORABIT AYMEN · **Code :** 23009362 · **Groupe :** CI  
**Cours :** BD & DS — S7 Commerce international — ENCG Settat — 2026–2027  
**Enseignant :** A. Larhlimi

## Problématique
Peut-on prévoir le prix mensuel du phosphate de roche à un mois avec une erreur inférieure à celle d'une prévision naïve qui reconduit le dernier prix observé ?

## Série étudiée
- Référence : **Phosphate rock, f.o.b. North Africa**
- Unité : USD par tonne métrique (USD/mt)
- Fréquence : mensuelle
- Période du fichier : octobre 2016 à novembre 2026 inclus (122 mois calendaires)
- Source primaire : Banque mondiale, Commodity Price Data (The Pink Sheet), feuille Monthly Prices.

## Organisation du dépôt
- `data/raw/` : données mensuelles et notice de source.
- `docs/` : fiche sujet, références et dictionnaire des données.
- `notebooks/projet_CI05.ipynb` : analyse, préparation, modèles, évaluation et prévision.
- `figures/` : graphiques et métriques générés par le notebook.
- `rapport/` : consignes pour le rapport.
- `presentation/` : plan de la présentation.
- `video/` : consignes pour la démonstration.

## Méthodologie
Le notebook compare une référence naïve (dernier prix observé), une régression Ridge et un Random Forest. Le découpage apprentissage/test est chronologique. Les variables explicatives sont construites uniquement à partir des observations passées. Les métriques sont MAE, RMSE et MAPE.

## Source
Banque mondiale — Commodity Price Data (The Pink Sheet) : https://www.worldbank.org/en/research/commodity-markets  
Classeur mensuel : https://thedocs.worldbank.org/en/doc/74e8be41ceb20fa0da750cda2f6b9e4e-0050012026/related/CMO-Historical-Data-Monthly.xlsx

L'édition du Pink Sheet de décembre 2026 indique 130 USD/mt pour novembre 2026. Les données récentes peuvent être révisées ; conserver la version et la date d'extraction.

## Exécution
```bash
pip install -r requirements.txt
jupyter notebook
```
Ouvrir `notebooks/projet_CI05.ipynb` et exécuter toutes les cellules dans l'ordre.

**Important :** les résultats chiffrés, la conclusion et la prévision finale doivent être repris du notebook exécuté. Aucun score n'est annoncé dans ce README avant cette vérification.
