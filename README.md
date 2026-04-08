# Prédiction du prix d'un logement

#### Objectif :

Projet de Data Science en python, visant à prédire le prix d'un logements en fonction de ses caractéristiques(surface habitables, nombre de pièces, vue, ville...).

#### Source des données : 

Kaggle : http://kaggle.com/datasets/shree1992/housedata

4600 logements.

18 variables de base.


#### Structure du projet : 

Prédiction Prix immo/

└── code/

    ├── data.csv
    
    ├── 01_exploration_des_donnees.ipynb
    
    ├── 02_nettoyage_donnees.ipynb
    
    ├── 03_description_visualisation.ipynb
    
    └── 04_modelisation.ipynb


# Etapes du Projet : 

#### Etape 1 Exploration des données : 

Première analyse, je repère les colonnes inutiles, les erreurs (logements à 0$), le prix maximum ainsi que les types de mes variables.

#### Etape 2 Nettoyage des données : 

Je supprime les logements inférieurs à 50 000$ afin de ne pas fausser les résultats, je récupère la date qui était un string afin de la séparé en année et en mois pour pouvoir mieux exploiter ces données, je supprime les colonnes inutiles (date, street, statezip, country) et enfin j'associe à chaque ville un nombre afin de pouvoir manipuler ces dernières dans les futurs méthodes.

#### Etape 3 Description et Visualisation des données : 

- Histogramme du prix : distribution hétérogène des prix, majorité des logements entre 50 000 $ et 300 000 $
- Corrélations avec le prix : sqft_living (surface habitable) est la variable la plus corrélée (0.45)
- Nuage de points prix en fonction de la surface : tendance croissante mais relation non parfaitement linéaire, présence d'exception (maison à plus de 2 000 000 $)

#### Etape 4 Modélisation

Séparation entraînement / test

Les données sont divisées en deux parties : 80% pour entraîner les modèles, 20% pour les évaluer.

Cette séparation est essentielle pour mesurer honnêtement la performance des modèles. Si on évaluait un modèle sur les mêmes données qu'il a utilisées pour apprendre, il aurait simplement mémorisé les réponses sans vraiment généraliser. En lui présentant des logements qu'il n'a jamais vus lors de l'évaluation, on s'assure qu'il est capable de prédire le prix de n'importe quelle nouvelle maison.
Séparation : 80% entraînement / 20% test

**Choix des modèles**

Deux modèles sont comparés pour identifier le plus performant:

- Régression linéaire : modèle simple et interprétable, bon point de départ pour établir une baseline
- Random Forest : modèle plus complexe basé sur un ensemble d'arbres de décision, capable de capturer des relations non-linéaires entre les variables et le prix

**Régression linéaire**

Modèle de la forme : prix = b + Σ aᵢxᵢ

Le modèle cherche les coefficients qui minimisent l'écart entre les prix prédits et les vrais prix.

Résultats : 
- MAE = 138 111 $
- RMSE = 191 233 $
- R² = 0.56

**Random Forest**

Ensemble de 100 arbres de décision entraînés sur des sous-échantillons aléatoires, dont on fait la moyenne des prédictions.

Résultats : 
-MAE = 108 415 $
- RMSE = 165 422 $
- R² = 0.67

Le Random Forest est plus performant car il capture des relations non-linéaires entre les variables et le prix.

#### Outils utilisés : 
- Python 
- pandas
- matplotlib
- scikit-learn
- numpy

#### Conclusion

Le Random Forest obtient un R² de 0.67, ce qui signifie qu'il explique 67% des variations de prix. La surface habitable (`sqft_living`) est la variable la plus influente sur le prix.













