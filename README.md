# CI05 – Prévision du prix du phosphate de roche

**Étudiant :** EL MORABIT AYMEN · **Code Apogée :** 23009362 · **Groupe :** CI  
**Cours :** BD & DS – S7 Commerce international – ENCG Settat – 2026-2027  
**Enseignant :** A. Larhlimi

## Problématique
Peut-on prévoir le prix mensuel du phosphate de roche à un mois mieux qu'en supposant qu'il reste identique au mois précédent ?

L'étude porte sur la référence **Phosphate rock, f.o.b. North Africa**, exprimée en USD par tonne métrique (USD/mt).

## Source et période
- Source primaire : Banque mondiale, Commodity Price Data (The Pink Sheet), feuille Monthly Prices.
- Page officielle : https://www.worldbank.org/en/research/commodity-markets
- Classeur mensuel : https://thedocs.worldbank.org/en/doc/74e8be41ceb20fa0da750cda2f6b9e4e-0050012026/related/CMO-Historical-Data-Monthly.xlsx
- Période : octobre 2016 à octobre 2026 inclus, soit 121 mois calendaires. Le notebook vérifie le nombre d'observations réellement disponibles.
- Licence annoncée : CC BY 4.0 ; attribution à la Banque mondiale.

## Méthode
1. Télécharger la série mensuelle et vérifier les dates/valeurs.
2. Réaliser une analyse descriptive et des graphiques.
3. Créer des variables retardées et moyennes mobiles calculées uniquement à partir du passé.
4. Comparer une référence naïve (prix du mois précédent) à un modèle Random Forest.
5. Évaluer sur les derniers mois selon un découpage chronologique, avec MAE, RMSE et MAPE.
6. Produire une prévision indicative du mois suivant.

## Exécution
Installer les dépendances : pip install -r requirements.txt  
Ouvrir notebooks/projet_CI05.ipynb dans Google Colab ou Jupyter et exécuter toutes les cellules. Le notebook télécharge le classeur officiel, crée le CSV dans data/raw et enregistre les graphiques dans figures.

## Livrables
Le notebook et les documents de cadrage sont fournis. Le rapport PDF, les diapositives et la vidéo doivent être finalisés après exécution et vérification des résultats. Aucun score de performance n'est inventé dans le dépôt.
