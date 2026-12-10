---
title: 'Projet 5 — Mini-projet : moteur de règles simple pour un cas métier'

---

Etape 1: Créer le projet C#

![image](https://hackmd.io/_uploads/Hy2X4JVx7g.png)


Etape 2: Créer la classe Client.cs

Code: 
```csharp

public class Client
{
    public string Nom { get; set; }
    public int Age { get; set; }
    public decimal MontantCommande { get; set; }
    public bool EstPremium { get; set; }

    public Client(string nom, int age, decimal montantCommande, bool estPremium)
    {
        Nom = nom;
        Age = age;
        MontantCommande = montantCommande;
        EstPremium = estPremium;
    }
}

```

Etape 3: Créer l'interface IRegle.cs

Code: 

```csharp

public interface IRegle
{
    string Nom { get; }

    bool Verifier(Client client);
}

```

Etape 4: Créer les différentes règles métier

4.1 Règle concernant l'âge – RegleAge.cs

Code: 
```csharp

public class RegleAge : IRegle
{
    public string Nom => "Âge minimum";

    public bool Verifier(Client client)
    {
        return client.Age >= 18;
    }
}

```

4.2 Règle concernant le montant – RegleMontant.cs

Code: 
```csharp

public class RegleMontant : IRegle
{
    public string Nom => "Montant minimum";

    public bool Verifier(Client client)
    {
        return client.MontantCommande >= 100;
    }
}

```

4.3 Règle concernant le statut Premium – ReglePremium.cs

Code: 
```csharp

public class ReglePremium : IRegle
{
    public string Nom => "Statut Premium";

    public bool Verifier(Client client)
    {
        return client.EstPremium;
    }
}

```

Etape 5: Créer le moteur d'évaluation – MoteurRegles.cs

Code:

```csharp

public class MoteurRegles
{
    private List<IRegle> regles;

    public MoteurRegles()
    {
        regles = new List<IRegle>
        {
            new RegleAge(),
            new RegleMontant()
        };
    }

    public bool Evaluer(Client client)
    {
        bool eligible = true;

        Console.WriteLine("\n--- Vérification des règles ---");

        foreach (IRegle regle in regles)
        {
            bool resultat = regle.Verifier(client);

            Console.WriteLine(
                regle.Nom + " : " +
                (resultat ? "Validé" : "Refusé")
            );

            if (!resultat)
            {
                eligible = false;
            }
        }

        return eligible;
    }
}

```

Etape 6: Programmer le fichier Program.cs

Code:
```csharp

using System;
using System.Collections.Generic;

class Program
{
    static void Main(string[] args)
    {
        MoteurRegles moteur = new MoteurRegles();

        List<Client> clients = new List<Client>
        {
            new Client("Alice", 25, 150, true),
            new Client("Bob", 16, 200, true),
            new Client("Charlie", 30, 50, false),
            new Client("David", 40, 300, false)
        };

        foreach (Client client in clients)
        {
            Console.WriteLine("\n======================");
            Console.WriteLine("Client : " + client.Nom);

            bool eligible = moteur.Evaluer(client);

            if (eligible)
            {
                decimal remise = 10;

                if (client.EstPremium)
                {
                    remise += 5;
                }

                Console.WriteLine("Décision : Éligible");
                Console.WriteLine("Remise : " + remise + "%");
            }
            else
            {
                Console.WriteLine("Décision : Non éligible");
                Console.WriteLine("Remise : 0%");
            }
        }
    }
}

```

Etape 7: Tester le programme

