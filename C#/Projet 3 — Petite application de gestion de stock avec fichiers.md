---
title: Projet 3 — Petite application de gestion de stock avec fichiers

---

Etape 1: Création du Projet
![image](https://hackmd.io/_uploads/HJzkei0yQl.png)

Etape 2: Création des classes
![image](https://hackmd.io/_uploads/BJEkWo01Xe.png)

Etape 3: Modéliser la classe "Produit"

Dans la classe produit:
```csharp
public class Produit
{
    public int Id { get; set; }
    public string Nom { get; set; }
    public double Prix { get; set; }

    public Produit(int id, string nom, double prix)
    {
        Id = id;
        Nom = nom;
        Prix = prix;
    }
}
```

Etape 4: Modéliser la classe "Stock.cs"

Dans la classe "Stock.cs":
```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text.Json;

public class Stock
{
    private List<Produit> produits = new List<Produit>();

    private Dictionary<int, int> quantites = new Dictionary<int, int>();

    private string cheminFichier = "stock.json";

    public Stock()
    {
        Charger();
    }

    public int ProchainId()
    {
        if (produits.Count == 0)
            return 1;

        int maxId = 0;

        foreach (Produit p in produits)
        {
            if (p.Id > maxId)
                maxId = p.Id;
        }

        return maxId + 1;
    }

    public void Ajouter(Produit produit, int quantite)
    {
        if (quantite < 0 || produit.Prix < 0)
        {
            Console.WriteLine("Valeurs invalides.");
            return;
        }

        if (produits.Exists(p => p.Id == produit.Id))
        {
            Console.WriteLine("Cet identifiant existe déjà.");
            return;
        }

        produits.Add(produit);
        quantites.Add(produit.Id, quantite);

        Sauvegarder();

        Console.WriteLine("Produit ajouté avec succès !");
    }
    public void Afficher()
    {
        if (produits.Count == 0)
        {
            Console.WriteLine("Le stock est vide.");
            return;
        }

        foreach (Produit p in produits)
        {
            Console.WriteLine("-------------------------");
            Console.WriteLine("ID : " + p.Id);
            Console.WriteLine("Nom : " + p.Nom);
            Console.WriteLine("Prix : " + p.Prix + " CHF");
            Console.WriteLine("Quantité : " + quantites[p.Id]);
        }
    }


    



    public void Modifier(int id, string nom, double prix, int quantite)
    {
        Produit produit = produits.Find(p => p.Id == id);

        if (produit == null)
        {
            Console.WriteLine("Produit introuvable.");
            return;
        }

        if (prix < 0 || quantite < 0 || string.IsNullOrWhiteSpace(nom))
        {
            Console.WriteLine("Informations invalides.");
            return;
        }

        produit.Nom = nom;
        produit.Prix = prix;
        quantites[id] = quantite;

        Sauvegarder();

        Console.WriteLine("Produit modifié avec succès !");
    }

    public void Supprimer(int id)
    {
        Produit produit = produits.Find(p => p.Id == id);

        if (produit == null)
        {
            Console.WriteLine("Produit introuvable.");
            return;
        }

        produits.Remove(produit);
        quantites.Remove(id);

        Sauvegarder();

        Console.WriteLine("Produit supprimé avec succès !");
    }

    public void Retirer(int id, int quantite)
    {
        Produit produit = produits.Find(p => p.Id == id);

        if (produit == null)
        {
            Console.WriteLine("Produit introuvable.");
            return;
        }

        if (quantite <= 0)
        {
            Console.WriteLine("La quantité doit être positive.");
            return;
        }

        if (quantites[id] < quantite)
        {
            Console.WriteLine("Stock insuffisant !");
            return;
        }

        quantites[id] -= quantite;

        Sauvegarder();

        Console.WriteLine("Retrait effectué avec succès !");
    }

    public void Sauvegarder()
    {
        var donnees = new
        {
            Produits = produits,
            Quantites = quantites
        };

        string json = JsonSerializer.Serialize(
            donnees,
            new JsonSerializerOptions
            {
                WriteIndented = true
            }
        );

        File.WriteAllText(cheminFichier, json);

        Console.WriteLine("Stock sauvgardé avec succès !");
    }

    public void RechercherParNom(string nom)
    {
        List<Produit> resultats = produits.FindAll(
            p => p.Nom.Contains(nom, StringComparison.OrdinalIgnoreCase)
        );

        if (resultats.Count == 0)
        {
           Console.WriteLine("Aucun produit trouvé.");
           return;
        }

        Console.WriteLine("\n===== RESULTATS DE RECHERCHE =====");

        foreach (Produit p in resultats)
        {
            Console.WriteLine("-------------------------");
            Console.WriteLine("ID : " + p.Id);
            Console.WriteLine("Nom : " + p.Nom);
            Console.WriteLine("Prix : " + p.Prix + " CHF");
            Console.WriteLine("Quantité : " + quantites[p.Id]);
        }
    }


    public void RechercherParPrix(double prix, int critere)
    {
    List<Produit> resultats = new List<Produit>();

    switch (critere)
    {
        case 1:
            resultats = produits.FindAll(p => p.Prix < prix);
            Console.WriteLine("Produits dont le prix est inférieur à " + prix);
            break;

        case 2:
            resultats = produits.FindAll(p => p.Prix > prix);
            Console.WriteLine("Produits dont le prix est supérieur à " + prix);
            break;

        case 3:
            resultats = produits.FindAll(p => p.Prix == prix);
            Console.WriteLine("Produits dont le prix est égal à " + prix);
            break;

        default:
            Console.WriteLine("Critère de recherche invalide.");
            return;
    }

    if (resultats.Count == 0)
    {
        Console.WriteLine("Aucun produit trouvé.");
        return;
    }

    foreach (Produit p in resultats)
    {
        Console.WriteLine("-------------------------");
        Console.WriteLine("ID : " + p.Id);
        Console.WriteLine("Nom : " + p.Nom);
        Console.WriteLine("Prix : " + p.Prix + " CHF");
        Console.WriteLine("Quantité : " + quantites[p.Id]);
    }
}

    public void Charger()
    {
        if (!File.Exists(cheminFichier))
        {
            produits = new List<Produit>();
            quantites = new Dictionary<int, int>();

            Console.WriteLine("Aucun fichier existant. Nouveau stock créé.");
            return;
        }

        try
        {
            string json = File.ReadAllText(cheminFichier);

            using JsonDocument document = JsonDocument.Parse(json);

            produits = JsonSerializer.Deserialize<List<Produit>>(
                document.RootElement.GetProperty("Produits").GetRawText()
            ) ?? new List<Produit>();

            quantites = JsonSerializer.Deserialize<Dictionary<int, int>>(
                document.RootElement.GetProperty("Quantites").GetRawText()
            ) ?? new Dictionary<int, int>();

            Console.WriteLine("Stock chargé avec succès !");
        }
        catch (Exception ex) when (
            ex is JsonException ||
            ex is IOException ||
            ex is KeyNotFoundException)
        {
            produits = new List<Produit>();
            quantites = new Dictionary<int, int>();

            Console.WriteLine("Erreur lors du chargement : " + ex.Message);
        }
    }
}
```

Etape 5: Créer le menu principal

Dans la classe "Program":
```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        Stock stock = new Stock();

        int choix = -1;

        do
        {
            Console.WriteLine("\n================================");
            Console.WriteLine("       GESTION DE STOCK");
            Console.WriteLine("================================");
            Console.WriteLine("1. Ajouter un produit");
            Console.WriteLine("2. Afficher les produits");
            Console.WriteLine("3. Modifier un produit");
            Console.WriteLine("4. Supprimer un produit");
            Console.WriteLine("5. Retirer une quantité");
            Console.WriteLine("6. Sauvegarder le stock");
            Console.WriteLine("7. Recherche de Produit");
            Console.WriteLine("0. Quitter");
            Console.WriteLine("================================");

            Console.Write("Votre choix : ");

            if (!int.TryParse(Console.ReadLine(), out choix))
            {
                Console.WriteLine("Veuillez saisir un nombre valide.");
                choix = -1;
                continue;
            }

            switch (choix)
            {
                case 1:

                    Console.Write("Nom du produit : ");
                    string nom = Console.ReadLine() ?? "";

                    Console.Write("Prix : ");

                    if (!double.TryParse(Console.ReadLine(), out double prix)
                        || prix < 0)
                    {
                        Console.WriteLine("Prix invalide.");
                        break;
                    }

                    Console.Write("Quantité : ");

                    if (!int.TryParse(Console.ReadLine(), out int quantite)
                        || quantite < 0)
                    {
                        Console.WriteLine("Quantité invalide.");
                        break;
                    }

                    Produit nouveau = new Produit(
                        stock.ProchainId(),
                        nom,
                        prix
                    );

                    stock.Ajouter(nouveau, quantite);

                    break;

                case 2:

                    stock.Afficher();

                    break;

                case 3:

                    Console.Write("ID du produit : ");

                    if (!int.TryParse(Console.ReadLine(), out int idModif))
                    {
                        Console.WriteLine("ID invalide.");
                        break;
                    }

                    Console.Write("Nouveau nom : ");
                    string nouveauNom = Console.ReadLine() ?? "";

                    Console.Write("Nouveau prix : ");

                    if (!double.TryParse(Console.ReadLine(), out double nouveauPrix)
                        || nouveauPrix < 0)
                    {
                        Console.WriteLine("Prix invalide.");
                        break;
                    }

                    Console.Write("Nouvelle quantité : ");

                    if (!int.TryParse(Console.ReadLine(), out int nouvelleQuantite)
                        || nouvelleQuantite < 0)
                    {
                        Console.WriteLine("Quantité invalide.");
                        break;
                    }

                    stock.Modifier(
                        idModif,
                        nouveauNom,
                        nouveauPrix,
                        nouvelleQuantite
                    );

                    break;

                case 4:

                    Console.Write("ID du produit à supprimer : ");

                    if (!int.TryParse(Console.ReadLine(), out int idSuppr))
                    {
                        Console.WriteLine("ID invalide.");
                        break;
                    }

                    stock.Supprimer(idSuppr);

                    break;

                case 5:

                    Console.Write("ID du produit : ");

                    if (!int.TryParse(Console.ReadLine(), out int idRetrait))
                    {
                        Console.WriteLine("ID invalide.");
                        break;
                    }

                    Console.Write("Quantité à retirer : ");

                    if (!int.TryParse(Console.ReadLine(), out int qteRetrait))
                    {
                        Console.WriteLine("Quantité invalide.");
                        break;
                    }

                    stock.Retirer(idRetrait, qteRetrait);

                    break;


                case 6:

                    stock.Sauvegarder();

                    break;


                
                case 7:

                     Console.WriteLine("\n===== RECHERCHE PRODUIT =====");
                     Console.WriteLine("1. Rechercher par nom");
                     Console.WriteLine("2. Rechercher par prix");
                     Console.Write("Votre choix : ");

                    if (!int.TryParse(Console.ReadLine(), out int choixRecherche))
                    {
                        Console.WriteLine("Choix invalide.");
                        break;
                    }

                    switch (choixRecherche)
                    {
                    case 1:

                         Console.Write("Entrez le nom du produit : ");
                         string nomRecherche = Console.ReadLine() ?? "";

                         stock.RechercherParNom(nomRecherche);

                         break;

                    case 2:

                        Console.WriteLine("\n===== RECHERCHE PAR PRIX =====");
                        Console.WriteLine("1. Prix inférieur");
                        Console.WriteLine("2. Prix supérieur");
                        Console.WriteLine("3. Prix égal");
                        Console.Write("Votre choix : ");

                        if (!int.TryParse(Console.ReadLine(), out int critere))
                        {
                            Console.WriteLine("Critère invalide.");
                            break;
                        }

                        Console.Write("Entrez le prix : ");

                        if (!double.TryParse(Console.ReadLine(), out double prixRecherche)
                            || prixRecherche < 0)
                        {
                            Console.WriteLine("Prix invalide.");
                            break;
                        }

                        stock.RechercherParPrix(prixRecherche, critere);

                        break;

                    default:

                        Console.WriteLine("Choix de recherche incorrect.");

                        break;
    }

    break;
   

                case 0:

                    Console.WriteLine("Fermeture du programme.");

                    break;

                default:

                    Console.WriteLine("Choix incorrect.");

                    break;
            }

        } while (choix != 0);
    }
}
```

Etape 6: Modéliser la classe "stock.json"

Dans la classe "stock.json":
```javascript
{
  "Produits": [
    {
      "Id": 1,
      "Nom": "Clavier",
      "Prix": 49.9
    },
    {
      "Id": 2,
      "Nom": "Souris",
      "Prix": 25.5
    },
    {
      "Id": 3,
      "Nom": "Ecran",
      "Prix": 104
    }
  ],
  "Quantites": {
    "1": 10,
    "2": 15,
    "3": 10
  }
}
```
Etape 7: Teste de l'application console
![image](https://hackmd.io/_uploads/HJe1igllml.png)
