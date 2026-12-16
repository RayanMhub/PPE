---
title: Jeux 2d sous Unity

---

**Création de jeux 2D sous Unity (C#)**
---
**Etape 1 - Préparation du Projet**
1. Il faudra séléctionnez "Universal 2D" et cliquez ensuite sur "Créer un projet" cela peut prendre quelque minute.
![image](https://hackmd.io/_uploads/rkppOVpgml.png)

Une fois le projet créer
![image](https://hackmd.io/_uploads/BkX7MBTxXl.png)

2. Aprés avoir créer le projet il faudra allez dans le Unity store et installez et importer les Assets suivants:

Asset du Tilemap: https://assetstore.unity.com/packages/2d/environments/free-pixel-art-kit-211149
Asset du joueur:https://assetstore.unity.com/packages/2d/characters/free-pixel-mob-113577
Asset des sfx:https://assetstore.unity.com/packages/audio/sound-fx/8-bit-sfx-ui-sounds-379104

**Etape 2 - Mouvement du joueur**
1. Une fois dans le projet supprimez les fichier suivants dans le fichier "FreePixelMob" on ne gardera que SlimeA.
![image](https://hackmd.io/_uploads/rkTWNSaxQe.png)

2. Séléctionner ensuite l'un des sprite du slime et mettez le dans Hierarchy, changez ensuite sa taille (Scale) pour 7,7,1, rajoutez aussi un "rigidbody 2d" dans "Add component" et changez le nom pour "Player". Dans "Rigidbody 2D" n'oubliez de check "Freeze Rotation Z" dans "Constraints"
![image](https://hackmd.io/_uploads/BJE3Hrpg7x.png)

3. Ajoutez ensuite en sol en faisant clique droit sur Hierarchy->2D Object->Sprite->Cube, nommez le "Ground", ajustez le à en faire un sol. Dans Add Component ajoutez un "box collider 2D", faites de même pour "Player". Dans "Ground" cliquez sur "Layer"->"Add Layer" et dans "User Layer 6" écrivez "Ground" enfin récliquer sur "Layer" et séléctionnez "Ground"
![image](https://hackmd.io/_uploads/BktzYrpg7l.png)

4. Dans "Player" faites un clique droit puis "Create empty" et nommez le "GroundCheck". Mettez au pied du slime
![image](https://hackmd.io/_uploads/HJBKFHpemx.png)

5. Créer ensuite un dossier "Scripts" dans "Assets". Faites un un clique droit dans "Assets"->"Create"->"File". Dans "File" faites un clique droit->"Create"->"MonoBehaviour Script". Nommez le script "Player Mouvement". Dans le Script "PlayerMouvement" entrez ceci:

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMovement : MonoBehaviour
{
    public float moveSpeed = 5f;
    public float jumpForce = 10f;

    public Transform groundCheck;
    public float groundCheckRadius = 0.2f;
    public LayerMask groundLayer;

    private Rigidbody2D rb;
    private float moveInput;
    private bool isGrounded;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        CheckGround();
        GetInput();
        HandleJump();
        FlipSprite();
    }

    private void FixedUpdate()
    {
        Move();
    }

    void GetInput()
    {
        moveInput = 0f;

        if (Keyboard.current.aKey.isPressed || Keyboard.current.leftArrowKey.isPressed)
            moveInput = -1f;

        if (Keyboard.current.dKey.isPressed || Keyboard.current.rightArrowKey.isPressed)
            moveInput = 1f;
    }

    void Move()
    {
        rb.linearVelocity = new Vector2(moveInput * moveSpeed, rb.linearVelocityY);
    }

    void FlipSprite()
    {
        if (moveInput > 0)
            transform.localScale = new Vector3(-7, 7, 1);
        else if(moveInput < 0)
            transform.localScale = new Vector3(7, 7, 1);
    }

    void HandleJump()
    {
        if (Keyboard.current.spaceKey.wasPressedThisFrame && isGrounded)
        {
            Jump();
        }
    }

    void Jump()
    {
        rb.linearVelocityY = jumpForce;
    }

    void CheckGround()
    {
        isGrounded = Physics2D.OverlapCircle(groundCheck.position, groundCheckRadius, groundLayer);
    }
}
```

6. Dans le "Player" dans "add component" ajoutez le script "PlayerMouvement" puis rentrez ces paramètres suivant:
![image](https://hackmd.io/_uploads/ryOEbwalQg.png)

**Etape 3 - Animation**

1. Pour créer les animation du joueur il faudra cliquer sur "Windows"->"Animation"->"Animation" et mettre l'onglet là où ça vous convient.
![image](https://hackmd.io/_uploads/BJUsXDalXl.png)

2. Dans l'onglet "Animation" cliquez sur "Create" et nommez l'animation "Player_Idle". Créer un dossier "Animation" dans "Asset" c'est là que vous mettrez toutes vos animations. Dans "Animation" cliquez sur "Player_Idle"->"Create New Clip" pour créer les autres animations, créer "Player_Run", "Player_Jump" et "Player_Fall". Afin de faire les animations du joueur utiliser les sprites disponible dans "FreePixelMob"
![image](https://hackmd.io/_uploads/ryHVDDTxXx.png)

3. Dans "PlayerMovement" nous allons rajouter des lignes

3.1. Ajouter entre le "private Rigidbody2D rb;" et "private float moveInput;":
```csharp
private Animator animator;
```
![image](https://hackmd.io/_uploads/BkxrepJWQx.png)

3.2. Ajouter dans "void Start":

```csharp
animator = GetComponent<Animator>();
```
![image](https://hackmd.io/_uploads/Hyx4la1Wmx.png)

3.3. A la fin de "PlayerMovement" ajouter:

```csharp
void UpdateAnimation()
    {
        if (!isGrounded)
        {
            if (rb.linearVelocityY > 0)
                animator.Play("Player_Jump");
            else
                animator.Play("Player_Fall");
        }
        else if(moveInput != 0)
        {
            animator.Play("Player_Run");
        }
        else
        {
            animator.Play("Player_Idle");
        }
    }
```

3.4. Dans "void Update" Ajoutez:
```csharp
UpdateAnimation();
```
![image](https://hackmd.io/_uploads/ByZbNay-me.png)

**Etape 4 - Tilemap**

Une tilemap est une grille 2D composée de petites images réutilisables assemblées pour construire un niveau de jeu, un décor ou une carte.

1. Aller dans "Windows"->"2D"->"Tile Palette". Etant donner que nous avions déjà le tilemap que nous avons installé dans le unity store nous avons déjà les outils nécaissaire.
![Capture d'écran 2026-12-16 094955](https://hackmd.io/_uploads/HJFvb0kZ7x.png)

2. Dans "Hierarchy" faites un clique droit aller dans "2D Object"->"Tilemap"->"Rectangular". Une fois l'onglet "Grid" dans "Hierarchy" changez le nom du "Tilemap" sous "Grid" en "Ground". Vous pouvez supprimer le précédant "Ground". Changez ensuite le layer de "Ground" en "Ground". Enfin ajoutez un "Tilemap Collider 2D" dans "Ground" afin de pouvoir avoir des collisions
![image](https://hackmd.io/_uploads/Bk-S4C1ZXx.png)

**Etape 5 - points de vie, ennemis et dégâts**

1. Point de vie du joueur

1.1. Dans votre dossier "Script" créer un nouveau monobehaviour script appelé "PlayerHealth"

Script de "PlayerHealth":
```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class PlayerHealth : MonoBehaviour
{
    public int maxHealth = 3;
    public float invicibleTime = 1f;

    private int currentHealth;
    private float invicibleTimer;


    void Start()
    {
        currentHealth = maxHealth;
    }

    void Update()
    {
        invicibleTimer -= Time.deltaTime;
    }

    private void OnCollisionStay2D(Collision2D collision)
    {
        CheckForDamage(collision.gameObject);
    }

    private void OnTriggerStay2D(Collider2D collision)
    {
        CheckForDamage(collision.gameObject);
    }

    void CheckForDamage(GameObject obj)
    {
        if (obj.layer == LayerMask.NameToLayer("Damage"))
        {
            TakeDamage(1);
        }
    }

    public void TakeDamage(int amount)
    {
        if (invicibleTimer > 0) return;

        currentHealth -= amount;
        invicibleTimer = invicibleTime;

        if(currentHealth <= 0)
        {
            Die();
        }
    }

    void Die()
    {
        SceneManager.LoadScene(SceneManager.GetActiveScene().name);
    }
}
```
Ajouter ensuite le script "Playerhealth" dans "Player" en cliquant "Add Component" dans "Inspector"

2. Pour vérifier que le joueur prends bien des dommages nous allons mettre un obstacle qui lui inflige des dégâts.

2.1. Allez dans "Assets" -> "PolyMeshWoorld" -> "2D SideScroller Pixel Art Kit Free" -> "TileMap" -> "Sprites" puis séléctionnez "S_items 2_75 (Sprite)" et rajoutez-le dans "Scene", vous pouvez le renommer "spike". Dans le "Inspector" de "spike" ajoutez un "box collider 2D" ajustez ensuite le hitbox du spike. Enfin changez enfin le layer du "spike" en "Damage"

![image](https://hackmd.io/_uploads/rJmDwJx-ml.png)

2.2. il faudra rajouter ces lignes de codes afin que la prise dégâts soi clair

-Dans "PlayerMouvement" changez le "void Jump" en "public void Jump"
![image](https://hackmd.io/_uploads/B14mx-gZXl.png)

-Dans "PlayerHealth" ajoutez cette ligne:
```csharp
private PlayerMovement playerMovement;
```
juste après "private float invicibleTimer"
![Capture d'écran 2026-12-16 131345](https://hackmd.io/_uploads/Syef-bl-Xg.png)

-Ajoutez cette ligne dans le "void Start":
```csharp
playerMovement = GetComponent<PlayerMovement>();
```
![image](https://hackmd.io/_uploads/BkF9-WeZme.png)

-Ajoutez cette ligne dans le "public void TakeDamage":
```csharp
playerMovement.Jump();
```
![image](https://hackmd.io/_uploads/H1JpG-eWXg.png)

3. L'ennemi

3.1. Aller dans "Asset"->"FreePixelMob" puis mettez le "Slime_13" dans "Scene" que vous renommer en "Enemy". Changez son "Layer" en "Damage", changez aussi sa couleur pour qu'il se démarque du joueur. Enfin dans le Inspector ajoutez un "box collider 2D" et ajustez sa hitbox.
![image](https://hackmd.io/_uploads/rJBZOZx-Qx.png)

3.2 Allez dans "Scripts" et créer un nouveau "MonoBehaviour Script" appelé "EnemyPatrol"

-Script du "EnemyPatrol":
```csharp
using UnityEngine;

public class EnemyPatrol : MonoBehaviour
{
    public float speed = 2f;
    public Transform pointA;
    public Transform pointB;

    private Vector3 targetPosition;
    private Vector3 posA;
    private Vector3 posB;

    void Start()
    {
        posA = pointA.position;
        posB = pointB.position;
        targetPosition = posA;
    }

    void Update()
    {
        Patrol();
        FlipSprite();
    }

    void Patrol()
    {
        transform.position = Vector3.MoveTowards(transform.position, targetPosition, speed * Time.deltaTime);
        
        if (Vector3.Distance(transform.position, targetPosition) < 0.1f)
        {
            if (targetPosition == posA)
                targetPosition = posB;
            else
                targetPosition = posA;
        }
    }

    void FlipSprite()
    {
        if (targetPosition.x > transform.position.x)
            transform.localScale = new Vector3(-7, 7, 1);
        else
            transform.localScale = new Vector3(7, 7, 1);
    }
} 
```
3.3. Dans "Hierarchy" créer un "PointA" et "PointB" dans "Enemy" en faisant clique droit dessus et séléctionnez "Creat Empty". Placer ensuite
![Capture d'écran 2026-12-16 142429](https://hackmd.io/_uploads/rkC2GMlbQx.png)

3.3.1 Dans le "Inspector" de "Enemy" ajoutez le script "EnemyPatrol" et mettez le PointA et PointB dans les emplacement indiquez.
![Capture d'écran 2026-12-16 142507](https://hackmd.io/_uploads/rJ-YVGg-ml.png)


**Etape 6 - Collectibles**