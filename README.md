# Conjecture de Syracuse

Script Python pour explorer la suite de Syracuse et la tracer avec Matplotlib. À partir d’un entier supérieur à 1, le script divise les valeurs paires par deux et remplace les valeurs impaires par `3n + 1`, jusqu’à atteindre 1.

## Lancer le script

Depuis la racine du dépôt, avec Python 3 :

```bash
python -m pip install matplotlib
python conjecture.py
```

Saisissez un entier, par exemple `6`. Le script affiche le nombre d’étapes, l’altitude maximale et le nombre de valeurs strictement supérieures à la valeur de départ (appelé « temps de vol » dans le script). La liste et le graphique s’arrêtent avant le `1` final. Le graphique nécessite un environnement capable d’afficher une fenêtre Matplotlib.

Le script explore les trajectoires choisies ; il ne démontre pas la conjecture.
