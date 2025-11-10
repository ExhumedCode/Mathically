# Mathically
**Educational Mathematics Learning Through Discovery**

![Project Status](https://img.shields.io/badge/status-in%20development-yellow)
![Unity Version](https://img.shields.io/badge/unity-2022%20LTS-blue)
![Platform](https://img.shields.io/badge/platform-desktop-green)
![License](https://img.shields.io/badge/license-private-red)

An educational video game designed for 7-year-old children that teaches mathematics through discovery-based puzzle solving. Created with love for Evelyn Villatoro.

---

## Project Vision

Mathically embeds mathematical concepts in engaging environmental puzzles where players learn by experimentation and discovery rather than memorization. The game creates "aha!" moments where mathematical understanding emerges naturally from gameplay.

**Example Puzzle:**
> A locked door blocks your path. Six numbered blocks (1-6) lie on the floor. Above the door, a '+' symbol lights up when an even number of blocks are activated. Through experimentation, you discover that activating blocks 2 and 4 (sum = 6) opens the door. You've just learned addition through discovery!

---

## Key Features

- **Discovery-Based Learning:** No explicit tutorials - concepts emerge through play
- **Age-Appropriate Design:** Tailored specifically for 7-year-old cognitive development
- **Safe Experimentation:** No penalties for incorrect attempts, encouraging exploration
- **Immediate Feedback:** Visual and audio responses guide learning
- **Progressive Difficulty:** Scaffolded challenges building from simple to complex
- **Adaptive Learning:** (Future) Adjusts difficulty based on individual progress

---

## Educational Goals

### World 1: Addition Adventure
- Understand addition as combining quantities
- Master addition within 20
- Discover commutative property (2+4 = 4+2)
- Recognize multiple paths to same sum

### Future Worlds
- **World 2:** Subtraction as inverse of addition
- **World 3:** Place value (tens and ones)
- **World 4:** Number patterns (even/odd, skip counting)

---

## Technology Stack

- **Engine:** Unity 2022 LTS
- **Language:** C# (.NET Standard 2.1)
- **Platform:** Desktop (Windows, macOS)
- **Version Control:** Git + GitHub
- **Testing:** Unity Test Runner (NUnit)

---

## Project Structure

```
Mathically/
├── Assets/                         # Unity project assets (to be created)
│   └── _Project/                   # Main game content
│       ├── Scripts/                # C# code
│       ├── Scenes/                 # Unity scenes
│       ├── Prefabs/                # Reusable objects
│       ├── Data/                   # ScriptableObjects
│       └── Resources/              # Runtime-loaded assets
├── documentation/                  # Complete project documentation
│   ├── PROJECT_REPORT.md          # Technical architecture
│   ├── GAME_DESIGN_DOCUMENT.md    # Game mechanics & design
│   ├── EDUCATIONAL_FRAMEWORK.md   # Learning objectives
│   ├── TEST_PLAN.md               # Testing strategy (TBD)
│   └── for_claude/                # AI development context
├── images/                         # Visual documentation
│   ├── UML/                       # Architecture diagrams (SVG)
│   └── Flowchart/                 # Process diagrams (Mermaid)
├── Builds/                         # Export builds (gitignored)
└── README.md                       # This file
```

---

## Getting Started

### Prerequisites

**Required:**
- Unity Hub (latest version)
- Unity 2022 LTS (2022.3.x recommended)
- Git (for version control)
- C# IDE (Visual Studio, VS Code with C# extension, or JetBrains Rider)

**Recommended:**
- At least 8GB RAM
- 5GB free disk space
- macOS 12+ or Windows 10+

### Installation & Setup

#### Step 1: Clone the Repository

```bash
# HTTPS
git clone https://github.com/ExhumedCode/Mathically.git
cd Mathically

# OR SSH (recommended)
git clone git@github.com:ExhumedCode/Mathically.git
cd Mathically
```

#### Step 2: Install Unity

1. Download Unity Hub: https://unity.com/download
2. Open Unity Hub
3. Go to **Installs** tab
4. Click **Install Editor**
5. Select **Unity 2022 LTS** (latest 2022.3.x version)
6. In modules, ensure you select:
   - **Windows Build Support** (if on Windows)
   - **Mac Build Support** (if on macOS)
   - **Visual Studio** or **Visual Studio for Mac** (or use your preferred IDE)
   - **Documentation** (optional but helpful)

#### Step 3: Create Unity Project

**IMPORTANT:** The Unity project needs to be created within this directory.

1. Open Unity Hub
2. Click **New Project**
3. Select **2D Core** template
4. Set project name: `Mathically`
5. **Set location to:** `/Users/nelsonvillatoro/PROJECTS/Mathically`
   - **Critical:** Point directly to this directory, not a subdirectory
   - Unity will create the `Assets/` folder and other Unity-specific folders here
6. Click **Create Project**

Unity will:
- Create `Assets/`, `Packages/`, `ProjectSettings/`, and other folders
- Initialize the project
- Open the Unity Editor

#### Step 4: Configure Project Settings

Once Unity opens:

1. **Platform Settings:**
   - File → Build Settings
   - Select **PC, Mac & Linux Standalone**
   - Click **Switch Platform** (if not already selected)

2. **Project Settings:**
   - Edit → Project Settings → Player
   - Set **Company Name:** Your choice (e.g., "Villatoro Games")
   - Set **Product Name:** Mathically
   - Set **Default Icon:** (can customize later)

3. **Quality Settings:**
   - Edit → Project Settings → Quality
   - Ensure **VSync Count** is set to "Every V Blank" for smooth 60 FPS

4. **Input Settings (New Input System - Optional but Recommended):**
   - Window → Package Manager
   - Search for "Input System"
   - Install "Input System" package
   - When prompted, allow Unity to restart

#### Step 5: Verify Git Integration

After Unity project creation, verify your git repository is still intact:

```bash
git status
```

You should see new Unity-generated files. The `.gitignore` we created earlier will handle excluding build artifacts.

#### Step 6: Initial Unity Commit

```bash
# Stage all Unity-generated files
git add .

# Commit Unity project
git commit -m "chore: add Unity project files and configuration"

# Push to GitHub
git push origin main
```

---

## Development Workflow

### Branching Strategy

- **main:** Production-ready releases
- **develop:** Integration branch (create this after Unity setup)
- **feature/[feature-name]:** Individual feature development
- **bugfix/[bug-name]:** Bug fixes

### Creating a Feature Branch

```bash
# Create and switch to develop branch
git checkout -b develop

# Create a feature branch from develop
git checkout -b feature/game-manager

# Work on your feature...

# When complete, commit and push
git add .
git commit -m "feat(core): implement GameManager singleton"
git push origin feature/game-manager

# Merge back to develop (or create PR on GitHub)
git checkout develop
git merge feature/game-manager
```

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(puzzles): add locked door puzzle prototype
fix(ui): correct button alignment in main menu
docs(readme): update installation instructions
test(core): add unit tests for SaveManager
```

---

## Architecture Overview

### Core Systems (Singletons)

**GameManager:**
- Central game state management
- Scene loading and transitions
- Game configuration

**EventBus:**
- Decoupled event-driven communication
- Type-safe event publishing/subscribing
- System coordination

**SaveManager:**
- Player progress persistence
- Settings management
- Save/load functionality

**AudioManager:**
- Background music playback
- Sound effects management
- Volume control

### Educational Content System

**ScriptableObject Architecture:**
- `MathConcept` base class for all mathematical concepts
- Specific implementations: `AdditionConcept`, `SubtractionConcept`, etc.
- Data-driven design separating content from code

**Progress Tracking:**
- Player performance analytics
- Skill mastery assessment
- Adaptive difficulty (future)

### Puzzle Framework

**IPuzzle Interface:**
- Standardized puzzle implementation
- Win condition checking
- State management

**Puzzle Types:**
- Activation puzzles (step on blocks)
- Combination puzzles (select correct numbers)
- Ordering puzzles (arrange by value)
- Pattern puzzles (discover mathematical patterns)

---

## Documentation

### For Developers

- **[PROJECT_REPORT.md](documentation/PROJECT_REPORT.md)** - Complete technical architecture, system design, and implementation details
- **[GAME_DESIGN_DOCUMENT.md](documentation/GAME_DESIGN_DOCUMENT.md)** - Game mechanics, level design, and player experience
- **[for_claude/project_context.md](documentation/for_claude/project_context.md)** - AI development context and decision history

### For Educators

- **[EDUCATIONAL_FRAMEWORK.md](documentation/EDUCATIONAL_FRAMEWORK.md)** - Learning objectives, pedagogical approach, and educational philosophy

### For Testers

- **[TEST_PLAN.md](documentation/TEST_PLAN.md)** - Testing strategy and validation (to be created)

---

## Development Phases

### Phase 1: Foundation (Current) ✅
- ✅ Repository setup
- ✅ Documentation framework
- ✅ Project structure
- 🔄 Unity project creation
- ⏳ Core systems implementation

### Phase 2: First Prototype (Weeks 2-4)
- Core system implementation (GameManager, EventBus, etc.)
- First puzzle prototype (Locked Door)
- Basic player controller
- Simple UI framework

### Phase 3: First World (Weeks 4-8)
- 10 addition levels
- Complete UI/UX
- Progress tracking
- Save/load system

### Phase 4: Validation (Weeks 8-12)
- User testing with Evelyn
- Educational effectiveness assessment
- Performance optimization
- Polish and refinement

### Phase 5: Expansion (Ongoing)
- Additional worlds (Subtraction, Place Value, Patterns)
- Enhanced visuals and audio
- Advanced mechanics
- Analytics system

---

## Testing

### Running Tests

```bash
# Open Unity Editor
# Window → General → Test Runner

# Run all tests
# Click "Run All" in Test Runner window

# Or run specific test assembly
# Right-click assembly → Run
```

### Writing Tests

Tests are located in `Assets/_Project/Tests/`

Example test:
```csharp
using NUnit.Framework;
using UnityEngine;
using UnityEngine.TestTools;

public class AdditionConceptTests
{
    [Test]
    public void AdditionConcept_ValidatesCorrectSum()
    {
        var concept = ScriptableObject.CreateInstance<AdditionConcept>();
        concept.operand1 = 2;
        concept.operand2 = 4;
        concept.expectedSum = 6;

        Assert.IsTrue(concept.ValidateAnswer(6));
        Assert.IsFalse(concept.ValidateAnswer(5));
    }
}
```

---

## Building the Game

### Build for Desktop

1. **File → Build Settings**
2. Ensure **PC, Mac & Linux Standalone** is selected
3. Click **Add Open Scenes** to include current scene
4. **Target Platform:** Select your OS
5. **Architecture:** x86_64
6. Click **Build**
7. Choose output directory (e.g., `Builds/Windows/` or `Builds/Mac/`)

Builds are gitignored and won't be committed to repository.

### Build Automation (Future)

Automated build pipeline will be set up using Unity Cloud Build or GitHub Actions for continuous integration.

---

## Contributing

This is a personal educational project for Evelyn Villatoro. External contributions are not currently accepted, but the methodology and architecture may serve as a reference for similar educational game projects.

### For AI Development Agents

When working on this project:

1. **Read Context First:**
   - Review `documentation/for_claude/project_context.md`
   - Understand current phase and priorities
   - Check for open questions and blockers

2. **Follow Architecture:**
   - Adhere to established design patterns
   - Maintain separation of concerns
   - Document decisions in context file

3. **Code Quality:**
   - Follow user's style preferences (see CLAUDE.md in home directory)
   - XML documentation for all public members
   - Unit tests for core functionality
   - Clear, self-documenting code

4. **Update Documentation:**
   - Keep PROJECT_REPORT.md synchronized with code
   - Update project_context.md with decisions
   - Maintain development log

---

## Support & Resources

### Learning Unity
- Unity Learn: https://learn.unity.com/
- Unity Documentation: https://docs.unity3d.com/
- Brackeys YouTube Tutorials: https://www.youtube.com/c/Brackeys

### Educational Game Design
- Research papers in `documentation/` references
- NCTM Standards: https://www.nctm.org/Standards-and-Positions/
- Discovery learning resources

### Community
- Unity Forum: https://forum.unity.com/
- Unity Answers: https://answers.unity.com/
- Stack Overflow (Unity tag): https://stackoverflow.com/questions/tagged/unity3d

---

## Roadmap

### Milestone 1: Proof of Concept (Week 4)
- Single playable puzzle
- Core systems functional
- Evelyn can play independently

### Milestone 2: First World Complete (Week 8-10)
- 10 addition levels
- Full UI/UX
- Progress tracking
- Save/load

### Milestone 3: Educational Validation (Week 12)
- User testing complete
- Learning effectiveness demonstrated
- Iterations based on feedback

### Milestone 4: Production Ready (Week 16+)
- Multiple worlds
- Polished art and audio
- Comprehensive testing
- Performance optimized

---

## License

This is a private educational project. All rights reserved by Nelson Villatoro.

The project is not open source but may be referenced for educational purposes.

---

## Acknowledgments

**Created by:** Nelson Villatoro
**For:** Evelyn Villatoro (Age 7)
**With assistance from:** Claude Code (AI Development Assistant)

**Inspiration:**
All parents who want to make learning joyful for their children.

**Educational Philosophy:**
Based on research by Piaget, Bruner, Vygotsky, Skemp, and the NCTM standards.

---

## Contact

**Project Owner:** Nelson Villatoro
**Repository:** https://github.com/ExhumedCode/Mathically
**Issues:** Use GitHub Issues for bug reports and feature requests

---

## Quick Start Summary

```bash
# 1. Clone repository
git clone git@github.com:ExhumedCode/Mathically.git
cd Mathically

# 2. Install Unity 2022 LTS via Unity Hub

# 3. Create Unity 2D project in this directory via Unity Hub

# 4. Open Unity project

# 5. Start developing!
```

**Next Steps After Setup:**
1. Create `develop` branch for integration
2. Begin implementing GameManager (see PROJECT_REPORT.md)
3. Create first puzzle prototype
4. Test with Evelyn!

---

**Let's teach mathematics through discovery and make learning fun!**
