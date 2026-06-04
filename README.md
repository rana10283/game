
# Flappy Bird

A simple Flappy Bird clone game built with Java, demonstrating core Object-Oriented Programming (OOP) concepts such as Encapsulation, Abstraction, Inheritance, and Polymorphism.

## Getting Started

### Prerequisites

* Java JDK 8 or higher
* Any Java IDE (IntelliJ IDEA, Eclipse, VS Code) or terminal

### Run the Game

#### Using Terminal

```bash
javac *.java
java App
```

#### Using IDE

Open the project and run `App.java`.

## How to Play

Press the **Spacebar** to make the bird flap.

### Objective

* Avoid hitting the pipes.
* Do not touch the ground.
* Do not hit the top boundary.
* Score points by passing through pipe gaps.

## OOP Concepts Used

* **Encapsulation**: Game data and behaviors are organized within classes.
* **Abstraction**: Complex game logic is hidden behind simple class interfaces.
* **Inheritance**: Related classes can share common properties and behaviors.
* **Polymorphism**: Different objects can be handled through common interfaces or methods.

## File Structure

```text
java_game_project/
│
├── src/
│   ├── App.java
│   ├── Bird.java
│   ├── Difficulty.java
│   ├── GamePanel.java
│   ├── GameState.java
│   ├── Pipe.java
│   ├── PipeManager.java
│   └── ScoreManager.java
│
├── assets/
│   └── (game images)
│
├── out/
│   └── (compiled .class files)
│
└── README.md
```

## Features

* Bird movement and gravity system
* Random pipe generation
* Collision detection
* Score tracking
* Multiple game states
* Clean OOP-based design
* Simple and interactive gameplay

## License

This project was created for educational and learning purposes only.

The original Flappy Bird game was created by Dong Nguyen.

## Contributors

rana10283
