# MATHICALLY - PROJECT TECHNICAL REPORT
**Educational Mathematics Learning Game**
**Target User:** Evelyn Villatoro (Age 7)
**Platform:** Unity 2D (Desktop: Windows/macOS)
**Learning Methodology:** Discovery-Based Mathematical Concept Acquisition

**Project Initiated:** November 9, 2025
**Current Status:** Foundation Setup Phase

---

## Executive Summary

Mathically is an educational video game designed to teach mathematics through discovery-based puzzle solving. Rather than relying on rote memorization, the game presents mathematical concepts through interactive environmental puzzles where players manipulate objects to understand abstract mathematical relationships.

The core pedagogical approach emphasizes:
- **Active experimentation** over passive instruction
- **Visual and kinesthetic learning** through object manipulation
- **Discovery moments** where understanding emerges from exploration
- **Immediate feedback** through game mechanics
- **Intrinsic motivation** via engaging puzzle challenges

This technical report documents the complete architecture, implementation details, educational framework, and development methodology for the Mathically project.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Educational Philosophy](#educational-philosophy)
3. [Technical Architecture](#technical-architecture)
4. [System Design](#system-design)
5. [Implementation Details](#implementation-details)
6. [Development Methodology](#development-methodology)
7. [Testing Strategy](#testing-strategy)
8. [Future Roadmap](#future-roadmap)
9. [Appendices](#appendices)

---

## 1. Project Overview

### 1.1 Project Goals

**Primary Goal:**
Create an engaging educational game that teaches 7-year-old children mathematical concepts through discovery-based puzzle solving.

**Secondary Goals:**
- Develop transferable problem-solving skills
- Foster positive attitude toward mathematics
- Build confidence through achievable challenges
- Track learning progress and adapt difficulty

### 1.2 Target Audience

**Primary User:** 7-year-old children (specifically designed for Evelyn Villatoro)

**Age-Appropriate Characteristics:**
- Reading level: Minimal text reliance, icon and symbol-based interface
- Attention span: 5-15 minute play sessions
- Motor skills: Simple point-and-click or WASD movement
- Cognitive development: Concrete operational stage, transitioning to abstract thinking
- Mathematical level: Addition/subtraction within 20, early place value concepts

### 1.3 Technology Stack

**Game Engine:** Unity 2022 LTS (Long Term Support)
**Programming Language:** C# (.NET Standard 2.1)
**Target Platforms:** Desktop (Windows, macOS)
**Version Control:** Git with GitHub (git@github.com:ExhumedCode/Mathically.git)
**Testing Framework:** Unity Test Runner (NUnit-based)

**Rationale for Unity:**
- Industry-standard engine with extensive documentation
- Robust 2D game development tools
- Cross-platform export capabilities
- Large asset marketplace for future expansion
- Strong C# integration with Visual Studio/Rider

### 1.4 Project Scope

**Phase 1 (Foundation):**
- Core game architecture
- First prototype puzzle (locked door example)
- Basic UI framework
- Educational content system

**Phase 2 (First World):**
- 8-10 levels teaching addition concepts
- Complete menu and navigation system
- Progress tracking and save system
- Placeholder art and basic audio

**Phase 3 (Validation):**
- User testing with target audience
- Educational effectiveness assessment
- Iterative refinement
- Performance optimization

**Phase 4 (Expansion - Ongoing):**
- Additional mathematical concepts (subtraction, place value, fractions)
- Enhanced visual and audio production
- Advanced puzzle mechanics
- Analytics and detailed progress reporting

---

## 2. Educational Philosophy

### 2.1 Discovery-Based Learning

**Core Principle:**
Mathematics is learned most effectively when students construct understanding through active exploration rather than passive reception of facts.

**Implementation in Mathically:**

1. **Environmental Storytelling:**
   - Puzzles present mathematical relationships implicitly through level design
   - Visual symbols and object behaviors communicate concepts
   - No explicit instruction or tutorials interrupt exploration

2. **Hypothesis Testing:**
   - Players form hypotheses about how objects interact
   - Immediate feedback confirms or refutes hypotheses
   - Safe experimentation environment with no punishment for errors

3. **Scaffolded Discovery:**
   - Early levels provide more constraints (fewer possible actions)
   - Progressive reduction of guidance as pattern recognition develops
   - Multiple solution paths encourage creative problem-solving

4. **Eureka Moments:**
   - Puzzles designed to create "aha!" moments of insight
   - Connection between physical manipulation and abstract concepts
   - Intrinsic reward of understanding reinforces learning

### 2.2 Age-Appropriate Mathematics (Age 7)

Based on educational research and developmental psychology, appropriate mathematical concepts for 7-year-olds include:

**Number Sense:**
- Counting and cardinality (understanding quantities)
- Number relationships (more/less, equal/unequal)
- Part-whole relationships (6 is 2+4, or 3+3, or 5+1)

**Operations:**
- Addition within 20 (fluency goal: within 10)
- Subtraction as inverse of addition
- Understanding of commutative property (2+4 = 4+2)
- Understanding of associative property for simple cases

**Place Value:**
- Understanding tens and ones
- Decomposing numbers (17 = 1 ten + 7 ones)
- Comparing two-digit numbers

**Patterns and Relationships:**
- Even and odd numbers
- Skip counting (2s, 5s, 10s)
- Simple number patterns

### 2.3 Cognitive Development Considerations

**Concrete Operational Stage (Ages 7-11):**
- Logical thinking about concrete objects
- Difficulty with abstract/hypothetical concepts
- Need for visual and physical representations
- Developing conservation of number concept

**Design Implications:**
- Mathematics represented through manipulable objects
- Visual feedback for all operations
- Gradual transition from concrete to abstract
- Multiple representations of same concept

---

## 3. Technical Architecture

### 3.1 Architecture Overview

Mathically employs a layered architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────┐
│          PRESENTATION LAYER (UI/UX)             │
│  Menus, HUD, Visual Feedback, Animations       │
└─────────────────────────────────────────────────┘
                      ↕
┌─────────────────────────────────────────────────┐
│         GAME LOGIC LAYER (Controllers)          │
│  Player Input, Puzzle Logic, Scene Management  │
└─────────────────────────────────────────────────┘
                      ↕
┌─────────────────────────────────────────────────┐
│       EDUCATIONAL CONTENT LAYER (Systems)       │
│  Concept Validation, Progress Tracking, AI     │
└─────────────────────────────────────────────────┘
                      ↕
┌─────────────────────────────────────────────────┐
│           DATA LAYER (Models)                   │
│  ScriptableObjects, Save Data, Configuration   │
└─────────────────────────────────────────────────┘
                      ↕
┌─────────────────────────────────────────────────┐
│           CORE SYSTEMS (Infrastructure)         │
│  GameManager, EventBus, SaveSystem, Audio      │
└─────────────────────────────────────────────────┘
```

**Architecture Principles:**
- **Separation of Concerns:** Each layer has distinct responsibilities
- **Dependency Inversion:** High-level modules don't depend on low-level details
- **Event-Driven Communication:** Loose coupling via event bus pattern
- **Data-Driven Design:** Content separated from code for easy updates
- **Testability:** Unit testing enabled through clear interfaces

### 3.2 Design Patterns

**Singleton Pattern:**
- GameManager (central game state)
- SaveManager (persistent data)
- AudioManager (sound effects and music)
- EventBus (global event system)

**Observer Pattern:**
- UI updates in response to game state changes
- Achievement/progress tracking
- Analytics event logging

**State Machine Pattern:**
- Game flow states (MainMenu → LevelSelect → Gameplay → Victory)
- Puzzle states (Unsolved → InProgress → Solved)
- Player states (Idle → Moving → Interacting)

**Strategy Pattern:**
- Different puzzle types implementing IPuzzle interface
- Validation strategies for different mathematical concepts
- Difficulty adjustment algorithms

**Factory Pattern:**
- Level instantiation from ScriptableObject data
- Interactive object creation
- UI element generation

**Command Pattern:**
- Player actions (for undo/redo if needed)
- Tutorial system instructions
- Analytics event recording

### 3.3 Project Directory Structure

```
Mathically/
├── .git/                           # Version control
├── .gitignore                      # Unity-specific ignore patterns
│
├── Assets/                         # Unity project assets
│   ├── _Project/                   # Main project assets (underscore for top sorting)
│   │   ├── Scripts/
│   │   │   ├── Core/              # Core systems (GameManager, EventBus, etc.)
│   │   │   │   ├── Managers/
│   │   │   │   ├── Systems/
│   │   │   │   └── Utilities/
│   │   │   ├── Education/         # Educational content systems
│   │   │   │   ├── Concepts/
│   │   │   │   ├── Validation/
│   │   │   │   └── Progression/
│   │   │   ├── Puzzles/           # Puzzle implementations
│   │   │   │   ├── Base/
│   │   │   │   └── Types/
│   │   │   ├── UI/                # User interface
│   │   │   │   ├── Menus/
│   │   │   │   ├── HUD/
│   │   │   │   └── Components/
│   │   │   └── Player/            # Player controller
│   │   ├── Scenes/
│   │   │   ├── _Main.unity        # Main loading scene
│   │   │   ├── Menus/
│   │   │   │   ├── MainMenu.unity
│   │   │   │   └── LevelSelect.unity
│   │   │   ├── Levels/
│   │   │   │   ├── World_01_Addition/
│   │   │   │   ├── World_02_Subtraction/
│   │   │   │   └── Prototypes/
│   │   │   └── Prefabs/           # Prefab testing scenes
│   │   ├── Prefabs/
│   │   │   ├── Puzzles/
│   │   │   ├── UI/
│   │   │   └── Environment/
│   │   ├── Data/                  # ScriptableObject assets
│   │   │   ├── Concepts/
│   │   │   ├── Levels/
│   │   │   └── Progression/
│   │   └── Resources/             # Runtime-loaded assets
│   ├── Art/                       # Visual assets
│   │   ├── Sprites/
│   │   ├── UI/
│   │   └── Animations/
│   ├── Audio/
│   │   ├── Music/
│   │   └── SFX/
│   └── Fonts/
│
├── documentation/                 # Project documentation
│   ├── PROJECT_REPORT.md         # This document
│   ├── GAME_DESIGN_DOCUMENT.md   # Game design details
│   ├── EDUCATIONAL_FRAMEWORK.md  # Learning objectives
│   ├── TEST_PLAN.md              # Testing strategy
│   └── for_claude/               # AI development context
│       └── project_context.md
│
├── images/                        # Visual documentation
│   ├── UML/                      # Architecture diagrams (SVG)
│   └── Flowchart/                # Process diagrams (Mermaid)
│
├── Builds/                        # Export builds (gitignored)
│
└── README.md                      # Project overview and setup
```

---

## 4. System Design

### 4.1 Core Systems

#### GameManager (Singleton)

**Responsibilities:**
- Central game state management
- Scene loading and transitions
- Global game configuration
- Initialization of other managers

**Key Methods:**
```csharp
public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    public GameState CurrentState { get; private set; }

    public void ChangeState(GameState newState);
    public void LoadLevel(string levelName);
    public void ReturnToMainMenu();
    public void QuitGame();
}
```

#### EventBus (Singleton)

**Responsibilities:**
- Decoupled communication between systems
- Event subscription and publishing
- Type-safe event handling

**Key Methods:**
```csharp
public class EventBus : MonoBehaviour
{
    public static EventBus Instance { get; private set; }

    public void Subscribe<T>(Action<T> listener) where T : IGameEvent;
    public void Unsubscribe<T>(Action<T> listener) where T : IGameEvent;
    public void Publish<T>(T gameEvent) where T : IGameEvent;
}
```

#### SaveManager (Singleton)

**Responsibilities:**
- Persistent data storage and retrieval
- Player progress tracking
- Settings management

**Key Methods:**
```csharp
public class SaveManager : MonoBehaviour
{
    public static SaveManager Instance { get; private set; }

    public SaveData CurrentSaveData { get; private set; }

    public void SaveGame();
    public void LoadGame();
    public void ResetProgress();
    public void UpdateLevelProgress(string levelId, bool completed);
}
```

#### AudioManager (Singleton)

**Responsibilities:**
- Background music playback
- Sound effect management
- Volume control
- Audio settings persistence

**Key Methods:**
```csharp
public class AudioManager : MonoBehaviour
{
    public static AudioManager Instance { get; private set; }

    public void PlayMusic(AudioClip clip, bool loop = true);
    public void PlaySFX(AudioClip clip, float volume = 1.0f);
    public void SetMusicVolume(float volume);
    public void SetSFXVolume(float volume);
}
```

### 4.2 Educational Content System

#### Concept Base (Abstract ScriptableObject)

**Purpose:** Define mathematical concepts with validation logic

```csharp
public abstract class MathConcept : ScriptableObject
{
    public string conceptName;
    public string description;
    public int recommendedAge;
    public Sprite conceptIcon;

    public abstract bool ValidateAnswer(object input);
    public abstract string GetHint(int hintLevel);
    public abstract DifficultyLevel GetDifficulty();
}
```

#### Example: Addition Concept

```csharp
public class AdditionConcept : MathConcept
{
    public int operand1;
    public int operand2;
    public int expectedSum;

    public override bool ValidateAnswer(object input)
    {
        if (input is int sum)
        {
            return sum == expectedSum;
        }
        return false;
    }

    public override string GetHint(int hintLevel)
    {
        // Progressive hint system
        switch (hintLevel)
        {
            case 1: return $"Try combining {operand1} and {operand2}";
            case 2: return $"What is {operand1} + {operand2}?";
            case 3: return $"The answer is {expectedSum}";
            default: return "Experiment with the blocks!";
        }
    }
}
```

#### Progress Tracker

**Purpose:** Monitor player learning and adapt difficulty

```csharp
public class ProgressTracker : MonoBehaviour
{
    public PlayerProgress CurrentProgress { get; private set; }

    public void RecordConceptAttempt(MathConcept concept, bool success);
    public void RecordLevelCompletion(string levelId, float completionTime);
    public float GetConceptMastery(string conceptName);
    public DifficultyLevel GetRecommendedDifficulty();
}
```

### 4.3 Puzzle System

#### IPuzzle Interface

```csharp
public interface IPuzzle
{
    PuzzleState CurrentState { get; }
    MathConcept AssociatedConcept { get; }

    void Initialize();
    void OnPlayerInteraction(InteractableObject obj);
    bool CheckWinCondition();
    void OnPuzzleSolved();
    void Reset();
}
```

#### Puzzle Base Class

```csharp
public abstract class PuzzleBase : MonoBehaviour, IPuzzle
{
    public PuzzleState CurrentState { get; protected set; }
    public MathConcept AssociatedConcept { get; protected set; }

    public virtual void Initialize()
    {
        CurrentState = PuzzleState.Unsolved;
    }

    public abstract void OnPlayerInteraction(InteractableObject obj);

    public virtual bool CheckWinCondition()
    {
        // Default implementation - override in derived classes
        return false;
    }

    public virtual void OnPuzzleSolved()
    {
        CurrentState = PuzzleState.Solved;
        EventBus.Instance.Publish(new PuzzleSolvedEvent(this));
    }

    public virtual void Reset()
    {
        CurrentState = PuzzleState.Unsolved;
    }
}
```

---

## 5. Implementation Details

### 5.1 First Puzzle: Locked Door Example

**Concept:** Addition (2 + 4 = 6)

**Mechanics:**
1. Player enters room with locked door
2. Six floor blocks numbered 1-6 visible
3. Above door: '+' symbol (initially unlit)
4. Player steps on blocks to activate them
5. Symbol lights up when even number of blocks activated
6. Door opens when correct blocks (2 and 4) are activated

**Implementation Components:**

**FloorBlock.cs:**
```csharp
public class FloorBlock : InteractableObject
{
    public int numberValue;
    public bool isActivated = false;

    public SpriteRenderer spriteRenderer;
    public Color activatedColor = Color.green;
    public Color deactivatedColor = Color.gray;

    public void Toggle()
    {
        isActivated = !isActivated;
        UpdateVisual();
        NotifyPuzzleManager();
    }

    private void UpdateVisual()
    {
        spriteRenderer.color = isActivated ? activatedColor : deactivatedColor;
    }
}
```

**LockedDoorPuzzle.cs:**
```csharp
public class LockedDoorPuzzle : PuzzleBase
{
    public FloorBlock[] floorBlocks;
    public Door door;
    public SymbolDisplay symbolDisplay;

    private AdditionConcept additionConcept;

    public override void Initialize()
    {
        base.Initialize();

        // Create concept: 2 + 4 = 6
        additionConcept = ScriptableObject.CreateInstance<AdditionConcept>();
        additionConcept.operand1 = 2;
        additionConcept.operand2 = 4;
        additionConcept.expectedSum = 6;

        AssociatedConcept = additionConcept;
    }

    public override void OnPlayerInteraction(InteractableObject obj)
    {
        if (obj is FloorBlock block)
        {
            block.Toggle();
            CheckWinCondition();
        }
    }

    public override bool CheckWinCondition()
    {
        // Get sum of activated blocks
        int sum = 0;
        foreach (var block in floorBlocks)
        {
            if (block.isActivated)
            {
                sum += block.numberValue;
            }
        }

        // Update symbol (lights up on even count)
        int activeCount = floorBlocks.Count(b => b.isActivated);
        symbolDisplay.SetLit(activeCount % 2 == 0);

        // Check if correct answer
        if (additionConcept.ValidateAnswer(sum))
        {
            OnPuzzleSolved();
            door.Open();
            return true;
        }

        return false;
    }
}
```

**Learning Discovery Path:**
1. **Exploration:** Player steps on blocks, observes number labels
2. **Pattern Recognition:** Symbol lights up on even counts (2, 4, 6 blocks)
3. **Hypothesis Formation:** "Maybe I need specific numbers?"
4. **Experimentation:** Trying different combinations
5. **Discovery:** Finding that 2+4=6 opens door
6. **Concept Transfer:** Understanding addition as combining quantities

---

## 6. Development Methodology

### 6.1 Agent-Based Development

The project employs a multi-agent development approach with specialized roles:

**Agent 1: Core Systems Architect**
- Responsibilities: GameManager, EventBus, SaveSystem, core architecture
- Focus: Reusable systems, performance, maintainability

**Agent 2: Educational Designer**
- Responsibilities: MathConcept classes, validation logic, progression algorithms
- Focus: Educational accuracy, age-appropriateness, learning effectiveness

**Agent 3: Puzzle Designer**
- Responsibilities: Level creation, puzzle mechanics, difficulty balancing
- Focus: Discovery-based design, player experience, engagement

**Agent 4: UI/UX Developer**
- Responsibilities: Menus, HUD, visual feedback, child-friendly interfaces
- Focus: Clarity, accessibility, visual communication

**Agent 5: Integration & QA**
- Responsibilities: Testing, bug tracking, educational validation
- Focus: Quality assurance, requirements compliance

**Agent 6: Documentation Specialist**
- Responsibilities: Technical documentation, diagrams, context maintenance
- Focus: Comprehensive documentation, professional presentation

### 6.2 Development Workflow

**Branching Strategy:**
- `main`: Production-ready releases
- `develop`: Integration branch
- `feature/*`: Individual feature development
- `bugfix/*`: Bug fixes

**Commit Convention:**
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: feat, fix, docs, style, refactor, test, chore

**Development Cycle:**
1. Feature planning and design
2. Implementation on feature branch
3. Unit testing
4. Code review
5. Integration testing
6. Merge to develop
7. User testing
8. Release to main

### 6.3 Testing Strategy

**Unit Tests:**
- MathConcept validation logic
- Save/load functionality
- Utility functions
- Edge case handling

**Integration Tests:**
- Puzzle solving workflows
- Scene transitions
- Progress tracking
- UI interactions

**Educational Content Tests:**
- Mathematical accuracy validation
- Age-appropriateness verification
- Hint system effectiveness
- Difficulty progression

**User Testing:**
- Observation of target user gameplay
- Learning effectiveness assessment
- Usability evaluation
- Engagement metrics

---

## 7. Testing Strategy

*Detailed testing strategy will be documented in TEST_PLAN.md*

**Testing Objectives:**
- Verify educational content accuracy (100%)
- Ensure game mechanics function correctly
- Validate user experience for target age
- Confirm performance targets (60 FPS)

**Testing Types:**
- Unit tests for core systems
- Integration tests for gameplay flows
- Educational content validation
- User acceptance testing with Evelyn

---

## 8. Future Roadmap

### 8.1 Phase 1: Foundation (Current)
- ✅ Git repository initialization
- ✅ Project structure setup
- ✅ Documentation framework
- 🔄 Unity project creation
- 🔄 Core systems implementation
- 🔄 First puzzle prototype

### 8.2 Phase 2: First World (Weeks 4-8)
- Addition concept levels (8-10 levels)
- Complete UI/UX system
- Progress tracking
- Save/load functionality

### 8.3 Phase 3: Validation (Weeks 9-12)
- User testing with Evelyn
- Educational effectiveness assessment
- Performance optimization
- Polish and refinement

### 8.4 Phase 4: Expansion (Ongoing)
- Subtraction world
- Place value world
- Enhanced visuals
- Advanced mechanics
- Analytics system

---

## 9. Appendices

### 9.1 Glossary

**Discovery-Based Learning:** Educational approach where students learn through exploration and experimentation rather than direct instruction.

**Scaffolding:** Temporary support structures that guide learning, gradually removed as competence increases.

**Concrete Operational Stage:** Piaget's developmental stage (ages 7-11) where logical thinking about concrete objects emerges.

**ScriptableObject:** Unity data container that exists as an asset file, enabling data-driven design.

### 9.2 References

- Unity Documentation: https://docs.unity3d.com/
- Educational game design research
- Child development psychology (Piaget, Vygotsky)
- Mathematics education standards

### 9.3 Version History

| Version | Date | Description | Author |
|---------|------|-------------|--------|
| 1.0.0 | 2025-11-09 | Initial project foundation setup | Claude Code |

---

## Status Summary

**Current Phase:** Foundation Setup
**Completion:** 30%
**Next Milestone:** Unity project creation and core systems implementation

**Recent Updates:**
- ✅ Git repository initialized
- ✅ GitHub remote connected
- ✅ Project structure created
- ✅ Initial documentation established

**Next Actions:**
- Create Unity 2D project
- Implement GameManager singleton
- Build first puzzle prototype
- Begin educational content system

---

*This document is maintained as a living technical reference and will be updated throughout the project lifecycle.*
