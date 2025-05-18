# v. 0.1 alpha
1. Add trees to surround portal in town (/)
2. Add healing well to town (/)
1.   1. Give hover effect to healing well
1.   2. Add proximity logic to only heal when player is near
1.   3. Give sound effect to healing well interact
3. Add more maps of type hill with higher area levels (alvl 2, alvl3, etc.), make area levels scale mob levels (/)
4. Add a map portal UI where you can regenerate the map with a "new" button (/)
5. Make enemies drop HP and MP potions
6. Remove healing well from town / spawn it at random
7. Make enemies drop diamond bands, unique diamond band, amulet base type for melee phys dam
8. Add player equipment UI
9. Add player stat UI
10. Add player death animation and stop player from moving when they die. Add respawn button for dead players with a timer. Make the ghost of the player be built together with sprite pieces (ghost base, mouth base, nose base, eyes base, hair base).

# v. 0.2 alpha
1. Add title screen with New Game, Load Game, Quit
2. Change Character Creator to show the player sprite and normal class selection buttons next to it
1.   1. When selecting a character class, make the base stats show in a panel next to the buttons
1.   2. Make the background of the character selector a normal map with tiles
3. Add continious jumping and continious falling into the game
4. Add walk on ground sound based on the ground walked on
5. Make save and load game possible
6. Add moving clouds to background of map
1.   1. Add moving clouds background to character creator
7. Add more decorative foliage to map
8. Make map generator use model synthesis
9. Add more chunk types to hill map
10. Add a new enemy type (moving fly swarm)
11. Add new maps
12. Add first BGM
13. Add health bar to enemies
14. Improve map selection list
  1. Make maps expire after 2 minutes (implement via ticker. Inform the GUI that it should update itself after a map expired)
  2. Put map selection window into a template and put its logic into its own controller class

# later

1. Complete floating damage text (cleanup instantiated damage text, fix damage hitbox) - DONE
2. Add clothes for player character animations - DONE
3. Add "MISS" to floating damage font - DONE
4. Get rid of underscore warning <- Need to add underscore char to floating damage text font
5. Add death animation for enemy - DONE
6. Make enemies hit back and show player damage - DONE
7. Add hit animation to enemy - DONE
8. Add hit sound effect - DONE
9. Add player damage blinking animation
10. Make player die. Player can no longer attack when dead.
11. Add music for first map
12. Add character creation music
13. Redo character creation to only have wizard (the girl) selectable. Character creation renders the girl sprite standing and when you select her she executes a walk animation. Add also class desription text.
14. Refactor code packages - DONE
15. Create character cosmetic equipment (additional shoes, pants, etc.)
16. Make enemies drop cosmetic equipment and make player pick it up into the inventory. Add inventory management GUI. Make the drops equipable.
17. Add belly button and pisda to all animation frames
18. Redraw right foot of walking animation
19. Implement equipment rendering system and render equipped items.
20. Redraw nose of character

Other TODOs:

When creating an enemy load its time to hit for strike attacks from master data.