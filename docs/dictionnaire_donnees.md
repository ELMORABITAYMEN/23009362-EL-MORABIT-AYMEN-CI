# Dictionnaire des données

| Champ | Type | Signification |
|---|---|---|
| period | texte YYYY-MM | Mois de référence |
| value | numérique | Prix mensuel |
| unit | texte | USD/metric ton |
| region | texte | Champ de référence tel qu'indiqué dans le CSV |
| source | texte | Source identifiée dans le CSV |

Dans le notebook, `period` est converti en date mensuelle et `value` en variable numérique `price_usd_tonne`. La cible est le prix du mois courant. Les variables explicatives sont des retards et moyennes mobiles calculés uniquement sur les mois précédents.
