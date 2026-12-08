---
title: Projet 2 — Algorithme de tri et de recherche appliqué à un jeu de données

---

Etape 1: Création du projet
![image](https://hackmd.io/_uploads/rkm57IpyXx.png)

Etape 2: Classe Client

1.  Créer une classe client
![image](https://hackmd.io/_uploads/Hkr6pUp1Xx.png)

2. code de la classe client:
```csharp
class Client
{
    public int Id { get; set; }
    public string Nom { get; set; }
    public string Prenom { get; set; }
    public int Age { get; set; }

    public Client(int id, string nom, string prenom, int age)
    {
        Id = id;
        Nom = nom;
        Prenom = prenom;
        Age = age;
    }
}
```

Etape 3: Générer les données clients

Dans la classe Program:
```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        List<Client> clients = new List<Client>();

        Random random = new Random();

        string[] noms = { "Martin", "Dupont", "Durand",
                          "Bernard", "Petit", "Moreau" };

        string[] prenoms = { "Lucas", "Emma", "Louis",
                             "Chloe", "Hugo", "Lea" };

        for (int i = 1; i <= 500; i++)
        {
            Client client = new Client(
                i,
                noms[random.Next(noms.Length)],
                prenoms[random.Next(prenoms.Length)],
                random.Next(18, 80)
            );

            clients.Add(client);
        }

        Console.WriteLine("Nombre de clients : " + clients.Count);
    }
}
```
Etape 4: Programmer un tri manuel

Ajout dans la classe Program:
```csharp
static void TriManuel(List<Client> clients)
{
    for (int i = 0; i < clients.Count - 1; i++)
    {
        for (int j = 0; j < clients.Count - i - 1; j++)
        {
            if (string.Compare(
                clients[j].Nom,
                clients[j + 1].Nom) > 0)
            {
                Client temp = clients[j];

                clients[j] = clients[j + 1];

                clients[j + 1] = temp;
            }
        }
    }
}
```

Etape 5: Programmer une recherche manuelle

Ajout dans la classe Program:
```csharp
static Client RechercherClient(List<Client> clients, int id)
{
    foreach (Client client in clients)
    {
        if (client.Id == id)
        {
            return client;
        }
    }

    return null;
}
```
Etape 6: Comparer avec les méthodes natives C#

Ajout dans la classe Program:

1. Pour le Tri:
```csharp
Client[] clientsArray = clients.ToArray();

Array.Sort(clientsArray, (a, b) =>
    string.Compare(a.Nom, b.Nom));
```

2. Pour la recherche:
```csharp
Client resultat = clients.Find(c => c.Id == 250);
```
Etape 7: Mesurer les performances

Ajout dans laa classe Program:

1. Ajout en haut du fichier:
```csharp
using System.Diagnostics;
```

2. Mesure du tri manuel:
```csharp
Stopwatch chrono = new Stopwatch();

List<Client> copieManuelle = new List<Client>(clients);

chrono.Start();

TriManuel(copieManuelle);

chrono.Stop();

Console.WriteLine("Tri manuel : " +
    chrono.ElapsedMilliseconds + " ms");
```

3. Mesure du tri natif:
```csharp
Client[] copieNative = clients.ToArray();

chrono.Restart();

Array.Sort(copieNative, (a, b) =>
    string.Compare(a.Nom, b.Nom));

chrono.Stop();

Console.WriteLine("Tri natif : " +
    chrono.ElapsedMilliseconds + " ms");
```
4. Mesure de la recherche manuelle:
```csharp
chrono.Restart();

Client recherche1 = RechercherClient(clients, 250);

chrono.Stop();

Console.WriteLine("Recherche manuelle : " +
    chrono.ElapsedMilliseconds + " ms");
```

5. Mesure de la recherche native:
```csharp
chrono.Restart();

Client recherche2 = clients.Find(c => c.Id == 250);

chrono.Stop();

Console.WriteLine("Recherche native : " +
    chrono.ElapsedMilliseconds + " ms");
```
Etape 8: Réssultat
![image](https://hackmd.io/_uploads/rJzNAvp1Xe.png)














