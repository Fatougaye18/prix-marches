# prix-marches

Notebooks du cours **Python pour la science des données** (ISI Dakar), consacrés à l'analyse des prix des marchés au Sénégal.

**Auteur :** Fatou Gaye
**Enseignant :** Robert Diassé

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `atelier1_prix_marches.ipynb` | Atelier 1 : premier notebook reproductible qui charge et décrit les données |
| `README.md` | Ce fichier |

Chaque atelier est repéré par une étiquette (release) : `atelier-1` correspond à l'Atelier 1.

## Atelier 1 : décrire les données

Le notebook :

1. charge le fichier de relevés de prix avec `pandas` ;
2. affiche la taille du jeu de données, ses premières et dernières lignes ;
3. explique chaque colonne dans un tableau ;
4. décrit les données : période, marchés, régions, denrées, monnaies, unités ;
5. compte les relevés d'un marché (Tilène, à Dakar) ;
6. se termine par des conclusions et trois questions pour la suite du cours.

## Les données

Le fichier `wfp_food_prices_sen.csv` n'est **pas inclus** dans ce dépôt : il appartient au World Food Programme.

- **Source :** World Food Programme, via Humanitarian Data Exchange (HDX), jeu « Senegal - Food Prices »
- **Licence :** CC BY-IGO 
- **Contenu :** 52 021 relevés et 16 colonnes, du 2000-01-15 au 2026-07-15, dans 67 marchés répartis en 14 régions
- **Prix :** en francs CFA (`XOF`), type `Retail`, par kilo (`KG`) ou par tête (`Head`)

### Colonnes principales

| Colonne | Ce qu'elle contient |
|---|---|
| `date` | Date du relevé (le mois, toujours noté le 15) |
| `admin1` | Région du marché |
| `market` | Nom du marché |
| `commodity` | Denrée, en anglais (Millet, Rice (imported)...) |
| `unit` | Unité du prix (`KG` ou `Head`) |
| `currency` | Monnaie (`XOF`) |
| `price` | Prix relevé |

## Comment exécuter le notebook

1. Télécharger le fichier `wfp_food_prices_sen.csv` sur HDX.
2. Le placer dans le même dossier que `atelier1_prix_marches.ipynb`.
3. Ouvrir le notebook dans JupyterLab.
4. Choisir **Noyau > Redémarrer le noyau et exécuter toutes les cellules**.

**Outils :** Python 3, `pandas`, JupyterLab.

## Source des données

World Food Programme (WFP), *Senegal - Food Prices*, Humanitarian Data Exchange (HDX), licence [CC BY-IGO](https://creativecommons.org/licenses/by/3.0/igo/).
