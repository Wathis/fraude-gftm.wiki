# 26/05/2019
##Calcul du nombre de mots ordonnés faisant partie d'une chaine de caractère 
-implémentation de la méthode qui sera une potentielle commande 
-la fonction doit avoir en paramètre une chaine formaté 
- début d'implémentation des tests
##Comparaison des noms de variable
-implémentation effective
-il reste a tester la fonction
-la recherche se fait en cherchant les définitions de variable 
-ne compare pas les noms si les variables sont de types différentes 

# 22 / 05 / 2019

## Création des tâches sur GitHub avec création du projet. 

## Chargement des fichiers modèle et élèves :
- 1e version du FileReader : Lit un fichier et retourne une collection des lignes du fichier
- Création d'un type File dans le quel on stockera le fichier lu par le FileReader 
- Création d'un type Student qui stock les informations sur les étudiants
- Création d'une classe dézippage qui permet de dézipper une archive 

## Faire la différence entre le projet élève avec le projet modèle :
- Recherche d'une librairie pour faire la différence entre deux chaines de caractères. 
- Installation et mise en place de la librairie java-diff-utils. 
- Mise en place de patron de conception Command pour le projet. 
- Première implémentation d'un filtre permettant de retirer le code du professeur au projet élève. 

## Recherche d'autre outils 
- Recherche d'outils permettant l'analyse de fraude dans un code source.
   - Ces outils pourront être utilisés en addition des nos modules de détection de fraude pour apporter une comparaison. 

# 24 / 05 / 2019

## Fonctionnalités de formatage 
- Remplacement des mots clés java par XXX. 
- Formatage du code source avec la suppression des espaces, tabulations, retour à la ligne et mots séparés par un espace. 

## Fonctionnalités de calcul de fraude
- Calcul du nombre de blocs de chaîne de caractère similaires dans le code d'un élève. Analyse caractère par caractère.

# 26 / 05 / 2019

## Fonctionnalités de calcul de fraude
- Amélioration du scoring pour l'analyse de bloc similaire. Prenant en considération que en dessous de 5 caractères, ce n'est pas un bloc de code similaire mais du hasard ou un mot clé. ( XXX )

# 28 / 05 / 2019

## Fonctionnalités de calcul de fraude
- Première version de l'analyse des habitudes de codage d'un élève avec l'analyse des formats des variables ou nom de classe ( camelCase ou snakeCase ). 

## Test
- Ajout des tests pour le dezippage des fichiers 
- Ajout des tests pour la detection de fraude par noms des variables. 

## Standalone 
- Développement d'une version standalone en console de l'application permettant de la tester. 

# 29 / 05 / 2019