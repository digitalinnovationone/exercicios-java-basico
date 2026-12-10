# Java Basics — Exercises and Learning Projects

A collection of practical Java exercises and project challenges created while studying the language, programming fundamentals, and object-oriented programming.

## About

This repository documents a learning journey through Java. It contains exercise statements, selected Java implementations, and larger project challenges intended to strengthen problem-solving and software development skills.

The original exercise statements are kept in Portuguese. Repository documentation and navigation are provided in English.

## Learning Objectives

- Practice Java syntax, variables, operators, and input/output.
- Apply conditional statements, loops, and control flow.
- Understand classes, objects, abstraction, and encapsulation.
- Explore inheritance and polymorphism.
- Work with interfaces, lambda expressions, and collections.
- Build problem-solving skills through progressively larger projects.

## Technologies

- **Language:** Java
- **Recommended JDK:** Java 17 or later
- **Tools:** JDK command-line tools (\`javac\` and \`java\`)

No build tool is required for the standalone exercise groups currently included in this repository.

## Repository Structure

\`\`\`text
.
├── docs/
│   ├── exercises/       # Exercise statements, grouped by topic
│   └── projects/        # Larger project specifications
├── src/
│   └── exercises/       # Available Java solutions
├── images/              # Images referenced by project specifications
├── README.md
└── .gitignore
\`\`\`

## Exercise Roadmap

| Module | Topics | Exercise statements | Available solutions |
|---|---|---|---|
| 01 | Java fundamentals | [Read exercises](docs/exercises/01-java-fundamentals.md) | [View solutions](src/exercises/fundamentals/) |
| 02 | Control structures | [Read exercises](docs/exercises/02-control-structures.md) | [View solutions](src/exercises/control-structures/) |
| 03 | Abstraction and encapsulation | [Read exercises](docs/exercises/03-abstraction-and-encapsulation.md) | [View solutions](src/exercises/abstraction-and-encapsulation/) |
| 04 | Inheritance and polymorphism | [Read exercises](docs/exercises/04-inheritance-and-polymorphism.md) | Not available yet |
| 05 | Interfaces and lambda expressions | [Read exercises](docs/exercises/05-interfaces-and-lambda.md) | Not available yet |
| 06 | Collections and Java utilities | [Read exercises](docs/exercises/06-collections-and-java-utilities.md) | Not available yet |

## Project Challenges

These specifications describe larger projects that can be developed as separate applications.

1. [Interactive menu calculator](docs/projects/01-programming-fundamentals.md)
2. [Sudoku game](docs/projects/02-oop-and-data-structures.md)
3. [Memory game](docs/projects/03-exceptions-io-and-dependencies.md)
4. [Task management board with MySQL](docs/projects/04-advanced-techniques-and-persistence.md)

Project specifications are included as learning challenges; their presence does not mean an implementation is already available in this repository.

## Running the Available Solutions

Install a JDK (Java 17 or later) and open a terminal in the directory of the exercise group you want to run.

### Fundamentals

\`\`\`bash
cd src/exercises/fundamentals
javac -d out *.java
java -cp out Main
\`\`\`

To run the square-area exercise instead:

\`\`\`bash
java -cp out AreaDoQuadrado
\`\`\`

### Control Structures

Compile the examples:

\`\`\`bash
cd src/exercises/control-structures
javac -d out *.java
\`\`\`

Run an exercise by its class name:

\`\`\`bash
java -cp out Tabuada
java -cp out IMCorporal
java -cp out ImprimeNum
\`\`\`

### Abstraction and Encapsulation

\`\`\`bash
cd src/exercises/abstraction-and-encapsulation
javac -d out *.java
java -cp out Main
\`\`\`

Each exercise group is compiled independently. The generated \`out/\` directory is ignored by Git.

## Learning Progress

The repository currently contains exercise statements for all six modules and Java solutions for the first three modules. The remaining modules and project challenges can be implemented progressively.

## Notes

- Existing Java solutions are preserved as learning work; they are not presented as production-ready applications.
- Some exercise statements and their current solutions may differ in details. Review the original requirements when extending an implementation.
- New solutions should remain organized by topic and should include clear instructions when additional setup is required.

---

Made for continuous learning and practical Java development.
