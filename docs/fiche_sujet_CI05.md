# Fiche sujet CI05 – Prévision du prix du phosphate de roche

## Question de recherche
Peut-on prévoir le prix du mois suivant avec une précision supérieure à une prévision naïve qui reconduit le prix du mois courant ?

## Application
Phosphate rock, f.o.b. North Africa, prix nominal en USD par tonne métrique, fréquence mensuelle, période octobre 2016 – octobre 2026 inclus.

## Objectifs
1. Décrire l'évolution historique du prix.
2. Repérer tendances, ruptures et périodes de volatilité.
3. Préparer une série temporelle documentée.
4. Construire des variables explicatives à partir des observations passées.
5. Comparer un modèle simple à un modèle d'apprentissage automatique.
6. Évaluer les prévisions sur une période de test chronologique.
7. Discuter les limites d'une série mensuelle relativement courte.

## Évaluation
La prévision naïve utilise le prix observé au mois précédent. Le Random Forest utilise des retards et des moyennes mobiles décalées. Les deux approches sont évaluées sur les mêmes dates de test avec MAE, RMSE et MAPE.

## Précaution
Le découpage respecte l'ordre du temps. Les variables du mois prédit ne doivent contenir aucune information provenant de ce mois ou des mois futurs. Un modèle complexe n'est pas automatiquement meilleur qu'une référence naïve.
