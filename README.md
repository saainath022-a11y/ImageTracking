# Ex3---Hurdle-Game-2D
## AIM:
To develop a 2D game using C# program in unity.

## ALGORITHM:
### STEP 1:
Create a 2D project in unity.

### STEP 2:
Add player,hurdles,coins,track in the frame and add the valid collider2D component.

### STEP 3:
Click Assets->Create-># Script.

### STEP 4:
create player.cs and coinmanger script and add c# code.

### STEP 5:
Click canvas->Gamemanager->add Score and value.

### STEP 6:
Drag the script to player and coin.

### STEP 7:
Run the scene and display the output.

## PROGRAM:




### player.cs :

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using System.Threading;

public class player : MonoBehaviour
{
    public float speed;
    public float jumpforce;
    private Rigidbody2D rb;
    public CoinManager cc;
    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    // Update is called once per frame
    void Update()
    {
        float moveinp = Input.GetAxisRaw("Horizontal");
        transform.position += new Vector3(moveinp, 0, 0) * speed * Time.deltaTime;

        if (Input.GetKeyDown(KeyCode.Space) && Mathf.Abs(rb.velocity.y) < 0.001f)
        {
            rb.AddForce(new Vector2(0, jumpforce), ForceMode2D.Impulse);
        }
    }
    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.CompareTag("Destroy"))
        {
            cc.coincount++;
            Destroy(collision.gameObject);
        }
    }
}

```
### CoinManager.cs :

```C#

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class CoinManager : MonoBehaviour
{
    public int coincount;
    public Text value;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        value.text = coincount.ToString(); 
    }
}

```
## OUTPUT:

<img width="1261" height="746" alt="image" src="https://github.com/user-attachments/assets/174e6e64-8f32-4528-b6e6-c24a3690a007" />



<img width="1265" height="747" alt="image" src="https://github.com/user-attachments/assets/7c41dc6f-d051-4944-93e7-4d7bbba5287c" />


## RESULT:

Thus a 2D game using C# program in unity is developed successfully.
