### Compte rendu de la review du Sprint 1

## Axe d'amélioration
- Faire des moyennes pour l'analyse des variables pose problème car ça fausse le résultat total.
- Les variables ayant un nom trop court (x, y, i...) sont des variables communes qui ne devraient pas être prisent en compte. Il vaut mieux se pencher sur les variables plus longues et ce qu'il y a de plus "choquant" (des variables avec des noms plutôt rare ou très précises qui se retrouvent chez deux élèves)
- En plus des variables, il faudrait également analyser le nom des méthodes.
- Il serait intéressant de pouvoir faire une chaine de filtre/commande. Par exemple, il faudrait pouvoir mettre le code dans un état particulier à l'aide de filtre qui s’exécute les uns derrière les autres et lancer une analyse sur résultat.
- Les copies que l'on analyse ne sont pas forcément le résultat de personnes s'y connaissant en informatique. Il se peut qu'elles ne connaissent pas les raccourci pour l’auto-formatage du code. Il peut donc être quand même intéressant d'analyser les indentations etc. Il se peut également qu'elles ne sachent pas bien nommer leurs variables avec une seule habitude d'écriture.
- Dans le cas où il n'y a pas de modèle prof, il faut que le code qui soit commun à tous les élèves ne soit pas pris en compte. Par exemple, tous les élèves ont une méthode s'appelant de la même manière, il est fortement probable que ça soit une consigne de l'énoncé et donc cette identifiant doit être écarté.
- Il faut enlever les lignes d'import pour ne pas fausser les résultats.
- L'IHM doit être simple et l'implémentation d'un grid pour comparer les codes sources n'est pas indispensable.