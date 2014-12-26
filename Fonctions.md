Comme je le disais dans la partie sur les variables, il existe les types valeurs et les types référence.
(cf. [MSDN](http://msdn.microsoft.com/fr-fr/library/4d43ts61%28v=vs.90%29.aspx))

Les variables de types valeurs sont passés par copie à une fonction. C'est à dire que la fonction appelée va :   
1. Copier votre variable dans une nouvelle variable.  
2. Exécuter son code sur cette nouvelle variable.  
3. Supprimer cette nouvelle variable lorsqu'elle termine (accolade fermante « } »).  

Une variable de type référence quant à elle est passée par ... référence. On communique à la fonction qu'on appelle l'endroit où elle se trouve en mémoire. Son fonctionnement est donc :   
1. Créer une nouvelle variable ayant la même référence que celle passée en paramètre (ie. dans l'exemple ci-dessous « tableau » et « tab » sont deux variables différentes mais elles __pointent__ vers le même endroit dans la mémoire vive).  
2. Exécuter son code sur cette variable (et donc l'autre étant donnée qu'elles partagent la même valeur en mémoire).  
3. Supprimer cette nouvelle variable lorsqu'elle se termine (mais uniquement la variable, pas l'endroit en mémoire).  

Voici un exemple pour mieux comprendre :

```C#
static void Main(string[] args)
{
    // Type référence (int, double, struct...)
    int entier = 111;
    Console.WriteLine(entier); // 111
    ChangerEntier(entier);
    Console.WriteLine(entier); // 111

    // Type référence (tableaux, objets)
    int[] tableau = { 1, 1, 1 };
    AfficherTableau(tableau); // 111
    ChangerTableau(tableau);
    AfficherTableau(tableau); // 007

    Console.ReadLine();
}

static void ChangerEntier(int a)
{
    a = 7;
}

static void ChangerTableau(int[] tab)
{
    for (int i = 0; i < tab.Length - 1; i++)
        tab[i] = 0;

    tab[tab.Length - 1] = 7;
}

static void AfficherTableau(int[] tab)
{
    foreach (var entier in tab)
        Console.Write(entier);

    Console.Write(Environment.NewLine); // On revient à la ligne
}
```
### Passage par référence

```C#
        static void Main(string[] args)
        {
            string texte = "Bonjour";
            
            Console.WriteLine(texte); // Affiche "Bonjour"
            ChangerTexte(texte);
            Console.WriteLine(texte); // Affiche "Bonjour"
            ChangerTexte(ref texte);
            Console.WriteLine(texte); // Affiche "Aurevoir"

            Console.ReadLine();
        }

        static void ChangerTexte(string texte)
        {
            texte = "Aurevoir";
        }

        static void ChangerTexte(ref string texte)
        {
            texte = "Aurevoir";
        }
```