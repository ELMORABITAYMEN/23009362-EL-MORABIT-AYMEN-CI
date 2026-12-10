# Rapport de projet — CI05
## Prévision du prix du phosphate de roche

**EL MORABIT AYMEN — ENCG Settat — Commerce International — S7 — 2026/2027**

> Version de travail : compléter les sections « Résultats » et « Conclusion » après exécution du notebook. Ne pas remplacer les champs à compléter par des estimations non vérifiées.

## Résumé
Ce projet étudie la prévision mensuelle du prix du phosphate de roche, référence FOB Afrique du Nord, en USD par tonne métrique. Il compare une prévision naïve fondée sur le dernier prix observé à deux modèles de régression : Ridge et Random Forest. L'évaluation repose sur un découpage chronologique et les métriques MAE, RMSE et MAPE.

## 1. Contexte et problématique
Le phosphate de roche constitue une matière première importante pour la fabrication des engrais. L'évolution de son prix est susceptible d'affecter les coûts d'approvisionnement et les décisions commerciales. La question étudiée est la suivante : un modèle fondé sur l'historique mensuel peut-il faire mieux qu'une reconduction du dernier prix observé ?

## 2. Données
Source primaire : Banque mondiale, Commodity Price Data (The Pink Sheet), feuille Monthly Prices, série Phosphate rock. Référence : Phosphate rock, f.o.b. North Africa. Unité : USD/mt, prix nominaux. Période : octobre 2016 à novembre 2026 inclus, sous réserve du contrôle du fichier.

## 3. Préparation et exploration
Présenter le nombre réel d'observations, les dates extrêmes, les éventuels mois absents, les statistiques descriptives et les deux graphiques exploratoires générés par le notebook. Expliquer tout traitement réalisé ; aucune interpolation automatique n'est appliquée.

## 4. Méthodologie
Les variables explicatives sont les retards 1, 2, 3, 6 et 12 mois ainsi que les moyennes mobiles sur 3, 6 et 12 mois, toutes décalées d'un mois. Le découpage apprentissage/test est chronologique (80 % / 20 %). Les modèles comparés sont : naïf (lag 1), Ridge et Random Forest.

## 5. Résultats
Insérer le tableau MAE, RMSE et MAPE exporté par le notebook. Ajouter le graphique des prévisions sur la période de test. Identifier le modèle le plus performant selon la MAE et vérifier s'il dépasse la référence naïve.

**Tableau des résultats : à insérer après exécution.**

## 6. Discussion
Analyser les périodes où les prévisions s'écartent le plus des valeurs observées. Discuter les ruptures de tendance et la limite d'un modèle qui utilise uniquement l'historique des prix. Ne pas confondre une bonne performance sur l'échantillon de test avec une garantie de précision future.

## 7. Prévision du mois suivant
Insérer la date de la dernière observation, le mois prévu, la prévision Random Forest et la référence naïve affichées par le notebook. Préciser qu'il s'agit d'une prévision ponctuelle indicative.

## 8. Limites
Échantillon limité ; prix nominaux ; absence de variables externes ; changements structurels possibles ; révisions de la source ; test à un pas et non prévision multi-périodes.

## Conclusion
Répondre à la problématique en s'appuyant explicitement sur les métriques réellement calculées. Si aucun modèle ne dépasse le naïf, le dire clairement : ce résultat est lui-même pertinent.

## Références
Banque mondiale, Commodity Price Data (The Pink Sheet), Monthly Prices, série Phosphate rock. https://www.worldbank.org/en/research/commodity-markets
