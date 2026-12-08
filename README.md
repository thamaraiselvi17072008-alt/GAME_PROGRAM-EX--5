# GAME_PROGRAM-EX--5
Exp 4 - Making Player to collect the ammo and increase the bullet spawn count.
```
Name : THAMARAISELVI V
Reg no : 212225040467
Date : 18-12-2026
```
## AIM:
To implement a gameplay feature where the player collects ammo pickups in the game world. Upon collecting ammo, the player's ammo count increases, enabling more bullet spawns (shots).

## PROCEDURE:
1. Setup Player Character
     * Open your PlayerCharacter Blueprint.s
     * Add a new Integer variable named AmmoCount.
     * Set an initial default value (e.g., AmmoCount = 10).
     * Ensure you have a shooting mechanism in place that uses AmmoCount to determine if a bullet can be fired.

2. Create Ammo Pickup Blueprint
      * Go to the Content Browser → Right-click → Blueprint Class → Select Actor → Name it BP_AmmoPickup.
 * Add components:
       * Static Mesh: Representing the ammo (e.g., a bullet or crate).
       *  Sphere Collision: To detect overlap with the player.
  * In the Event Graph of BP_AmmoPickup:
       * Use OnComponentBeginOverlap on the Sphere Collision.
      * Cast to PlayerCharacter.
        * Increase the player’s AmmoCount (e.g., AmmoCount += 5).
         * Optionally, play a pickup sound or effect.
         * Destroy the ammo pickup actor.
3. Update Shooting Logic (Optional)
    * In your player’s shooting logic:
     * Before spawning a bullet, check if AmmoCount > 0.
        * If true:
         * Spawn bullet.
          * Decrease AmmoCount by 1.
4. Place Ammo in the World

* Drag instances of BP_AmmoPickup into your level from the Content Browser.

* Adjust position, mesh, and pickup range as needed.

## OUTPUT:
<img width="1918" height="856" alt="image" src="https://github.com/user-attachments/assets/4108b51a-b2bb-46ad-bbdb-824df21eb07c" />

<img width="1335" height="839" alt="image" src="https://github.com/user-attachments/assets/a2d5a954-e671-4559-8c9a-1b9d00f200c9" />

<img width="1919" height="1013" alt="image" src="https://github.com/user-attachments/assets/590783b8-cc6c-410f-9aa2-20c3f2adf1c1" />

<img width="1134" height="765" alt="image" src="https://github.com/user-attachments/assets/b09756fc-631e-4ebf-bc42-8330a70a445c" />


## RESULT:
* The player starts with a limited number of bullets.

 * When the player overlaps with an ammo pickup:
 
 * The ammo is collected.
 
 * The player's AmmoCount increases.
 
 * The player can now fire additional bullets based on the updated ammo count.












