# Explanation Of Algorithms

I found an excellent tutorial on YouTube for creating a Slender-like game from user1 productions, from which I followed a guide to create some of the more comprehensive code like the enemy AI and Flashlight mechanics.  I found this really helpful as this is the first time I'm making a 3D game in unity as well as the first time I'm making a horror based game as well. This was an invaluable asset when creating my project. I had help from peers whenever I did get stuck and my UI code is pulled from a previous project + further built upon in this project.

## Player Movement 

The player movement script I used for the project was based off of one I had been previously given for  another project, with minimal programming needed for it to function. Player movement scrips are usually the easiest thing to start with when developing a project and provide a good base to build off when developing a game. I was fortunate to have both a player controller and a prefab for the player, allowing me to focus primarily on inputting this is the way I wanted into my game. I added to the capsule what I dubbed a reach tool, a cube that allows me to see in scene what direction the player faces and gives me a visual of the reach from player to object. This is incredibly helpful when making a game focused on item collection, as having the objects in reach whilst not displaying the text that prompts the player to pick the item up can be somewhat finicky without having an idea of what that range looks like.
![image](https://github.com/user-attachments/assets/8bfd873e-a699-4fa3-9f39-173642b525cf)


using System.Collections;
using System.Collections.Generic;
using UnityEngine;

namespace PlayerController
{
    [RequireComponent(typeof(CharacterController))]
    public class PlayerController : MonoBehaviour
    {

        // Components
        private CharacterController cc => this.GetComponent<CharacterController>();
        private Camera playerCamera;
         
        // Inputs
        private Vector3 inputDirectionMovement;
        private Vector3 inputMouseDirection;

        // Editable variables
        [SerializeField, Tooltip("Walk speed of the player")]
        private float speed = 3;
        [SerializeField, Tooltip("Screen rotation speed")]
        private float mouseSensitivity = 100;
      

        // Physics
        private Vector3 playerVelocity;
        private bool isGrounded;

        // Debug stop moving mouse down in editor
        int frameCounter = 0;


        // Calls on start
        private void Start()
        {
            // Gets the players camera in the child
            playerCamera = this.GetComponentInChildren<Camera>();
            Cursor.visible = false;
            // Logs an error if there is no camera
            if (playerCamera == null)
            {
                Debug.LogError("NO CAMERA ASSIGNED TO PLAYER");
            }
        }

        // Update is called once per frame
        void Update()
        {
            MouseInput();
            // Apply mavity and movement
            cc.Move((MovementDirection() * Time.deltaTime) + (playerVelocity * Time.deltaTime));
        }

      
        private Vector3 MovementDirection()
        {
            // Assign a vector 3 with the raw input
            inputDirectionMovement.x = Input.GetAxisRaw("Horizontal");
            inputDirectionMovement.z = Input.GetAxisRaw("Vertical");
            // Clamp the magnitude of the input to stop players from moving quicker diagonally
            inputDirectionMovement = Vector3.ClampMagnitude(inputDirectionMovement, 1);
            // Assign movement vector
            return(this.transform.right * inputDirectionMovement.x * speed + this.transform.forward * inputDirectionMovement.z * speed);
        }

   
        private void MouseInput()
        {           
            if(frameCounter < 5)
            {
                frameCounter++;
                Input.ResetInputAxes();
            }
            // Assign the current mouse input to x
            inputMouseDirection.x = Input.GetAxisRaw("Mouse X");
            // Add the mouse direction to the z and clamp it
            inputMouseDirection.z = Mathf.Clamp(inputMouseDirection.z - Input.GetAxisRaw("Mouse Y") * Time.deltaTime * mouseSensitivity, -80, 80);
            // Rotate around the yaw using the x
            this.gameObject.transform.Rotate(new Vector3(0, inputMouseDirection.x * Time.deltaTime * mouseSensitivity, 0));
            // If the camera is not null, set the local rotation to the clamped mouse direction
            if (playerCamera != null)
            {
                playerCamera.gameObject.transform.localRotation = Quaternion.Euler(new Vector3(inputMouseDirection.z, 0, 0));
            }
            else
            {
                Debug.LogWarning("There is no camera attached to the player");
            }
        }
    }
}



## Flashlight Mechanic
The Flashlight consists of a Spotlight attached to the player character, with a script that allows for player input to turn it off and on again. The two private bools at the start of the script identify and define the terms on and off for the program to understand, followed by a void start that ensures the player isn't loaded into the scene with the flashlight on. The script ends with a void update function that if and else if statement that describe how the player input turns the flashlight on and off again by pressing the 'F' key. This is done by in unity accessing the inputs menu from project settings and setting the F key to Flashlight, calling on this script to function. 


    // Detects input to turn the flashlight on/off
    void Update()
    {
        // turns flashlight on
        if (off && Input.GetButtonDown("flashlight"))
        {
            flashlight.SetActive(true);
            off = false;
            on = true;
        }
        // turns flashlight off
        else if (on && Input.GetButtonDown("flashlight"))
        {
            flashlight.SetActive(false);
            off = true;
            on = false;
       
        }

    }



## Item Counter/Game Logic
I added an Item counter for when the player picks up the different Blood Vials and shows a tally of what they've collected and how many they have left to find. This goes hand in hand with the Game Logic script which allows for the counter to call to the function in order to keep a tally and collect the item in the first place. I had some problems with this, getting the game logic and item counter to function without producing a null state was confusing but an easy fix when I realise what I had done wrong. I did a lot of trial and error with this code and ended up adjusting it to accommodate for a death screen, simply moving a few lines of code from the item counter to the game logic so the console can identify when the counter has reached 5 and show the death screen. I also had a problem with getting my mouse to show at the end, so I added show cursor to fix this in game logic.


### Item Counter

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CollectItem : MonoBehaviour
{
    public GameObject collectText;

    // Refers to the Reach Tool
    public bool inReach;

    // Calls to asset
    private GameObject Bloodvial;

    // Calls to Game Logic Script
    private GameObject gameLogic;

    private void Start()
    {
       // Ensures the text doesnt display when scene is loaded
        collectText.SetActive(false);

        inReach = false;

        gameLogic = GameObject.FindWithTag("GameLogic");

        Bloodvial = this.gameObject;
    }

    void OnTriggerEnter(Collider other)
    {
        // If the Asset is in reach (via reach tool)
        if (other.gameObject.tag == "Reach")
        {
            inReach = true;
            // Display the Collection Text 
            collectText.SetActive(true);
        }
    }

    void OnTriggerExit(Collider other)
    {
        if (other.gameObject == collectText)
        {
            inReach = false;
            // Don't display the text when not in reach 
            collectText.SetActive(false);
        }
    }

    void Update()
    {
        // If the player interacts with the asset
        if (inReach && Input.GetButtonDown("Pickup"))

        {


            // Add to counter total
            gameLogic.GetComponent<GameLogic>().BloodvialIncrease();
            // Remove Text from scene
            collectText.SetActive(false);
            // Remove Asset from scene
            Bloodvial.SetActive(false);
            inReach = false;
        }
    }
}

### Game Logic

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using TMPro;

public class GameLogic : MonoBehaviour
{
    // Identifies counter object
    public GameObject Counter;

    public int bloodvialCount;

    public GameObject Endscreen;

    public void BloodvialIncrease()
    {
        // Add to counter total
        bloodvialCount += 1;

        // Sets Enscreen as active when the last vial is picked up
        if (bloodvialCount == 5)
        {
            Endscreen.SetActive(true);
            // Pauses the game
            Time.timeScale = 0f;
            Cursor.visible = true;
            Cursor.lockState = CursorLockMode.None;
        }
    }

    void Start()
    {
        // Start the counter at 0
        bloodvialCount = 0;

    }



    void Update()
    {
        // Display counter text with /5  with every item pickup
        Counter.GetComponent<TextMeshProUGUI>().text = bloodvialCount + "/5";

    }
}

## Enemy AI
The enemy AI is the most comprehensive part of my game, being the instructions, teleportation and randomisation of where ethe AI would go to to in game relating to the player position. Its important that in unity I could go in and adjust settings for the movement speed, teleportation and rotation, so these are all public. The code ensures the AI starts in the same position at when the game is loaded as well as identifying that if the player is out of range it will teleport back to where it started. The script controls the rotation of the deer asset in relation to the player so  its always looking directly at them, something I intended on being the case in my original plan. I didn't encounter many problems with the actual script itself aside from making some minor adjustments to it based on inclusion of audio (something due to time constraints I decided against). I further adujsted the settings for the AI's mechanics in the unity engine as I didn't really like how it felt, in some cases it felt really clunky and mistimed so I played around with a few different numbers before settling on the ones I did.


using UnityEngine;

public class EnemyAi : MonoBehaviour
{
    public Transform player; // Reference to the player
    public float teleportDistance = 10f; // Maximum teleportation distance
    public float teleportCooldown = 5f; // Time between teleportation attempts
    public float returnCooldown = 10f; // Time before returning to base spot
    [Range(0f, 1f)] public float chaseProbability = 0.65f; // Probability of chasing the player
    public float rotationSpeed = 5f; // Rotation speed when looking at the player
   
    
    private Vector3 baseTeleportSpot;
    private float teleportTimer;
    private bool returningToBase;

    // Ensures the AI starts in the same position + doesn't immediately teleport to the player
    private void Start()
    {
        baseTeleportSpot = transform.position;
        teleportTimer = teleportCooldown;  
    }

    private void Update()
    {
        // No player - return to origin point
        if (player == null)
        {

            return;
        }

        teleportTimer -= Time.deltaTime;


        if (teleportTimer <= 0f)
        {
            // Teleports AI back to origin 
            if (returningToBase)
            {
                TeleportToBaseSpot();
                teleportTimer = returnCooldown;
                returningToBase = false;
            }
            // Triggers AI to teleport
            else
            {
                DecideTeleportAction();
                teleportTimer = teleportCooldown;
            }
        }

        // Controlls the enemy's rotation to the player
        RotateTowardsPlayer();

      
    }

    private void DecideTeleportAction()
    {
        // Causes teleport to be random
        float randomValue = Random.value;

        // If the value is greater/equal to, teleport
        if (randomValue <= chaseProbability)
        {
            TeleportNearPlayer();
        }
        // If not, return to origin
        else
        {
            TeleportToBaseSpot();
        }
    }

    private void TeleportNearPlayer()
    {
        Vector3 randomPosition = player.position + Random.onUnitSphere * teleportDistance;
        randomPosition.y = transform.position.y; // Keep the same Y position
        transform.position = randomPosition;

    }

    private void TeleportToBaseSpot()
    {
        transform.position = baseTeleportSpot;
        returningToBase = true;

       
    }

    // AI Faces the player
    private void RotateTowardsPlayer()
    {
        Vector3 directionToPlayer = player.position - transform.position;
        directionToPlayer.y = 0f; // Ignore the vertical component

        if (directionToPlayer != Vector3.zero)
        {
            Quaternion targetRotation = Quaternion.LookRotation(directionToPlayer);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, rotationSpeed * Time.deltaTime);
        }
    }
}

## Main Menu UI

I pulled my main menu script from a previous project I did, main menus are really simple to put together in terms of code, its more or less just managing scenes and putting it together in the engine than programming it to work; for my main menu I just wanted it to be able to open the main level and close the game.

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class MainMenu : MonoBehaviour
{
    // Loads Scene
    public void PlayGame()
    {
        SceneManager.LoadSceneAsync("BaseLevel");

    }

    // Quits Game
    public void QuitGame()
    {
        Application.Quit();
    }
}


## Death Screen UI
The death screen UI ties into my game logic script, which when all 5 blood vials are picked up displays the Death screen UI, a quote I picked out as well as a retry and main menu button. These different buttons work with both the pause and main menu to create a well organised UI for the player to interact with.


using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class EndScript : MonoBehaviour
{
    // Restarts the level
    public void Restart()
    {
        SceneManager.LoadSceneAsync("BaseLevel");
        Time.timeScale = 1f;
    }
    
    // Sends the player to the Main Menu
    public void Mainmenu()
    {
        SceneManager.LoadSceneAsync("Main Menu");
        Time.timeScale = 1f;
    }

}

## Pause Menu

To create my pause menu script I had help from one of my peers to create it, discussion when programming can lead to insightful and interesting conversations and are excellent learning opportunities especially when you don't understand how to program the specific thing you want to do. This code allows the pause menu to open, as well as giving the player the options to resume the game, quit the game and return to the main menu whilst pausing the game in the background. 

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class PauseMenu : MonoBehaviour
{
    public GameObject pauseMenu;
    public static bool isPaused;

    // Makes sure the game doesn't load with the menu open
    void Start()
    {
        pauseMenu.SetActive(false);
    }

   // Activates Menu when paused
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Escape))
        {
            if (isPaused)
            {
                ResumeGame();
            }
            else
            {
                PauseGame();
            }
        }
    }

 
    public void PauseGame()
    {
        // Pauses the game in the background
        pauseMenu.SetActive(true);
        Time.timeScale = 0f;
        isPaused = true;
        Cursor.visible = true;
        Cursor.lockState = CursorLockMode.None;
    }

  
    public void ResumeGame()
    {
        // Unpauses the game in the background
        pauseMenu.SetActive(false);
        Time.timeScale = 1f;
        isPaused = false;
        Cursor.visible = false;
        Cursor.lockState = CursorLockMode.Locked;
    }

    public void MainMenu()
    {
        // Loads the main menu
        Time.timeScale = 1f;
        SceneManager.LoadScene("Main Menu");
    }

  
    public void QuitGame()
    {
        // Quits the game
        Application.Quit();
        Debug.Log("The application has quit.");
    }
}