# Hybrid Marine Ecosystem Simulation

A terminal-based hybrid marine ecosystem simulation written in Java that merges the **"Wa-Tor"** predator-prey model with Conway's **"Game of Life"**. 

On a dynamic grid, algae grow using cellular automaton rules, fish move around to eat the algae, and sharks actively hunt the fish to survive. Together, they create an autonomous ecosystem where movement, energy, and reproduction balance themselves in real time.

## Demo

Watch the simulation in action on YouTube: [Simulation Demo Video](https://youtu.be/i9urr7Sz4eg)

## How It Works

* **Algae:** Expand and evolve across the grid according to cellular growth rules (inspired by *Game of Life*).
* **Fish:** Navigate the grid searching for algae to consume and reproduce (inspired by *Wa-Tor*).
* **Sharks:** Actively hunt fish to maintain their energy levels and survive.

A companion Python script (`plot.py`) runs alongside the Java simulation to visualize the population dynamics in real time.

## Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Kanai-06/ocean_oop.git
   cd ocean_oop/
   ```

2. **Compile the Java source files:**
   ```bash
   javac -d bin src/*.java
   ```

3. **Run the simulation and the live plot:**
   ```bash
   java -cp bin Main &
   python plot.py
   ```

> **Terminal Compatibility Note:** This simulation has been tested on the **`foot`** terminal. It may not render properly on some other terminals (such as **`ghostty`**).

## Architecture & Documentation

* **UML Diagram:** Available at the root of the repository in `UML.png`.
* **Javadoc:** Complete code documentation can be found in the `doc/` folder.

![UML Diagram](UML.png)