# Portafolio de Proyectos

> *Lee esto en [Inglés](README.md)*

Una colección de proyectos desarrollados durante mis estudios de **Ingeniería Informática** y en hackathons, con trabajos personales y colaborativos en inteligencia artificial, algoritmos, gráficos y desarrollo de videojuegos.

## Proyectos Realizados

### [Twinhale — Ganador de RespiraHackathon](https://github.com/edu-gutierrez/twinhale)

Prototipo de gemelo digital para asma desarrollado en equipo durante las 50 horas de RespiraHackathon, organizado por **AstraZeneca y CIBERES**. **Primer premio del reto de asma.**

* **Tech Stack:** Python, React, TypeScript, FastAPI, XGBoost, scikit-learn, SHAP.
* **Detalles:**
  * Cuatro modelos predictivos entrenados en **MareNostrum (Barcelona Supercomputing Center)** e integrados en un dashboard interactivo para explorar perfiles y comparar escenarios.
  * **IA explicable:** Contribuciones SHAP y **Twinie**, un asistente contextual que explica componentes del dashboard seleccionados con el ratón.
  * Alertas de revisión clínica basadas en reglas y consulta de interacciones entre medicamentos.
  * Reformulación del objetivo inicial de predicción de respuesta al tratamiento según los datos disponibles, seleccionando las variables con aclaraciones clínicas de una experta en asma.
* **Repositorio:** Presentación del proyecto; el código fuente y los datos clínicos se mantienen privados.

### [Neural Othello](https://github.com/edu-gutierrez/neural-othello)

Agente de deep Reinforcement Learning autónomo basado en AlphaZero de DeepMind(Google) que aprende para jugar al Othello(Reversi) mediante auto-juego.

* **Tech Stack:** Python, PyTorch, Pickle, NumPy, Pygame.
* **Detalles:**
  * Implementación de **Bloques Residuales** para procesar el tablero como una imagen.
  * Implementación de **MCTS** para encontrar las mejores jugadas.
  * Bucle de entrenamiento completo con data augmentation para multiplicar los datos de entrenamiento.

### [Argos Chess Engine](https://github.com/edu-gutierrez/Argos-ChessEngine)

Motor de ajedrez UCI escrito en C++ desde cero para aprender el funcionamiento interno de los motores de ajedrez. Desarrollado versión a versión (de v1.0 a v1.11) midiendo las ganancias de Elo con cada nueva técnica.

* **Tech Stack:** C++.
* **Detalles:**
  * **Búsqueda:** Negamax con Poda Alfa-Beta, Iterative Deepening, Quiescence Search y Null Move Pruning.
  * **Evaluación:** Tapered Eval (interpola entre medio juego y finales) con Tablas PeSTO.
  * **Arquitectura:** Bitboards, arquitectura make/unmake (~2.5M nodos/s), Hashing de Zobrist incremental y Tablas de Transposición.

### [Microsoft Minesweeper Solver](https://github.com/edu-gutierrez/minesweeper-solver-4microsoft)

Bot en Python que lee la pantalla y juega los cinco modos de desafíos diarios de Microsoft Minesweeper. Surgió durante un apagón, después de descubrir los desafíos, y lo construí en aproximadamente 24 horas.

* **Tech Stack:** Python, OpenCV, NumPy, SciPy/HiGHS, Tesseract OCR, PyAutoGUI.
* **Detalles:**
  * **Visión por computador:** Detección automática de la cuadrícula, plantillas de números, OCR como alternativa y caché de casillas sin cambios.
  * **Razonamiento:** Reglas de deducción del Buscaminas, restricciones binarias y probabilidades exactas de minas, con apuestas aproximadas cuando el cálculo exacto supera su presupuesto.
  * **Automatización:** Juega partidas y recorre desafíos diarios, verificando las acciones y recuperando clics no registrados.
  * **Pruebas:** 203 pruebas automatizadas y GIFs del bot jugando los cinco modos.

### [Blackjack Q-Learning](https://github.com/edu-gutierrez/blackjack-rl)

Agente de Reinforcement Learning autónomo que aprende la estrategia óptima de Blackjack mediante auto-juego.

* **Tech Stack:** Python, Pickle.
* **Detalles:**
  * Implementación desde cero de **Q-Learning** y la **Ecuación de Bellman**.
  * La IA aprendió la estrategia por si sola (cuando doblar/plantarse/pedir).
  * Incluye modo de juego en terminal donde la AI te hace de "asesor" diciendote la mejor jugada.

### [Algorithm Visualizer](https://github.com/edu-gutierrez/algorithm-visualizer)

Herramienta de escritorio para visualizar el comportamiento de algoritmos en tiempo real.

* **Tech Stack:** Python, PyQt, NumPy, PyQtGraph.
* **Detalles:**
  * Implementación de +20 algoritmos de ordenamiento, 5 de pathfinding y 4 de clustering.

### [GL-Scrapbook (Motor Gráfico Experimental)](https://github.com/edu-gutierrez/gl-scrapbook)

Entorno de pruebas gráficas desde cero para entender el funcionamiento de un motor gráfico y la pipeline de renderizado.

* **Tech Stack:** C++, OpenGL, GLSL, GLM.
* **Detalles:**
  * Renderizado sin motores (no Unity/Unreal).
  * Implementación manual de shaders de iluminación (Phong) y mapeado de texturas.
  * Sistema de cámara y gestión de transformaciones en 3D.

### [TicTacToe (Minimax AI)](https://github.com/edu-gutierrez/tictactoe-sfml)

Implementación dual (CLI y GUI) enfocada en la teoría de juegos.

* **Tech Stack:** C++, SFML.
* **Detalles:**
  * **Core:** Algoritmo Minimax recursivo (IA imposible de ganar).
  * **Arquitectura:** Desacoplamiento entre la lógica del juego y la interfaz, permitiendo pasar de Terminal a SFML reutilizando el backend.

### [Slime Puzzles](https://github.com/edu-gutierrez/SlimePuzzles)

Juego completo de puzles 2D basado en cuadrículas donde el jugador debe resolver operaciones matemáticas espaciales para avanzar.

* **Tech Stack:** C#, Unity, Aseprite.
* **Detalles:**
  * **Arquitectura:** Gestión del estado del juego (GameManager), sistema de turnos y UI adaptativa.
  * **Mecánicas:** 20 niveles con curva de dificultad progresiva, multiplicadores de entorno y puertas lógicas.
  * **Sistemas:** Persistencia de progreso del jugador (PlayerPrefs) y herramientas de "Quality of Life" (modo rápido).
  * **Arte:** Assets, sprites y animaciones pixel art creados 100% a mano desde cero.

### [Hell Masquerade (Global Game Jam 2026)](https://github.com/edu-gutierrez/hell-masquerade)

Juego completo desarrollado solo en 48h.

* **Tech Stack:** C#, Unity.
* **Estado:** Completo y jugable.
* **Focus:** Prototipado rapido y jugabilidad.
