# Asteroid Destroyer - Official Game Wiki

## 1. Overview

Asteroid Destroyer is a browser-based arcade space shooter where players pilot a starship to survive against endless waves of asteroids and hostile alien fleets. The game features a progression system with upgrades, unlockable AI allies, boss battles, and an endless "Void Mode" that unlocks after defeating the Final Boss.

## 2. Core Gameplay Mechanics

### Controls
* **Movement:** Use **Arrow Keys** or **WASD** to move the ship. On touch devices, drag anywhere on the screen.
* **Combat:** The ship fires automatically when the Primary Mouse Button is held down or the screen is touched.
* **Aim Mode:** Unlocked after defeating the Final Boss. Allows the player to aim projectiles using the mouse cursor instead of firing only forward.
* **Skills:** Special active skills (Void Skills) can be activated via UI buttons after unlocking Void Mode.

### Heat System
This mechanic becomes active once **Aim Mode** is unlocked.
* **Heat Generation:** Firing weapons generates heat. Specific enemies like the **Sizzler** or **Behemoth Turret** increase the rate of heat generation.
* **Overheat:** If the heat bar reaches 100%, the weapon systems jam (Overheat status), preventing the player from firing for 2 seconds.
* **Cooling:** Ceasing fire reduces heat over time. Collecting **Coolant** items (dropped by Void enemies) instantly resets heat to zero.

### Upgrades & Progression
Players earn **Upgrade Points** by defeating enemies and bosses. These points can be spent in the Upgrade Menu.
* **Standard Upgrades:**
    * **Fire Rate:** Increases the frequency of shots (Levels 1-5).
    * **Double Shot:** Fires two parallel projectiles instead of one.
    * **Faster Projectiles:** Increases the travel speed of bullets.
* **Laser Ally Upgrades:**
    * **Laser Damage:** Increases the damage per tick of the Laser Ally.
    * **Laser Cooldown:** Reduces the downtime between laser bursts.
* **Automatic Player Upgrades:**
    * **Larger Bullets:** Unlocks at 250 Score.
    * **Double Shot (Native):** Unlocks at 500 Score (independent of the purchased upgrade).
    * **Shield Recharge:** Grants +3 Shield Charges every 1500 Score earned.

### Health & Shields
The player does not have a traditional health bar. Instead, the ship uses **Shield Charges**.
* **Shields:** Visualized as a cyan circle around the ship. Each hit from an enemy or projectile removes 1 Charge.
* **Game Over:** If the player takes damage with 0 Shield Charges, the ship is destroyed.
* **Instant Death:** Some attacks, like the Final Boss's physical collision or the Behemoth Bomb, can destroy the ship or deplete all shields instantly.

## 3. Allies

### AI Drones (Standard Allies)
* **Unlock Condition:** Reaching 2000 Score.
* **Behavior:** Two drones appear on the left and right flanks. They patrol vertically and automatically target the nearest enemy on their respective sides.
* **Weapons:** Standard energy bolts. They inherit "Double Shot" and "Faster Projectiles" upgrades purchased by the player.

### Laser Ally
* **Unlock Condition:** Reaching 5000 Score.
* **Behavior:** Hovers at the bottom center. Locks onto high-priority targets (Bosses, Stunners) or the nearest enemy.
* **Attack:** Fires a continuous laser beam for 10 seconds, then enters a cooldown (15 seconds base). Deals massive damage over time.
* **Void Buff:** Deals x2 damage in Void Mode (100s+ Void Time). Deals 50% damage to "Tanker" enemies.

### Echo Ally
* **Unlock Condition:** Defeating the Final Boss.
* **Behavior:** A ghostly ship that mimics the player's movement with a slight delay and floaty physics.
* **Attack:** Fires whenever the player fires.
* **Upgrade:** A second Echo Ally can be obtained by selecting the "Permanent Echo" skill in Void Mode.

## 4. Enemies

### Standard Enemies (Normal Mode)
* **Standard:** Basic gray asteroid rock. Moves in a straight line.
* **Scout:** Small, fast, light blue. Hard to hit.
* **Brute:** Large, slow, tan color. High health.
* **Shard:** Small, purple. Moves erratically.
* **Shooter:** Purple crystal. Stops to fire pink projectiles at the player.
* **Splitter:** Orange rock. Splits into two smaller Standard asteroids when destroyed.
* **Seeker:** Red star-shape. Actively homes in on the player's position.
* **Teleporter:** Cyan/Teal. Teleports to a random location every few seconds and fires projectiles.

### Void Legion (Void Mode Enemies)
These enemies appear after the Final Boss is defeated.
* **Orbiter:** Yellow. Orbits around the player ship at a fixed distance, creating a hazard zone.
* **Weaver:** Magenta. Moves in a zigzag pattern and drops **Static Mines**.
* **Bulwark:** Dark Gray block. Has a frontal shield that blocks player projectiles. Must be flanked or shot from behind.
* **Juggler:** Green. Maintains a specific distance from the player. If the player gets too close, it pushes them away with a force field.
* **Sizzler:** Orange rectangle. Increases the player's heat generation simply by existing on the screen.
* **Anchor:** White diamond. Tethers to another enemy, making that enemy invincible until the Anchor is destroyed.
* **Tanker:** Brown octagon. Massive health pool. Resistant to Laser damage. Parries projectiles from small AI Drones.
* **Stunner:** Light Yellow pentagon. Fires a beam that stuns Allies (AI, Laser, Echo), disabling them for 5 seconds.

## 5. Bosses

### Mini-Bosses
Randomly appear during Normal Mode or summoned by the Final Boss.
* Larger versions of standard enemies with significantly increased health.

### The Final Boss
* **Appearance:** Massive red entity.
* **Entrance:** 300 seconds (5 minutes) into the run.
* **Attacks:**
    * **Summon Minions:** Spawns 5 Standard asteroids.
    * **Summon Commanders:** Spawns 2 Mini-Bosses.
    * **Dash:** Charges rapidly at the player (indicated by a warning line).
    * **Barrage:** Fires a spread of 30 projectiles in a 180-degree arc.
* **Defeat Reward:** Unlocks Void Mode, Aim Mode, and the Echo Ally.

### Behemoth Turret (Void Boss)
* **Appearance:** Maroon structure with dual cannons. Appears at 150 seconds Void Time.
* **Behavior:** Anchors at the top of the screen.
* **Attacks:**
    * **Dual Fire:** Rapidly fires aimed orange projectiles.
    * **Behemoth Bomb:** Launches a slow-moving bomb that creates a massive explosion radius. Destroys all shields on impact.
* **Passive:** Significantly increases player Heat generation.

## 6. Void Mode & Skills

**Void Mode** is an endless survival mode that begins immediately after the Final Boss is destroyed. The timer resets to "Void Time".

### Void Skills
At 100 seconds of Void Time, the player can choose one of three active/passive skills:
1.  **No Heat Mode:** Active Skill. Disables the Heat System for 60 seconds. Cooldown: 120 seconds.
2.  **Permanent Echo:** Passive Skill. Spawns a second Echo Ally permanently.
3.  **Ultimate Barrage:** Active Skill. Fires a massive spiral of 100 projectiles that clears the screen. Cooldown: 120 seconds.