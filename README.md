# Robot Colony Explorer Simulation

[![CI](https://github.com/L1S24BSSE0071/robot-colony-explorer-simulation/actions/workflows/ci.yml/badge.svg)](https://github.com/L1S24BSSE0071/robot-colony-explorer-simulation/actions/workflows/ci.yml)
![Java 8+](https://img.shields.io/badge/java-8%2B-orange)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

A Java Swing simulation of multiple robots exploring a grid world. Each robot moves randomly, avoids rocks, collects energy, and becomes inactive once its energy runs out. The project demonstrates object-oriented programming concepts, GUI handling with Java Swing, and file-based persistence.

## Screenshots

<img width="495" height="560" alt="Simulation running with active robots" src="https://github.com/user-attachments/assets/d2a4e3be-a0a4-43b7-b38f-8d9ba29cc8f8" /> <img width="494" height="559" alt="Simulation with inactive robots" src="https://github.com/user-attachments/assets/8a894cad-c746-4e71-8eb7-9cc2aa5e086c" />

## How it works

1. A random 10 × 10 grid (terrain) is generated with rocks, energy cells, and empty spaces.
2. Three robots are placed randomly on empty cells.
3. Clicking **Start** begins movement — robots wander randomly and consume energy each time they move.
4. Landing on an energy cell recharges the robot.
5. Robots turn dark gray when inactive due to low energy.
6. **Pause**, **Save**, **Load**, and **Restart** buttons control the simulation flow. The simulation updates automatically using a Swing `Timer` that triggers every 0.5 seconds.

### Legend

| Colour | Meaning |
| --- | --- |
| Green square | Energy cell |
| Gray square | Rock |
| White square | Empty cell |
| Blue circle | Active robot |
| Dark gray circle | Inactive robot |

## Project structure

```
src/
├── Cell.java         # A single grid cell: empty, energy, or rock
├── Robot.java        # Position, energy, active/inactive state, random movement
├── Terrain.java      # Grid creation, random placement, save/load to file
└── ExplorerApp.java  # Swing GUI: drawing, buttons, timer, main method
```

- **`Cell`** represents a single block on the terrain grid and provides methods to identify and change cell types.
- **`Robot`** has an (x, y) position, an energy level, and an active/inactive status. Its `move()` method randomly chooses a direction (up, down, left, or right) and moves if the space is valid. Robots lose energy when they move, recharge on energy cells, and stop when energy reaches zero.
- **`Terrain`** creates the 10 × 10 grid, randomly places energy cells, rocks, and robots, and handles saving/loading terrain and robot data to a plain text file (`terrain_save.txt`).
- **`ExplorerApp`** is the main GUI class. It draws the grid, shows the robots, and provides the Start, Pause, Save, Load, and Restart controls.

## Design choices

- Logic kept simple and easy to follow, using arrays instead of advanced data structures.
- Colour-coding for clear visual feedback (green for energy, gray for rocks, blue/dark gray for robot states).
- A Swing `Timer` for smooth, regular updates instead of manual loops.
- Plain text files for saving and loading terrain data, for simplicity and readability.

## How to run

### Prerequisites

- Java Development Kit (JDK) 8 or higher.

### Compile and run

```bash
git clone https://github.com/L1S24BSSE0071/robot-colony-explorer-simulation.git
cd robot-colony-explorer-simulation
javac -d out src/*.java
java -cp out ExplorerApp
```

On Windows, the same commands work in PowerShell or Command Prompt.

## About

An object-oriented programming coursework project demonstrating encapsulation, modularity, GUI event handling, and file persistence in a small, readable codebase.

## License

This project is licensed under the [MIT License](LICENSE).
