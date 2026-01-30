# Java OOP Course

A Java Object-Oriented Programming course project consisting of incremental homework assignments that build a **text-based adventure game**. Each homework extends the previous one, introducing new OOP concepts and data structures.

---

## Project Structure

```
Java-OOP-Course/
├── HW2/          # Basic game: rooms, players, items, movement
├── HW3/          # Inheritance: keys, relics, bags, puzzles
├── HW4/          # Custom data structure, exceptions, cloning
└── README.md
```

Each homework lives in its own folder with a `src/` directory containing Java source files.

---

## Overview by Homework

### HW2 — Core Game

Introduces the basic game model:

- **GameManager** — Manages game state: players, rooms, items, and room connections. Handles adding/removing rooms and players, connecting rooms by direction, moving the player, and item pickup/drop.
- **Room** — Named locations with up to 2 items, optional puzzle state, and connections in four directions (NORTH, SOUTH, EAST, WEST).
- **Player** — Named player with a fixed-size inventory (bag) and a current room.
- **Item** — Simple items identified by name.
- **Direction** — Enum: `NORTH`, `SOUTH`, `WEST`, `EAST`.

**Concepts:** Encapsulation, basic game loop, fixed-size arrays for rooms/items/inventory.

---

### HW3 — Inheritance & Polymorphism

Extends the game with specialized items and behavior:

- **Key** — Item with a value; can be used to unlock/solve puzzles.
- **Relic** — Valued collectible; extends `Item` with `equals` and `hashCode` by value.
- **Bag** — Container item with its own inventory; limits on nested bags.
- **LargeBag** — Extended bag with larger capacity.

**Concepts:** Inheritance, overriding `equals`/`hashCode`, polymorphism. GameManager supports puzzles (activate/solve/deactivate), key usage, and bag behavior. **Main.java** runs tests that compare rooms and players across two GameManagers.

---

### HW4 — Data Structures & Exceptions

Adds a custom 2D-linked structure and error handling:

- **QuartlyLinkedList&lt;T&gt;** — Generic linked structure where each node can have up to four neighbors (NORTH, SOUTH, EAST, WEST). Implements `Cloneable` and `Iterable<QuartNode<T>>`.
- **QuartNode&lt;T&gt;** — Node holding a value and four directional links. Type `T` must extend `Cloneable`.
- **QuartlyLinkedListIterator** — Iterator for traversing the QuartlyLinkedList.

**Custom exceptions:**

- `NoSuchElement` — Target element not found (e.g. when adding relative to a missing node).
- `DirectionIsOccupied` — A link in the requested direction already exists.
- `ExitIsOccupied` / `RoomDoesNotExist` — Used by the game when connecting or moving.

**Concepts:** Generics, custom iterators, cloning (deep copy of the list), exception handling. GameManager uses the QuartlyLinkedList to represent the room graph (rooms added with a reference room and direction). **Main.java** demonstrates the QuartlyLinkedList with a cloneable type, room cloning, and relic cloning.

---

## Running the Code

Each homework is self-contained. From the project root:

**HW2:**
```bash
cd HW2/src
javac *.java
java Main
```

**HW3:**
```bash
cd HW3/src
javac *.java
java Main
```

**HW4:**
```bash
cd HW4/src
javac *.java
java Main
```

Requires a Java JDK (e.g. Java 8 or later). No external libraries are used.

---

## Main Classes Summary

| Concept        | HW2 | HW3 | HW4 |
|----------------|-----|-----|-----|
| GameManager    | ✓   | ✓   | ✓ (room graph as QuartlyLinkedList) |
| Room           | ✓   | ✓   | ✓ (Cloneable) |
| Player         | ✓   | ✓   | ✓   |
| Item           | ✓   | ✓   | ✓   |
| Key / Relic    | —   | ✓   | ✓   |
| Bag / LargeBag | —   | ✓   | ✓   |
| Direction      | ✓   | ✓   | ✓   |
| QuartlyLinkedList | — | —   | ✓   |
| Custom exceptions | — | — | ✓   |

---

## Design Notes

- **HW2:** Single player, fixed limits (e.g. 5 rooms, 2 items per room, 4 directions).
- **HW3:** Focus on correct `equals`/`hashCode` for Relic/Key and safe use in collections; bags add nested inventory rules.
- **HW4:** Room layout is a 2D graph (QuartlyLinkedList); cloning and iterators support safe traversal and copying of game structure.

This repository is intended for course use and learning Java OOP through a single, evolving game design.
