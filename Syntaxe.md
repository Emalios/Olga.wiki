Voici un endroit illustrant avec des exemples la syntaxe du langage.

# Délimitation du programme

En Olga, un programme se compose:

* D'un **algorithme principal**.
* D'un **lexique** associé à l'algorithme principal.
* D'éventuels **fonctions** déclarés après l'algorithme principal.

Pour l'**algorithme principal**, il se délimite comme ci-dessous:
```
Debut
    ...
Fin
```
Un **lexique** se compose d'une liste d'entrée suivi par un retour à ligne tel que:
```
Lexique:
    <nom de la variable> : <type de la variable> [: "description de la variable"]
    <nom de la variable> : <type de la variable> [: "description de la variable"]
```
```
Lexique:
    x: entier
    y: booleen
    t: tableau entier[0..x]
```
Après chaque bloc, un lexique doit être déclaré, même s'il est vide.
Nous reviendrons parler des types disponibles plus loin.

Pour une **fonction**, sa syntaxe de déclaration se constitue comme ci-dessous:
```
fonction <nom de la fonction>((<nom de la variable>: <type de la variable>)...)[: type de retour de la fonction]
fonction factorielle(x: entier): entier
Debut
    ...
Fin
```

Nous reviendrons parler des fonctions plus en détail plus loin.

# Expressions

* ### Expressions entières

`0, 10, 50...`

* ### Expressions booléennes

`vrai, faux, 1 != 2...`

* ### Expressions littérales

`"Hello world !"`

# Opérateurs

* Addition `+`
* Soustraction `-`
* Multiplication `*`
* Division `/`
* Division entière `%`
* Modulo `mod`
* Egalité `=`
* Inégalité `!=`
* Supérieur `>`
* Supérieur Egale `>=`
* Inférieur `<`
* Inférieur Egale `<=`
* Et `et`
* Ou `ou`
 
# Appels de fonctions

Un appel à une fonction se déroule comme ceci
```
<nom de la fonction>(<paramètres de la fonction>)
ajouter(1, 5)
```

# Instructions

* ## Affectation

La syntaxe d'une affection se constitue comme ci-dessous
```
<identifieur> <- <expression>
x <- 1
```

Le symbole rattaché à l'affectation est '**<-**'

* ## Retourne

La syntaxe pour retourner une valeur dans une fonction se présente ainsi
```
retourne <expression>

//Exemple
retourne 1
```

* ## si ... alors ... sinon ...

La structure d'une instruction conditionnelle se déroule comme ceci

```
si <condition> alors 
    <...>
[sinon
    <...>]
fsi
//Exemples
si x <= 0 alors
    x = 1
sinon
    ecrire("x > 0")
fsi

si y < 0 alors
    ecrire("y < 0")
fsi
```

* ## pour ... de ... a ... faire

La boucle 'pour' se déclare ainsi

```
pour <identifieur> de <entier> a <entier> faire
    <...>
fpour

//Exemple
pour i de 1 a 10 faire
    ecrire(i)
fpour
```

* ## tantque ... faire

La boucle 'tantque' se déclare comme ci-dessous
```
tantque <expression booléenne> faire
    <...>
ftant

//Exemple
i <- 0
tantque i < 10 faire
    i <- i + 1
    ecrire(i)
ftant
```

# Exemples

* ## Hello World
```
Debut
    ecrire("Hello world !")
Fin
```

* ## Factorielle
```
Debut
    ecrire(factorielle(5))
Fin

fonction factorielle(x: entier): entier
Debut
    si x = 0 alors
        retourne 1
    sinon
        retourne x * factorielle(x-1)
    fsi
Fin
```