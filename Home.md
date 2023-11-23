# Akari Game Wiki
## Introduction
Welcome to the Akari Game Wiki! This wiki serves as a comprehensive guide to the Akari game, a single-player logic puzzle. The implementation discussed here utilizes the model-view-controller (MVC) design pattern with the JavaFX UI library. The development team consists of the following members:

     * Javier Lorenzo Ramallo
     * Javier González de la Barreda Arimany
     * Juan Diego Rendón Cachafeiro
     * Samuel Toledo Hernández
## Overview
Akari, also known as "Light Up" or "Akari Light," is a captivating single-player logic puzzle that originated in Japan. The objective of the game is to light up all empty cells on a rectangular grid, following a set of simple rules.

## Game Rules:
**Grid Setup:** The game is played on a rectangular grid consisting of both filled and empty cells.

**Light Bulbs:** Light bulbs can be placed in empty cells. These bulbs illuminate their own cell as well as the entire row and column they are in.

**Rules of Illumination:**

   * A light bulb illuminates its own cell.
   * Bulbs cannot be placed in filled cells.
   *The number inside a filled cell indicates how many adjacent cells (horizontally and vertically) are illuminated by bulbs.

**Game Objective:** The goal is to place light bulbs strategically in the empty cells to illuminate the entire grid without violating the rules.

**Solver's Challenge:** Akari puzzles can vary in difficulty, requiring players to use deductive reasoning and logic to determine the optimal placement of bulbs.

The JavaFX-based Akari game implemented by our development team provides a user-friendly graphical interface for players to enjoy this challenging puzzle. Explore the intuitive interface, place bulbs strategically, and unravel the mysteries of Akari!

## Running the Application
To run the Akari game application, the project utilizes Maven as a build manager and JavaFX as a GUI library. JavaFX, being an external library, is included in the Maven build process. Follow these steps to run the application using Maven in IntelliJ:

1. Click on the vertical "Maven" expansion tab located on the right side of the IntelliJ window.
2. Expand the "Plugins" folder.
3. Within the "javafx" folder, expand it.
4. Double-click on "javafx:run" to initiate the project and run the Akari game.

Feel free to explore the various features and functionalities of the Akari game as you navigate through the user interface. If you encounter any issues or have questions, refer to the documentation or reach out to the development team for assistance. Enjoy playing Akari!


