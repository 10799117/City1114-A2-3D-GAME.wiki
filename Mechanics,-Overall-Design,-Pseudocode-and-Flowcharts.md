# Overall Design

My game focuses on the concept of the player being watched and followed throughout the level. There's not a huge level of danger, however it does cause an uncomfortable feeling that games find hard to capture sometimes. A lot of horror games priorities immediate scares whereas I want to focus on gradually building up to the player being scared at the end, as I believe building that paranoia will further scare the player when they meet the 'God' they've been running from.
I went with the name 'Hart of The Town' as Hart is another word for deer, which is what the 'god' takes the form of whilst stalking the player. Deers often are associated with innocence and grace, whilst being tied to the supernatural, so I thought this was fitting. 

I pulled my assets from Poly Pizza, Sketchfab and Itch.io. Whilst on a full scale the game would be mapped out with assets and a complete level, I've instead decided for the sake of saving time to use a grey boxed arena to demonstrate the fundamental aspects of my game. Taking on advice from my previous project, I'm focusing less on the visuals and more on the programming.
 I have selected 3 different aspects I am including design for, the deer enemy AI, the blood vial bottles and the UI. all of these are sourced from the aforementioned places online.
My deer is pulled from Poly Pizza and is the mule deer asset from Poly by Google. 
The bloodvials are from Sketchfab, created by sunkendemon. 
My Ui is from Itch.io, and uses the UI Horror Assets pack from Toffee Craft.
I've also outsourced a font to use throughout the game, Merchant copy found on 1001 fonts.

# Mechanics

The main mechanic that I will be focusing on creating is the stalking mechanic, where the deer follows the player as they move around the gamespace, with the player navigating using a flashlight. I will also be focusing on creating an item pickup system that goes hand in hand with this, as well as a death screen, pause menu and main menu.

# Flowcharts and Pseudocode

My flowcharts are made using Draw.io and I've used google docs to put together my pseudocode.

## Player Movement

### Flowchart

![PlayerMovementFlowchart drawio](https://github.com/user-attachments/assets/435c177e-5276-46d6-af7e-1422665658f5)


## Flashlight

### Flowchart


![Flashlight drawio](https://github.com/user-attachments/assets/64938319-c223-48fd-9943-399ff9fcebfb)

### Pseudocode

Function Update()
    If flashlight is off and player presses flashlight button
        Turn flashlight ON
        Set flashlight state to "on"
        Set flashlight state to "off" as false
    
    Else if flashlight is on and player presses flashlight button
        Turn flashlight OFF
        Set flashlight state to "off"
        Set flashlight state to "on" as false
End Function


## Enemy AI

### Flowchart

![EnemyAI drawio](https://github.com/user-attachments/assets/3c1795a9-1fe3-478c-99d7-2bf46ea1d0eb)

### Pseudocode

Function Start():
    Set baseTeleportSpot to AI's starting position
    Set teleportTimer to teleportCooldown
End Function

Function Update():
    If player is not available:
        Exit the function (No action)

    Decrease teleportTimer by delta time (time passed since last frame)

    If teleportTimer reaches zero:
        If returningToBase is true:
            Teleport AI to baseTeleportSpot
            Reset teleportTimer to returnCooldown
            Set returningToBase to false
        Else:
            Decide if AI should teleport near the player or return to base
            Reset teleportTimer to teleportCooldown

    Rotate AI towards the player
End Function

Function DecideTeleportAction():
    Generate a random value

    If random value is less than or equal to chaseProbability:
        Teleport AI near the player
    Else:
        Teleport AI back to the base position
End Function

Function TeleportNearPlayer():
    Generate a random position near the player within teleportDistance
    Ensure the Y-position remains the same
    Set AI's position to the new random position
End Function

Function TeleportToBaseSpot():
    Set AI's position to baseTeleportSpot
    Set returningToBase to true
End Function

Function RotateTowardsPlayer():
    Calculate the direction from AI to the player (ignore Y-axis)
    If the direction is not zero:
        Calculate target rotation towards the player
        Smoothly rotate AI towards the player with interpolation
End Function


## Item Counter

### Flowchart

![ItemCounter drawio](https://github.com/user-attachments/assets/03052715-23c1-41c5-8e81-97b565c57c08)

### Pseudocode

Function Start():
    Hide collectText from the screen (initially not visible)
    Set inReach to false (no asset is in reach)
    Find the GameLogic object in the scene
    Set Bloodvial to the current object (the blood vial)

Function OnTriggerEnter(other):
    If the object that collided has tag "Reach":
        Set inReach to true (asset is in reach)
        Show collectText (display collection prompt)

Function OnTriggerExit(other):
    If the object that exited the trigger is the collectText:
        Set inReach to false (asset is no longer in reach)
        Hide collectText (remove collection prompt)


## Main Menu

### Flowchart

![MainMenu drawio](https://github.com/user-attachments/assets/29acbc3b-b06b-45c6-a995-75d469d12821)



## Pause Menu

### Flowchart

![MainMenu drawio (1)](https://github.com/user-attachments/assets/14195a74-1c35-4525-81c3-44cd02d592fb)

### Pseudocode

Class MainMenu:

    Function PlayGame():
        Load the "BaseLevel" scene asynchronously

    Function QuitGame():
        Quit the application


## Death Screen

### Flowchart
![Deathscreen drawio](https://github.com/user-attachments/assets/65e820ab-0dd1-4555-8da4-623fc3a1594d)

### Pseudocode


Class EndScript:

    Function Restart():
        Load the "BaseLevel" scene asynchronously
        Set the game time to normal (time scale = 1)

    Function MainMenu():
        Load the "Main Menu" scene asynchronously
        Set the game time to normal (time scale = 1)






