---
title: Jeux 2d sous Unity

---

**Etape 1 - Préparation du Projet**
1. Il faudra séléctionnez "Universal 2D" et cliquez ensuite sur "Créer un projet" cela peut prendre quelque minute.
![image](https://hackmd.io/_uploads/rkppOVpgml.png)

Une fois le projet créer
![image](https://hackmd.io/_uploads/BkX7MBTxXl.png)

2. Aprés avoir créer le projet il faudra allez dans le Unity store et installez et importer les Assets suivants
![Capture d'écran 2026-12-14 111846](https://hackmd.io/_uploads/Hk9oMr6gQg.png)
![Capture d'écran 2026-12-14 111853](https://hackmd.io/_uploads/r1NnfSagQe.png)
![Capture d'écran 2026-12-14 111905](https://hackmd.io/_uploads/r122MSpeQx.png)

**Etape 2 - Mouvement du joueur**
1. Une fois dans le projet supprimez les fichier suivants dans le fichier "FreePixelMob" on ne gardera que SlimeA.
![image](https://hackmd.io/_uploads/rkTWNSaxQe.png)

2. Séléctionner ensuite l'un des sprite du slime et mettez le dans Hierarchy, changez ensuite sa taille (Scale) pour 7,7,1, rajoutez aussi un "rigidbody 2d" dans "Add component" et changez le nom pour "Player"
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
1.
![image](https://hackmd.io/_uploads/BJUsXDalXl.png)
![image](https://hackmd.io/_uploads/ryHVDDTxXx.png)











