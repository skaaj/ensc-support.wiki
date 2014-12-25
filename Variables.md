Commençons par les bases. Le C# est un langage fortement typé. C'est à dire que contrairement à d'autres langages plus permissifs (Python, PHP, ...) celui-ci à besoin qu'on lui déclare explicitement le type des variables que l'on souhaite utiliser.

Voici l'ensemble des types primitifs que vous serez amener à rencontrer (les plus importants en __gras__) :
* __bool__ (1 octet) utilisé pour les expressions logiques (true, false)
* __int__ (4 octets) utilisé pour stocker un entier (-2,147,483,648 à 2,147,483,647)
* __float__ (4 octets) utilisé pour stocker un nombre à virgule (précision ~7 décimales)
* char (2 octets) utilisé pour stocker une lettre
* short (2 octets) utilisé pour stocker des entiers petits (-32,768 à 32,767)
* long (8 octets) utilisé pour stocker des entiers grands ((-/+)9,223,372,036,854,775,808)
* double (8 octets) utilisé pour stocker des nombres à virgule plus précis que le float (précision ~14 décimales)
* decimal (16 octets) utilisé pour stocker des nombres à virgule extrêmement précis (précision ~28 décimales) 

(référence : [MSDN](http://msdn.microsoft.com/en-us/library/3ewxz6et.aspx))

En plus de ces types, il en existe un autre qui est un peu plus particulier : le __string__. Celui-ci permet de stocker plusieurs lettres (ie. un mot, une phrase, un paragraphe etc.).

Toutes ces variables ne servent pas à grand choses seules. On les manipule en utilisant des opérateurs : 
* Les __opérateurs logiques__ comme ==, !=, <, <=, >, >=, !, &&, ||
* Les __opérateurs arithmétiques__ comme +, -, *, /, %, ++, --
* Les opérateurs bit à bit comme ^, &, |, <<, >>
* L'opérateur d'__assignation__ « = »
* L'opérateur ternaire (un peu spécial mais très pratique) « ? : »
* L'opérateur parenthèses () pour changer les priorités d'un calcul

