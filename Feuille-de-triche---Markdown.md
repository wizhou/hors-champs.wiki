Cette feuille de triche à pour but d'aider à l'initiation du Markdown, nécessaire pour utiliser le reader. :wink:

# La syntaxe de base

## Les titres

Il existe deux syntaxes pour écrire des titres : 

La syntaxe par niveaux avec le caractère : ```#```

~~~
# Je suis un titre 1
## Je suis un titre 2
### Je suis un titre 3
#### Je suis un titre 4
##### Je suis un titre 5
###### Je suis un titre 6
~~~

La syntaxe par soulignement, qui permet d'organiser visuellement une longue page. (Uniquement deux niveaux).

~~~
Je suis un titre 1
------------------

Je suis un titre 2
==================
~~~

## Les paragraphes

Pour faire un **nouveau paragraphe**, sautez deux lignes. Pour faire un **retour à la ligne** (retour chariot), laissez deux espaces à la fin de la phrase. Si vous sautez une ligne sans laissez deux espaces, les deux phrases appartiendront au même paragraphe.

~~~
Ceci est un premier paragraphe


Ceci est un second paragraphe


Ces deux phrases du troisième paragraphes sont coupées.  
En effet, il y a deux espaces après le point de la ligne précédente.


Ces deux phrases du quatrième paragraphe ne sont pas coupées.
Il n'y a pas d'espace après le point de la phrase précédente.
~~~

## L'italique

Pour mettre un morceau de **texte en italique**, entourez le avec les les symboles `*` ou `_` au choix.

~~~
Cette phrase possède *deux mots* en italique.

Cette phrase possède également des mots _en italique_.
~~~

Cette phrase possède *deux mots* en italique.

Cette phrase possède également des mots _en italique_.

## Le gras

De même que pour l'italique, entourez les mots que vous souhaitez **mettre en gras** avec deux caractères `*` ou deux caractères `_`.

~~~~
Cette phrase à des choses importantes à **mettre en gras**.

De même, cette phrase à aussi des __choses importantes__ à mettre en gras.
~~~~


Cette phrase à des choses importantes à **mettre en gras**.

De même, cette phrase à aussi des __choses importantes__ à mettre en gras.

## Les citations

Pour faire une citation, utilisez le chevron fermant `>` devant le paragraphe.
Pour faire une citation sur plusieurs paragraphes, répétez le le chevron fermant `>` devant chaque paragraphe.

~~~~~
> Je suis une belle citation

> Je suis une autre belle citation,
mais je m'étends sur plusieurs lignes.
~~~~~

~~~~~
> Je suis une dernière citation.


> Mais j'existe sur plusieurs paragraphes !
~~~~~

> Je suis une belle citation

## Les listes non ordonnée

Pour faire une liste non ordonnée, utilisez, au choix, les caractères `*` ou `+` ou `-` devant chaque ligne de la liste. Les caractères doivent rester identiques tout au long de la liste.

~~~~
* Je suis le premier élément d'une liste.
* Je suis le deuxième élément d'une liste.
* Je suis le troisième élément d'une liste.

+ Je suis le premier élément d'une liste.
+ Je suis le deuxième élément d'une liste.
+ Je suis le troisième élément d'une liste.

- Je suis le premier élément d'une liste.
- Je suis le deuxième élément d'une liste.
- Je suis le troisième élément d'une liste.
~~~~~


* Je suis le premier élément d'une liste.
* Je suis le deuxième élément d'une liste.
* Je suis le troisième élément d'une liste.

## Les listes ordonnées

Pour faire une liste ordonnée, numérotez les éléments de la liste avec les caractères `1.` ou `1)`.

~~~~
1. Je suis le premier élément d'une liste.
2. Je suis le deuxième élément d'une liste.
3. Je suis le troisième élément d'une liste.

1) Je suis le premier élément d'une liste.
2) Je suis le deuxième élément d'une liste.
3) Je suis le troisième élément d'une liste.
~~~~

1) Je suis le premier élément d'une liste.
2) Je suis le deuxième élément d'une liste.
3) Je suis le troisième élément d'une liste.

## Liste à niveaux

Vous pouvez faire des niveaux dans vos listes avec des tabulations `tab`.

~~~~~
1. Fruits
    + Pomme
    + Poires
2. Légumes
    * Choux
        1) Choux-fleur
        2) Choux rave
    * Carottes
~~~~~

1. Fruits
    + Pomme
    + Poires
2. Légumes
    * Choux
        1) Choux-fleur
        2) Choux rave
    * Carottes

## Les filets ou barres de séparation

Vous pouvez faire des barres de séparation en alignant au moins trois caractères `-` ou `*` entre plusieurs sauts de ligne.

~~~~
Je suis une ligne

----

Je suis une ligne

****

Je suis une ligne 
~~~~

## Les liens

Vous pouvez insérer des liens de deux façons.

~~~~
<https://masuperurl.fr>

[Texte du lien](https://masuperurl.fr)
~~~~

<https://masuperurl.fr>

[Texte du lien](https://masuperurl.fr)

## Les images

Vous pouvez insérer des images grâce au chemin ou à l'url de l'image et avec la syntaxe suivante.

~~~~
![Texte qui décrit l'image](https://chemin-de-l-image.jpg)

----

![La ville de lussas](https://www.lussas.fr/img/diaporama/diapo-3.jpg)
~~~~

![La ville de lussas](https://www.lussas.fr/img/diaporama/diapo-3.jpg)


-----
# Pour aller plus loin

## Les tableaux

Pour faire des tableaux en markdown, il faut les *dessiner* avec les caractères `|` et `-`. La première ligne du tableau est son en-tête, et les lignes qui suivent correspondent à ses lignes. Chaque caractère `|` correspond à une cellule. Chaque ligne doit avoir le même nombre de caractère `|` que la première, mais les cellules peuvent être vide.

````
| Titre              | Description                   | Note   |
|--------------------|-------------------------------|--------|
| Lussas             | L'endroit où nous allons      | ★★★★★  |
| Villeneuve-de-Berg | Pour faire ses courses        | ★★★    |
| Montélimar         | L'endroit ou prendre le train | ★★     |
````

Il n'est pas obligatoire de dessiner parfaitement le tableau et de laisser des espaces entre les colonnes, tant que le nombre de caractère `|` correspond entre chaque ligne.

````
| Titre | Description | Note |
|-------|-------------|------|
| Lussas | L'endroit où nous allons | ★★★★★ |
| Villeneuve-de-Berg | Pour faire ses courses | ★★★ |
| Montélimar | L'endroit ou prendre le train | ★★ |
````

| Titre | Description | Note |
|-------|-------------|------|
| Lussas | L'endroit où nous allons | ★★★★★ |
| Villeneuve-de-Berg | Pour faire ses courses | ★★★ |
| Montélimar | L'endroit ou prendre le train | ★★ |

## Le bloc de code

Le bloc de code est une zone où aucun formatage du texte ne s'applique. Il est utilisé pour partager du texte brut. Vous pouvez faire un bloc de code en ligne en entourant les mots avec le caractère \`.

~~~~
Cette phrase contient du `code`.
~~~~

Pour créer une zone de code, vous devez entourer le texte par deux lignes de caractères spécifiques. Les deux lignes doivent contenir le même nombre de caractères, avec un minimum de trois.

~~~~~
````
Ceci  est du code
````

~~~~
Ceci est aussi une zone de code
~~~~
~~~~~

## Échappement des caractères

Si vous souhaitez utilisez les caractères spéciaux employés par Markdown pour formater le texte, il sera nécessaire de les échapper. Pour cela, mettez le caractère `\` devant le caractère à échapper.

````
\* L'astérisque est échappé.
* L'astérisque n'est pas échappé.
````

## D'autres références

### Guides & tutoriels

* [un guide pour bien commencer avec markdown](https://blog.wax-o.com/2014/04/tutoriel-un-guide-pour-bien-commencer-avec-markdown/)
* [Débuter avec Markdown](https://programminghistorian.org/fr/lecons/debuter-avec-markdown)

### Logiciels d'éditions

+ [Marktext](https://marktext.app) : Mac - Window - Linux
+ [Zettlr](https://www.zettlr.com) : Mac - Window - Linux
+ [Joplin](https://joplinapp.org) : Mac - Window - Linux
+ [Macdown](https://macdown.uranusjr.com) : Mac
+ [Abricotine](https://github.com/brrd/abricotine) : Mac - Windows - Linux