# Besoin Client : Gestion et Consolidation des Stocks 

## Contexte  
Une entreprise locale gère ses stocks sous forme de fichiers CSV distincts, chaque fichier représentant une catégorie ou un département. Elle souhaite une solution simple et efficace pour centraliser, exploiter et visualiser ces données via une interface en ligne de commande. 

## Objectifs  
Fournir une application qui permette de :  
1. **Consolider les fichiers CSV** : Intégrer plusieurs fichiers de stocks en une base unique pour simplifier la gestion des données.  
2. **Rechercher rapidement des informations** : Permettre des recherches basées sur des critères comme le nom du produit, la catégorie, le prix, ou d'autres métadonnées.  
3. **Générer des rapports récapitulatifs** : Créer et exporter des rapports qui synthétisent les données clés des stocks.  

---

## Fonctionnalités SMART  

### 1. Consolidation des Fichiers CSV  
- **Spécifique** : Fusionner plusieurs fichiers CSV contenant des données de stocks.  
- **Atteignable** : Les fichiers doivent avoir un format standard avec des colonnes définies (nom, quantité, prix, catégorie).  
- **Pertinent** : Réduit la complexité liée à la gestion de plusieurs fichiers séparés.  

### 2. Recherche Rapide  
- **Spécifique** : Effectuer des recherches en ligne de commande selon différents critères (nom, catégorie, prix).  
- **Pertinent** : Facilite l’accès rapide aux informations nécessaires à la prise de décision.  

### 3. Génération de Rapports  
- **Mesurable** : Exporter les rapports sous format CSV.  
- **Atteignable** : Les rapports doivent être structurés et inclure des données pertinentes pour la gestion des stocks.

---

## Contraintes  
- Interface uniquement en ligne de commande.  
- Compatibilité avec des fichiers CSV conformes à un format standardisé.

---

## Description du programme

Le programme se lance via le terminal avec la commande suivante :<br>``python script.py [*fichiers_csv]``
avec [*fichiers_csv] les noms des fichiers csv à inclure<br>
Exemple:
``python script.py Alimentation.csv Electronique.csv Mobilier.csv Mix1.csv Mix2.csv``

Les données des fichiers seront ensuite copiés dans la classe Main et lors de la fermeture du programme, les données seront sauvegardées dans le fichier data.csv

Le programme est utilisé par des prompts avec:
+ a → rajouter un produit
+ s → supprimer un produit
+ i → liste des produits sous la forme d'un tableau (trié ou non)
+ q → quitter le programme (les données seront sauvegardées dans data.csv)

## Description des actions disponibles

### Ajout d'un produit

On peut rajouter un produit depuis l'interface avec 'a'<br>
Le programme demande le nom du produit et la quantité via des prompts.  Ensuite il demande si le produit existe déjà dans la database<br>
Si oui, il essaye de rajouter la quantité au produit existant et renvoie une erreur si le produit n'existe pas<br>
Si non, le programme demande le prix unitaire ainsi que la catégorie grâce à des prompts et ensuite il le rajoute<br>

### Supprimer un produit

On peut supprimer un produit depuis l'interface avec 's'<br>
Le programme demande le nom du produit à supprimer<br>
Si le produit existe, il le supprime de la database, sinon il renvoie un message d'erreur

### Information

Le programme affiche un tableau (trié ou non) avec les infos demandées<br>
Un prompt demande par quoi on veut trier (vide si aucun tri)<br>
Un prompt demande les données à afficher (vide si tout afficher)

