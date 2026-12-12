# Repérer les passoires thermiques à Paris

Modèle de classification qui estime, à partir de la seule fiche d'un appartement, le risque qu'il soit une **passoire thermique** (DPE F ou G). Le but est d'aider un gestionnaire de plus de 1 000 appartements à décider **quels logements faire diagnostiquer en premier**. Depuis 2025, un logement classé G ne peut plus être loué, et F suivra en 2028.

**Projet individuel**, réalisé par Asmae Baalouky dans le cadre du MSc Data Management (ECE Paris), module de machine learning. Le gestionnaire est un cas d'étude fictif. Les données (30 000 diagnostics DPE réalisés à Paris en 2026) ont été fournies pour l'exercice.

**Outils :** Python, Pandas, scikit-learn (Pipeline, ColumnTransformer, régression logistique, validation croisée), Matplotlib, joblib

## Démarche

1. **Inspection et qualité des données :** valeurs manquantes, valeurs impossibles (hauteur sous plafond de 280 m, surfaces de 2,8 m²), étage mal renseigné, catégories rares.
2. **Doublons :** 2 166 diagnostics recopiés, supprimés pour éviter qu'une copie se retrouve à la fois dans l'apprentissage et dans le test.
3. **Périmètre :** appartements seulement, avec des règles métier sur la surface et la hauteur. Il reste 26 389 logements, dont 21,4 % de passoires.
4. **Pas de fuite de données :** la consommation, les émissions et l'étiquette climat sont exclues, car elles ne sont connues qu'après le diagnostic. Le modèle n'utilise que les 10 informations de la fiche.
5. **Une référence sans modèle :** la règle « immeuble ancien et murs mal isolés ».
6. **Pipeline scikit-learn** (imputation, normalisation, encodage), puis **5 versions comparées** en validation croisée sur 5 blocs.
7. **Choix du seuil de décision** (15 %) selon le compromis rappel / précision, sans regarder le test.
8. **Interprétation** des coefficients et analyse des passoires ratées.
9. **Livraison :** le modèle est enregistré avec joblib et appliqué à deux logements concrets.

## Résultats sur le jeu de test

| | Règle simple | Modèle retenu |
|---|---|---|
| Passoires repérées (rappel) | 88 % | **90 %** |
| Alertes justes (précision) | 30 % | **32 %** |
| Part du parc à diagnostiquer | 64 % | **60 %** |

Le modèle repère un peu plus de passoires que la règle simple, en demandant moins de diagnostics. Les facteurs qui pèsent le plus sont l'isolation des murs, la période de construction et l'énergie de chauffage.

![Part de passoires selon la période de construction](figures/passoires_par_periode.png)

![Matrice de confusion](figures/matrice_confusion.png)

**Limites :** les passoires ratées « ont l'air correctes » sur la fiche (plus grandes, plus récentes). Il manque des informations comme le type d'appareil de chauffage, les travaux réalisés ou l'isolation du toit. Une probabilité ne remplace pas un DPE.

## Contenu du dépôt

| Fichier | Contenu |
|---|---|
| `dpe_passoires_thermiques.ipynb` | Notebook complet, exécuté de bout en bout, avec la note pour la direction à la fin |
| `dpe_paris_2026.zip` | Données (CSV compressé, lu directement par le notebook) |
| `figures/` | Principales figures |

## Lancer le projet

```bash
pip install -r requirements.txt
jupyter notebook dpe_passoires_thermiques.ipynb
```

Puis *Run All*. Le notebook recrée le modèle `modele_passoires_thermiques.joblib`.
