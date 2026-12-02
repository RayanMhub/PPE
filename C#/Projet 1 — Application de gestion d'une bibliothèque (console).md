---
title: Projet 1 — Application de gestion d'une bibliothèque (console)

---

**Etape 1 - Creation du fichier du projet**
![image](https://hackmd.io/_uploads/HydOiTc1Xe.png)
![image](https://hackmd.io/_uploads/rkeh3T5k7x.png)

**Etape 2 – Modéliser les classes nécessaires**
![image](https://hackmd.io/_uploads/Hy2cfesk7e.png)
1. Code Classe Livre
```csharp
using System;

public class Livre
{
    public string Titre { get; set; }
    public string Auteur { get; set; }
    public string ISBN { get; set; }
    public bool Disponible { get; set; }

    // Constructeur
    public Livre(string titre, string auteur, string isbn)
    {
        Titre = titre;
        Auteur = auteur;
        ISBN = isbn;
        Disponible = true;
    }

    // Afficher les informations du livre
    public void AfficherInformations()
    {
        Console.WriteLine("----------------------------");
        Console.WriteLine("Titre : " + Titre);
        Console.WriteLine("Auteur : " + Auteur);
        Console.WriteLine("ISBN : " + ISBN);

        Console.WriteLine("Disponibilité : " +
            (Disponible ? "Disponible" : "Emprunté"));

        Console.WriteLine("----------------------------");
    }
}
```

2. Code Classe Membre
```csharp
public class Membre
{
    public string Nom { get; set; }
    public int NumeroMembre { get; set; }

    public Membre(string nom, int numero)
    {
        Nom = nom;
        NumeroMembre = numero;
    }
    public void AfficherInformations()
    {
        Console.WriteLine("Nom : " + Nom);
        Console.WriteLine("Numéro membre : " + NumeroMembre);
    }
}
```


3. Code Classe Emprunt
```csharp
public class Emprunt
{
    public Livre Livre { get; set; }
    public Membre Membre { get; set; }
    public DateTime DateEmprunt { get; set; }
    public DateTime? DateRetour { get; set; }

    public Emprunt(Livre livre, Membre membre)
    {
        Livre = livre;
        Membre = membre;
        DateEmprunt = DateTime.Now;
        DateRetour = null;
    }
}
```
Etape 3 - Ajoutez, empruntez et informations sur les livres. Ajouts de membres.

1. Création de la classe "Bibiliothèque"

2. Code Classe Bibiliotheque
```csharp
using System;
using System.Collections.Generic;

public class Bibliotheque
{
    private List<Livre> livres = new List<Livre>();
    private List<Membre> membres = new List<Membre>();
    private List<Emprunt> emprunts = new List<Emprunt>();

    // AJOUTER UN LIVRE
    public void AjouterLivre(Livre livre)
    {
        if (TrouverLivre(livre.ISBN) != null)
        {
            Console.WriteLine("Ce livre existe déjà !");
            return;
        }

        livres.Add(livre);
        Console.WriteLine("Livre ajouté avec succès !");
    }

    // AFFICHER LES LIVRES
    public void AfficherLivres()
    {
        if (livres.Count == 0)
        {
            Console.WriteLine("Aucun livre enregistré.");
            return;
        }

        foreach (Livre livre in livres)
        {
            livre.AfficherInformations();
        }
    }

    // RECHERCHER UN LIVRE
    public Livre? TrouverLivre(string isbn)
    {
        return livres.Find(l => l.ISBN == isbn);
    }

    // INFORMATIONS SUR UN LIVRE
    public void InformationsLivre(string isbn)
    {
        Livre? livre = TrouverLivre(isbn);

        if (livre != null)
        {
            livre.AfficherInformations();
        }
        else
        {
            Console.WriteLine("Livre introuvable.");
        }
    }

    // AJOUTER UN MEMBRE
    public void AjouterMembre(Membre membre)
    {
        if (TrouverMembre(membre.NumeroMembre) != null)
        {
            Console.WriteLine("Ce numéro de membre existe déjà !");
            return;
        }

        membres.Add(membre);
        Console.WriteLine("Membre ajouté avec succès !");
    }

    // AFFICHER LES MEMBRES
    public void AfficherMembres()
    {
        if (membres.Count == 0)
        {
            Console.WriteLine("Aucun membre enregistré.");
            return;
        }

        foreach (Membre membre in membres)
        {
            membre.AfficherInformations();
            Console.WriteLine("----------------------------");
        }
    }

    // RECHERCHER UN MEMBRE
    public Membre? TrouverMembre(int numero)
    {
        return membres.Find(m => m.NumeroMembre == numero);
    }

    // EMPRUNTER UN LIVRE
    public void EmprunterLivre(Livre livre, Membre membre)
    {
        if (!livre.Disponible)
        {
            Console.WriteLine("Erreur : livre déjà emprunté.");
            return;
        }

        livre.Disponible = false;

        Emprunt emprunt = new Emprunt(livre, membre);
        emprunts.Add(emprunt);

        Console.WriteLine("Emprunt effectué avec succès !");
    }

    // RETOURNER UN LIVRE
    public void RetournerLivre(Livre livre)
    {
        Emprunt? emprunt = emprunts.Find(
            e => e.Livre == livre && e.DateRetour == null
        );

        if (emprunt != null)
        {
            livre.Disponible = true;
            emprunt.DateRetour = DateTime.Now;

            Console.WriteLine("Livre retourné avec succès !");
        }
        else
        {
            Console.WriteLine("Aucun emprunt actif pour ce livre.");
        }
    }
}
```

Etape 4 - Tester le Programme

Code Class Programme
```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        Bibliotheque biblio = new Bibliotheque();

        bool continuer = true;

        while (continuer)
        {
            Console.Clear();

            Console.WriteLine("====================================");
            Console.WriteLine("       GESTION DE BIBLIOTHEQUE");
            Console.WriteLine("====================================");
            Console.WriteLine("1. Ajouter un livre");
            Console.WriteLine("2. Afficher tous les livres");
            Console.WriteLine("3. Informations sur un livre");
            Console.WriteLine("4. Ajouter un membre");
            Console.WriteLine("5. Afficher tous les membres");
            Console.WriteLine("6. Emprunter un livre");
            Console.WriteLine("7. Retourner un livre");
            Console.WriteLine("8. Quitter");
            Console.WriteLine("====================================");

            Console.Write("Votre choix : ");
            string choix = Console.ReadLine() ?? "";

            switch (choix)
            {
                case "1":
                {
                    Console.Write("Titre : ");
                    string titre = Console.ReadLine() ?? "";

                    Console.Write("Auteur : ");
                    string auteur = Console.ReadLine() ?? "";

                    Console.Write("ISBN : ");
                    string isbn = Console.ReadLine() ?? "";

                    Livre livre = new Livre(titre, auteur, isbn);
                    biblio.AjouterLivre(livre);
                    break;
                }

                case "2":
                {
                    biblio.AfficherLivres();
                    break;
                }

                case "3":
                {
                    Console.Write("Entrez l'ISBN du livre : ");
                    string isbn = Console.ReadLine() ?? "";

                    biblio.InformationsLivre(isbn);
                    break;
                }

                case "4":
                {
                    Console.Write("Nom du membre : ");
                    string nom = Console.ReadLine() ?? "";

                    Console.Write("Numéro du membre : ");

                    if (int.TryParse(Console.ReadLine(), out int numero))
                    {
                        Membre membre = new Membre(nom, numero);
                        biblio.AjouterMembre(membre);
                    }
                    else
                    {
                        Console.WriteLine("Numéro invalide !");
                    }

                    break;
                }

                case "5":
                {
                    biblio.AfficherMembres();
                    break;
                }

                case "6":
                {
                    Console.Write("ISBN du livre : ");
                    string isbn = Console.ReadLine() ?? "";

                    Livre? livre = biblio.TrouverLivre(isbn);

                    if (livre == null)
                    {
                        Console.WriteLine("Livre introuvable.");
                        break;
                    }

                    Console.Write("Numéro du membre : ");

                    if (int.TryParse(Console.ReadLine(), out int numero))
                    {
                        Membre? membre = biblio.TrouverMembre(numero);

                        if (membre != null)
                        {
                            biblio.EmprunterLivre(livre, membre);
                        }
                        else
                        {
                            Console.WriteLine("Membre introuvable.");
                        }
                    }
                    else
                    {
                        Console.WriteLine("Numéro invalide !");
                    }

                    break;
                }

                case "7":
                {
                    Console.Write("ISBN du livre : ");
                    string isbn = Console.ReadLine() ?? "";

                    Livre? livre = biblio.TrouverLivre(isbn);

                    if (livre != null)
                    {
                        biblio.RetournerLivre(livre);
                    }
                    else
                    {
                        Console.WriteLine("Livre introuvable.");
                    }

                    break;
                }

                case "8":
                {
                    continuer = false;
                    Console.WriteLine("Merci d'avoir utilisé la bibliothèque !");
                    break;
                }

                default:
                {
                    Console.WriteLine("Choix invalide !");
                    break;
                }
            }

            if (continuer)
            {
                Console.WriteLine();
                Console.WriteLine("Appuyez sur une touche pour continuer...");
                Console.ReadKey();
            }
        }
    }
}
```
![image](https://hackmd.io/_uploads/S19QEMoyXl.png)





