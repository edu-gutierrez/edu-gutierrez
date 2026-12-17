# Project Portfolio

> *Read this in [Spanish](README_es.md)*

A collection of projects developed during my **Computer Science** studies and through hackathons, including personal and collaborative work in artificial intelligence, algorithms, graphics and game development.

**Website:** [edu-gutierrez.github.io](https://edu-gutierrez.github.io/)

## Projects Done

### [Twinhale — RespiraHackathon Winner](https://github.com/edu-gutierrez/twinhale)

Asthma digital twin prototype developed in a team during the 50-hour RespiraHackathon, organised by **AstraZeneca and CIBERES**. **First prize in the asthma challenge.**

* **Tech Stack:** Python, React, TypeScript, FastAPI, XGBoost, scikit-learn, SHAP.
* **Details:**
  * Four predictive models trained on **MareNostrum (Barcelona Supercomputing Center)**, integrated into an interactive dashboard for exploring patient profiles and comparing scenarios.
  * **Explainable AI:** SHAP contributions and **Twinie**, a contextual assistant that explains dashboard components selected with the mouse.
  * Rule-based clinical review alerts and medication interaction lookup.
  * Reframed the initial treatment-response prediction goal around the available data, selecting model inputs with clinical clarification from an asthma expert.
* **Repository:** Project showcase; source code and clinical data remain private.

### [Neural Othello](https://github.com/edu-gutierrez/neural-othello)

Deep Reinforcement Learning agent based on Google DeepMind's AlphaZero, that learns to play Othello by self play.

* **Tech Stack:** Python, PyTorch, Pickle, NumPy, Pygame.
* **Details:**
  * Implementation of **Residual Blocks** to process the board as an image.
  * Implementation of **MCTS** to find the best moves.
  * Automated training loop with data augmentation to enhance the dataset.

### [Argos Chess Engine](https://github.com/edu-gutierrez/Argos-ChessEngine)

UCI chess engine written in C++ from scratch to learn how chess engines work under the hood. Developed version by version (from v1.0 to v1.11) measuring Elo gains with each new technique.

* **Tech Stack:** C++.
* **Details:**
  * **Search:** Negamax with Alpha-Beta Pruning, Iterative Deepening, Quiescence Search, and Null Move Pruning.
  * **Evaluation:** Tapered Eval (interpolates between middlegame and endgame) with PeSTO Tables.
  * **Architecture:** Bitboards, make/unmake architecture (~2.5M nodes/s), Incremental Zobrist Hashing, and Transposition Tables.

### [Microsoft Minesweeper Solver](https://github.com/edu-gutierrez/minesweeper-solver-4microsoft)

Python bot that reads the screen and plays all five Microsoft Minesweeper daily challenge modes. Started during a power cut after discovering the challenges, and built in approximately 24 hours.

* **Tech Stack:** Python, OpenCV, NumPy, SciPy/HiGHS, Tesseract OCR, PyAutoGUI.
* **Details:**
  * **Computer Vision:** Automatic grid detection, number templates, OCR fallback and caching of unchanged cells.
  * **Reasoning:** Minesweeper deduction rules, binary constraint solving and exact mine probabilities, with approximate guessing when exact counting exceeds its budget.
  * **Automation:** Plays individual games and navigates daily challenges, verifying actions and recovering missed clicks.
  * **Testing:** 203 automated tests and gameplay GIFs demonstrating all five modes.

### [Blackjack Q-Learning](https://github.com/edu-gutierrez/blackjack-rl)

Reinforcement Learning agent that learns the optimal way to play Blackjack by self play.

* **Tech Stack:** Python, Pickle.
* **Details:**
  * Implementation from scratch of **Q-Learning** and **Bellman Equation**.
  * The AI learnt the strategy by itself (when to double/strand/hit).
  * includes a terminal game mode where the AI is your "advisor" and tells you the best play each turn.

### [Algorithm Visualizer](https://github.com/edu-gutierrez/algorithm-visualizer)

Desktop tool to visualize how algorithms work in real time.

* **Tech Stack:** Python, PyQt, NumPy, PyQtGraph.
* **Details:**
  * Implementation of +20 algorithms of sorting, 5 of pathfinding and 4 of clustering.

### [GL-Scrapbook (Experimental Graphics Engine)](https://github.com/edu-gutierrez/gl-scrapbook)

Experimental graphics engine from scratch to learn how a graphics engine works and the render pipeline.

* **Tech Stack:** C++, OpenGL, GLSL, GLM.
* **Details:**
  * Engine-free rendering (no Unity/Unreal).
  * Manual implementation of lighting shaders (Phong) and texture mapping.
  * Camera system and 3D transformations management.

### [TicTacToe (Minimax AI)](https://github.com/edu-gutierrez/tictactoe-sfml)

Dual implementation (CLI and GUI) focused on game theory.

* **Tech Stack:** C++, SFML.
* **Details:**
  * **Core:** Minimax recursive algorithm (AI impossible to win).
  * **Architecture:** Decoupling of game logic and interface, enabling the transition from Terminal to SFML by reusing the backend.

### [Slime Puzzles](https://github.com/edu-gutierrez/SlimePuzzles)

Complete 2D grid-based puzzle game where the player must solve spatial math operations to advance.

* **Tech Stack:** C#, Unity, Aseprite.
* **Details:**
  * **Architecture:** Game state management (GameManager), turn-based system, and responsive UI.
  * **Mechanics:** 20 levels with a progressive difficulty curve, environment multipliers, and logic doors.
  * **Systems:** Player progress persistence (PlayerPrefs) and Quality of Life tools (fast mode).
  * **Art:** 100% hand-drawn custom pixel art assets, sprites, and animations created from scratch.

### [Hell Masquerade (Global Game Jam 2026)](https://github.com/edu-gutierrez/hell-masquerade)

A complete game developed in just 48 hours.

* **Tech Stack:** C#, Unity.
* **Status:** Completed & Playable.
* **Focus:** Rapid prototyping and game feel.
