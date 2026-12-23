# Library Management with Linked-Lists and Hash Table

## Description (FR)
- Dans ce projet C, le but était de comparer deux manières différentes d'implémenter une Bibliothèque avec plusieurs fonctions qui permettaient de l'entretenir (par exemple: enregistrer x-lignes d'un fichier texte, le supprimer, rechercher un livre, ...). Vous pouvez utiliser le makefile qui permet de tout compiler directement.

- La première méthode d'implémentation de la bibliothèque est l'utilisation de simple listes chainées.
- La seconde est d'utiliser une table de hachage (avec des listes chainées mais d'une manière différente). 

- Dans le dossier avec la méthode de la table de hachage, vous pouvez décider d'utiliser soit une bibliothèque avec table de hachage, mais aussi celle avec de simples listes chainées. Pour faire cela, ajouter soit H (pour la table de hachage), soit rien sur le terminal lors de l'entrée de vos commandes. En réalité le code de Linked-List_Library est aussi dans Hash-Table_Labrary.

- L'objectif principal de ce mini-projet était en fait de comparer la complexité entre ces différentes méthodes de structures d'implémentation. On peut voir que les tables de hachage permettent aux fonctions de recherche par exemple d'être plus efficace, puisqu'en théorie elles sont en O(1).

## Description (ENG)
- In this C project, the goal was to compare two different ways to implement a Library with multiple functions to manage it (like register x-lines of a text file, erase it, search...). You can use the makefile to compile directly.

- The first way of implement the Library is by using simple linked-lists structure.
- The second way is to implement it with a hash table (with a hash function and linked-lists again but not like the first way.)

- In the hash table Library directory, you can decide which mode (hash table or linked-list) you want to use to implement your Library by putting a "H" or not at the end of your command on the Terminal. In fact, the codes of the first directory is present in the second.

- The thing is to observe that the Library implemented with a hash table is way more efficient, due to its average-case complexity in O(1) for the search function for instance.
