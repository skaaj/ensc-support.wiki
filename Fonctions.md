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