# Abyss
A text adventure where you explore a dungeon, fight monsters, and find a way out.
## Run the game
From the extracted Abyss folder, run these commands with Java 8 or newer.
```sh
mkdir -p out
javac -d out src/*.java
java -cp out Main
```
## How to play
Choose a mode, class, and difficulty. Use the Bestiary to match passage clues to enemies. In battle, pick Attack, a class skill, or Recover. Skills cost 3 stamina. Recover restores up to 3 stamina and 4 HP. Warriors hit Kinetic enemies harder, Mages hit Magic enemies harder, and Rangers deal the same damage to both types.

| Class   | Combo                                            | Effect                                                                                                |
| ------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| Warrior | Attack -> Heavy Strike -> Attack -> Heavy Strike | Execution can defeat a regular enemy instantly. Otherwise it deals extra damage and stuns a survivor. |
| Mage    | Attack -> Fireball -> Attack                     | Arcane Echo deals extra damage and restores 2 stamina.                                                |
| Ranger  | Attack -> Attack -> Poison Arrow                 | Barbed Volley deals extra damage and causes poison and bleeding.                                      |

## Optional features
- **Multiplayer.** Control two classmates on one console. You choose each living character's actions. One survivor can finish the run.
- **NPC encounters.** Monsters fight, wards offer healing or potions, and the stone keeper opens an early exit. The peaceful trent has a 6% chance to appear in a regular room until you meet him. Solve all three riddles for +3 stamina per survivor and choose a stats potion or a sunflower seedling. Offer the seedling to the Stone Golem in room 30 to leave peacefully.

## Polymorphism
The battle calls `adventurer.useSkill(monster, random, console)` on an `Adventurer`. Java runs Heavy Strike for a Warrior, Fireball for a Mage, or Poison Arrow for a Ranger. the dungeon calls `event.happens(party, console)` the same way, whether the room holds a battle, riddles, or a refuge. See [Abyss_Class_Diagram.md](Abyss_Class_Diagram.md) for the class relationships.

## References
[Pathfinder encounter tables](https://www.legacy.aonprd.com/bestiary/encounterTables.html), [Pathfinder environment guide](https://www.legacy.aonprd.com/coreRulebook/environment.html), and the [D&D System Reference Document](https://www.dndbeyond.com/srd) inspired the creatures and terrain.
