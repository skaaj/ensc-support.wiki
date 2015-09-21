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

#### Exemple
```C#
using System;

class Program
{
    static void Main(string[] args)
    {
        // L'opérateur « = » prend la partie de droite et la met dans la partie de gauche
        // En fait, il serait plus parlant de le schématiser comme ça : « <- »
        int a = 5; // a est un entier qui vaut 5
        double x = 2.5 + 3.7; // x est un double qui vaut 6.2
        float y = 3.1f; // y est un float qui vaut 3.1
        // remarque : pour utiliser un float n'oubliez pas le 'f' à la fin

        // Les strings s'instancient de la même manière :
        string monTexte = "Je suis un string!";
        // « Console.ReadLine() » vaut le texte qui a été tapé sous la forme d'un string 
        string input = Console.ReadLine();
        // Ainsi, si l'utilisateur a écrit « Bonjour » lb ligne précédente équivaut à :
        string input = "Bonjour";
        
        // L'opérateur ternaire peut être pratique pour éviter des if/else
        // Par exemple ici je veux instancier une nouvelle variable qui vaut 7 si il a dit bonjour et 0 sinon.
        int aDitBonjour = (input == "Bonjour") ? 7 : 0;
        // La première partie de la ternaire doit être un booléen
        // Ici : si input vaut "Bonjour" alors elle vaut true et sinon false
        // La deuxième partie doit être du type de retour (ici int)
        // Elle correspond au cas où la première partie vaut true
        // La troisième doit également être du type de retour (donc toujours int)
        // Elle correspond au cas où la première partie vaut false
        // On peut donc lire la ternaire : 
        // --> Si input = "Bonjour" Alors aDitBonjour vaut 7 Sinon il vaut 0
    }
}
```

Il existe deux grandes familles de types qui sont les types valeurs et les types références. Cette notion est expliqué dans la page [fonctions](https://github.com/skaaj/ensc-support/wiki/Fonctions).