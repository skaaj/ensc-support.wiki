Comme je le disais dans la partie sur les variables, il existe les types valeurs et les types référence.
(cf. [MSDN](http://msdn.microsoft.com/fr-fr/library/4d43ts61%28v=vs.90%29.aspx))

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