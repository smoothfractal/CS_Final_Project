# Abyss class diagram
Read an inheritance line from the child toward the parent. A solid line shows a stored reference, and a dotted line shows a class that is used. Nested classes are shown by their short names.

## Game setup and rooms
```mermaid
classDiagram
direction TB
RuntimeException <|-- EndOfInput
Main ..> Dungeon : starts run
Main ..> Adventurer : builds party
Main ..> Console : reads setup
Dungeon --> Console : prompts
Dungeon --> Bestiary : owns
Dungeon --> Difficulty : selected depth
Dungeon --> Biome : unvisited rooms
Dungeon ..> Event : runs
Bestiary --> Biome : catalogs
Biome ..> EnemyType : picks enemy
Console ..> EndOfInput : ends input
class Dungeon {
  -boolean metTrent
  -boolean hasSeedling
  -boolean wardsFled
  explore(party) String
}
class Bestiary {
  show(console) void
}
```

## Characters
```mermaid
classDiagram
direction TB
Actor <|-- Adventurer
Adventurer <|-- Warrior
Adventurer <|-- Mage
Adventurer <|-- Ranger
Actor <|-- Npc
Npc <|-- Monster
Npc <|-- Ward
Npc <|-- PeacefulTrent
Npc <|-- StoneKeeper
Monster <|-- AbyssSlime
Monster <|-- Chimera
Monster <|-- StoneGolem
class Actor {
  -String name
  -int health
  -int stamina
  act(target, console) void
}
class Adventurer {
  useSkill(target, random, console) void
}
Monster --> EnemyType : type
Chimera ..> Move : chooses attack
```

## Room events
```mermaid
classDiagram
direction TB
Event <|-- Battle
Event <|-- WardEncounter
Event <|-- EmptyRefuge
Event <|-- Riddles
Event <|-- Teleportation
class Event {
  -String name
  Npc npc
  happens(party, console) void
}
Event --> "0..1" Npc : participant
Battle --> Monster : opponent
WardEncounter --> Battle : starts fight
WardEncounter ..> Ward : offers healing
Riddles ..> PeacefulTrent : grants blessing
Teleportation ..> StoneKeeper : opens portal
```
