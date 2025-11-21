# Creature Combat Simulator (OOP & Git Practice)
This project serves as a practical exercise to reinforce Object-Oriented Programming (OOP) principles in Python (specifically Inheritance) while simulating a professional workflow using Git branching strategies. All creature features were developed on separate branches and integrated into main.

## Learning & Technical Objectives
### OOP Focus (Python)
- Classes & Inheritance: Implementing a Creature base class and extending functionality across specialized subclasses.

- Polymorphism: Overriding and extending core methods (e.g., attack()) for unique creature types.

### Git Workflow
- Feature Branching: Creating, switching, and managing independent feature branches.

- Integration: Performing merge operations, including complex conflict resolution.

- History: Maintaining a clean, traceable version history.

# Project Structure
oop_creature_code/
│
├── creature_simulation.py   # Contains Base Class (Creature) and all Subclasses (Flying, Swimming, Fire)
└── README.md

# How to Run
1. Click run button or type "oop_turtle_code.py"
2. Test Verification: The output will sequentially demonstrate core functionality for all objects:

Basic Creature initialization and attacks.

- FlyingCreature—verification of altitude changes and bonus airborne attacks.

- SwimmingCreature—verification of depth changes and underwater attack logic.

- FireCreature—verification of fire level control and calculation of fire-based bonus damage.

# Viewing the Workflow History
To view the full history of the feature development workflow, including all branches and merges:
git log --graph --all