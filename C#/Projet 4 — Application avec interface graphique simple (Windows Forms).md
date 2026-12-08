---
title: Projet 4 — Application avec interface graphique simple (Windows Forms)

---

Etape  1: Création du Projet

Danns Vscode ouvrez le terminal et entrez cette commande: 
dotnet new winforms -n GestionStockGUI
cd GestionStockGUI
code .

![Capture d'écran 2026-12-04 101932](https://hackmd.io/_uploads/rJu-LWlx7g.png)

Etape 2: Organisation des fichiers
![image](https://hackmd.io/_uploads/r1zBv-exXg.png)

Etape 3: Organisation des classes

Produit
```csharp

public class Produit
{
    public int Id { get; set; }
    public string Nom { get; set; }
    public double Prix { get; set; }

    // Constructeur vide nécessaire pour la désérialisation JSON
    public Produit()
    {
        Nom = "";
    }

    public Produit(int id, string nom, double prix)
    {
        Id = id;
        Nom = nom;
        Prix = prix;
    }
}

```

Stock

```csharp

using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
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

    public List<Produit> ObtenirProduits()
    {
        return new List<Produit>(produits);
    }

    public int ObtenirQuantite(int id)
    {
        return quantites.ContainsKey(id) ? quantites[id] : 0;
    }

    public int ProchainId()
    {
        return produits.Count == 0 ? 1 : produits.Max(p => p.Id) + 1;
    }

    public bool Ajouter(Produit produit, int quantite, out string message)
    {
        if (produit == null || string.IsNullOrWhiteSpace(produit.Nom))
        {
            message = "Le nom du produit est obligatoire.";
            return false;
        }

        if (produit.Prix < 0 || quantite < 0)
        {
            message = "Le prix et la quantité doivent être positifs ou nuls.";
            return false;
        }

        if (produits.Any(p => p.Id == produit.Id))
        {
            message = "Cet identifiant existe déjà.";
            return false;
        }

        produits.Add(produit);
        quantites[produit.Id] = quantite;

        return Sauvegarder(out message);
    }

    public bool Modifier(int id, string nom, double prix,
        int quantite, out string message)
    {
        Produit produit = produits.FirstOrDefault(p => p.Id == id);

        if (produit == null)
        {
            message = "Produit introuvable.";
            return false;
        }

        if (string.IsNullOrWhiteSpace(nom) || prix < 0 || quantite < 0)
        {
            message = "Veuillez vérifier les informations.";
            return false;
        }

        produit.Nom = nom;
        produit.Prix = prix;
        quantites[id] = quantite;

        return Sauvegarder(out message);
    }

    public bool Supprimer(int id, out string message)
    {
        Produit produit = produits.FirstOrDefault(p => p.Id == id);

        if (produit == null)
        {
            message = "Produit introuvable.";
            return false;
        }

        produits.Remove(produit);
        quantites.Remove(id);

        return Sauvegarder(out message);
    }

    public bool Retirer(int id, int quantite, out string message)
    {
        if (!quantites.ContainsKey(id))
        {
            message = "Produit introuvable.";
            return false;
        }

        if (quantite <= 0 || quantites[id] < quantite)
        {
            message = "Quantité invalide ou stock insuffisant.";
            return false;
        }

        quantites[id] -= quantite;

        return Sauvegarder(out message);
    }

    public List<Produit> RechercherParNom(string nom)
    {
        return produits
            .Where(p => p.Nom.Contains(nom,
                StringComparison.OrdinalIgnoreCase))
            .ToList();
    }

    public List<Produit> RechercherParPrix(double prix, int critere)
    {
        switch (critere)
        {
            case 1:
                return produits.Where(p => p.Prix < prix).ToList();

            case 2:
                return produits.Where(p => p.Prix > prix).ToList();

            case 3:
                return produits.Where(p => p.Prix == prix).ToList();

            default:
                return new List<Produit>();
        }
    }

    public bool Sauvegarder(out string message)
    {
        try
        {
            var donnees = new
            {
                Produits = produits,
                Quantites = quantites
            };

            string json = JsonSerializer.Serialize(
                donnees,
                new JsonSerializerOptions { WriteIndented = true });

            File.WriteAllText(cheminFichier, json);

            message = "Sauvegarde effectuée.";
            return true;
        }
        catch (Exception ex)
        {
            message = "Erreur de sauvegarde : " + ex.Message;
            return false;
        }
    }

    private void Charger()
    {
        if (!File.Exists(cheminFichier))
            return;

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
        }
        catch
        {
            produits = new List<Produit>();
            quantites = new Dictionary<int, int>();
        }
    }
}

```

Program
```csharp

using System;
using System.Windows.Forms;

internal static class Program
{
    [STAThread]
    static void Main()
    {
        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);

        Application.Run(new MainForm());
    }
}

```

MainForm:
```csharp

using System;
using System.Drawing;
using System.Windows.Forms;

public class MainForm : Form
{
    private Stock stock = new Stock();
    private DataGridView tableau;

    public MainForm()
    {
        Text = "Gestion du stock";
        Size = new Size(950, 600);
        StartPosition = FormStartPosition.CenterScreen;

        Label titre = new Label();
        titre.Text = "GESTION DU STOCK";
        titre.Font = new Font("Arial", 20, FontStyle.Bold);
        titre.Location = new Point(330, 20);
        titre.AutoSize = true;
        Controls.Add(titre);

        tableau = new DataGridView();
        tableau.Location = new Point(30, 80);
        tableau.Size = new Size(870, 350);
        tableau.ColumnCount = 4;

        tableau.Columns[0].Name = "ID";
        tableau.Columns[1].Name = "Nom";
        tableau.Columns[2].Name = "Prix";
        tableau.Columns[3].Name = "Quantité";

        tableau.AutoSizeColumnsMode =
            DataGridViewAutoSizeColumnsMode.Fill;

        tableau.ReadOnly = true;
        tableau.SelectionMode =
            DataGridViewSelectionMode.FullRowSelect;
        tableau.MultiSelect = false;
        tableau.AllowUserToAddRows = false;

        Controls.Add(tableau);

        CreerBouton("Ajouter", 30, 470, Ajouter);
        CreerBouton("Modifier", 180, 470, Modifier);
        CreerBouton("Supprimer", 330, 470, Supprimer);
        CreerBouton("Retirer", 480, 470, Retirer);
        CreerBouton("Actualiser", 630, 470, Actualiser);

        Actualiser(null, EventArgs.Empty);
    }

    private void CreerBouton(string texte, int x, int y,
        EventHandler action)
    {
        Button bouton = new Button();
        bouton.Text = texte;
        bouton.Location = new Point(x, y);
        bouton.Size = new Size(120, 40);
        bouton.Click += action;
        Controls.Add(bouton);
    }

    private void Actualiser(object sender, EventArgs e)
    {
        tableau.Rows.Clear();

        foreach (Produit p in stock.ObtenirProduits())
        {
            tableau.Rows.Add(
                p.Id,
                p.Nom,
                p.Prix,
                stock.ObtenirQuantite(p.Id)
            );
        }
    }

    private void Ajouter(object sender, EventArgs e)
    {
        string nom = DemanderTexte("Nom du produit :");

        if (nom == null) return;

        if (!double.TryParse(
            DemanderTexte("Prix du produit :"),
            out double prix) || prix < 0)
        {
            MessageBox.Show("Prix invalide.");
            return;
        }

        if (!int.TryParse(
            DemanderTexte("Quantité :"),
            out int quantite) || quantite < 0)
        {
            MessageBox.Show("Quantité invalide.");
            return;
        }

        Produit produit = new Produit(
            stock.ProchainId(), nom, prix);

        if (stock.Ajouter(produit, quantite, out string message))
            MessageBox.Show(message);
        else
            MessageBox.Show(message);

        Actualiser(null, EventArgs.Empty);
    }

    private void Modifier(object sender, EventArgs e)
    {
        if (tableau.SelectedRows.Count == 0)
        {
            MessageBox.Show("Sélectionnez un produit.");
            return;
        }

        int id = Convert.ToInt32(
            tableau.SelectedRows[0].Cells[0].Value);

        string nom = DemanderTexte("Nouveau nom :");
        if (nom == null) return;

        if (!double.TryParse(
            DemanderTexte("Nouveau prix :"),
            out double prix) || prix < 0)
        {
            MessageBox.Show("Prix invalide.");
            return;
        }

        if (!int.TryParse(
            DemanderTexte("Nouvelle quantité :"),
            out int quantite) || quantite < 0)
        {
            MessageBox.Show("Quantité invalide.");
            return;
        }

        stock.Modifier(id, nom, prix, quantite, out string message);
        MessageBox.Show(message);
        Actualiser(null, EventArgs.Empty);
    }

    private void Supprimer(object sender, EventArgs e)
    {
        if (tableau.SelectedRows.Count == 0)
        {
            MessageBox.Show("Sélectionnez un produit.");
            return;
        }

        int id = Convert.ToInt32(
            tableau.SelectedRows[0].Cells[0].Value);

        DialogResult choix = MessageBox.Show(
            "Voulez-vous vraiment supprimer ce produit ?",
            "Confirmation",
            MessageBoxButtons.YesNo);

        if (choix == DialogResult.Yes)
        {
            stock.Supprimer(id, out string message);
            MessageBox.Show(message);
            Actualiser(null, EventArgs.Empty);
        }
    }

    private void Retirer(object sender, EventArgs e)
    {
        if (tableau.SelectedRows.Count == 0)
        {
            MessageBox.Show("Sélectionnez un produit.");
            return;
        }

        int id = Convert.ToInt32(
            tableau.SelectedRows[0].Cells[0].Value);

        if (!int.TryParse(
            DemanderTexte("Quantité à retirer :"),
            out int quantite))
        {
            MessageBox.Show("Quantité invalide.");
            return;
        }

        stock.Retirer(id, quantite, out string message);
        MessageBox.Show(message);
        Actualiser(null, EventArgs.Empty);
    }

    private string DemanderTexte(string message)
    {
        Form fenetre = new Form();
        fenetre.Text = "Saisie";
        fenetre.Size = new Size(350, 160);
        fenetre.StartPosition = FormStartPosition.CenterParent;

        Label label = new Label();
        label.Text = message;
        label.Location = new Point(15, 15);
        label.AutoSize = true;

        TextBox champ = new TextBox();
        champ.Location = new Point(15, 45);
        champ.Width = 300;

        Button valider = new Button();
        valider.Text = "Valider";
        valider.DialogResult = DialogResult.OK;
        valider.Location = new Point(15, 80);

        Button annuler = new Button();
        annuler.Text = "Annuler";
        annuler.DialogResult = DialogResult.Cancel;
        annuler.Location = new Point(110, 80);

        fenetre.Controls.Add(label);
        fenetre.Controls.Add(champ);
        fenetre.Controls.Add(valider);
        fenetre.Controls.Add(annuler);

        fenetre.AcceptButton = valider;
        fenetre.CancelButton = annuler;

        if (fenetre.ShowDialog() == DialogResult.OK)
            return champ.Text;

        return null;
    }
}
```

4. Enfin lancer le Programme


