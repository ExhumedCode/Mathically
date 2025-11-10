# MATHICALLY - GAME DESIGN DOCUMENT
**Educational Mathematics Learning Game**
**Design Philosophy:** Discovery Through Play

**Version:** 1.0.0
**Last Updated:** November 9, 2025
**Document Owner:** Nelson Villatoro

---

## Table of Contents

1. [Game Overview](#game-overview)
2. [Core Game Mechanics](#core-game-mechanics)
3. [Puzzle Design Philosophy](#puzzle-design-philosophy)
4. [World & Level Design](#world--level-design)
5. [Player Experience](#player-experience)
6. [Visual & Audio Design](#visual--audio-design)
7. [User Interface Design](#user-interface-design)
8. [Progression & Difficulty](#progression--difficulty)
9. [Specific Puzzle Examples](#specific-puzzle-examples)
10. [Success Metrics](#success-metrics)

---

## 1. Game Overview

### 1.1 High Concept

**One-Sentence Pitch:**
"A puzzle-adventure game where children discover mathematical concepts by manipulating their environment to solve challenges."

**Core Experience:**
Players navigate through colorful, interactive worlds where mathematical relationships are embedded in the environment. Success comes from experimentation, pattern recognition, and the joy of discovery.

### 1.2 Design Pillars

**1. Discovery Over Instruction**
- Players learn by doing, not by reading or listening
- Mathematical concepts emerge naturally from puzzle mechanics
- "Aha!" moments replace explicit teaching

**2. Safe Experimentation**
- No punishment for incorrect attempts
- Infinite time to solve puzzles
- Encouragement to try different approaches

**3. Immediate & Clear Feedback**
- Visual and audio responses to all actions
- Obvious cause-and-effect relationships
- Players always know the current state

**4. Age-Appropriate Challenge**
- Puzzles designed specifically for 7-year-old cognitive abilities
- Gradual difficulty increase
- Success achievable through logical thinking

**5. Intrinsic Motivation**
- Fun first, education second (but integrated)
- Engaging puzzles that happen to teach mathematics
- Curiosity-driven exploration

### 1.3 Target Player Profile

**Primary Player:** Evelyn Villatoro (Age 7)

**Player Characteristics:**
- **Cognitive:** Concrete operational thinking, developing logical reasoning
- **Mathematical:** Beginning addition/subtraction, understanding quantities
- **Gaming:** Familiar with basic controls, enjoys puzzle games
- **Attention:** 5-15 minute play sessions
- **Learning Style:** Visual and kinesthetic learner

**Player Motivations:**
- Solving challenging but fair puzzles
- Discovering how things work
- Sense of accomplishment from progression
- Colorful, engaging environments
- Spending quality time with parent (co-play optional)

---

## 2. Core Game Mechanics

### 2.1 Player Controls

**Movement:**
- **WASD** or **Arrow Keys**: Move character in 4 directions (top-down 2D)
- **Mouse Click**: Move to clicked location (point-and-click alternative)

**Interaction:**
- **Spacebar** or **E**: Interact with highlighted object
- **Mouse Click**: Click on object to interact (alternative)

**Interface:**
- **ESC**: Pause menu
- **R**: Reset current puzzle (after solving at least once)

**Control Philosophy:**
- Simple, single-purpose controls
- No complex combinations required
- Mouse-only play fully supported for accessibility

### 2.2 Interactive Objects

**Activatable Blocks:**
- Step on or click to activate/deactivate
- Display number values clearly
- Change color/visual state when active
- Can be toggled on and off

**Doors & Gates:**
- Block player progress until puzzle solved
- Visual indication of lock status (locked/unlocked)
- Open with satisfying animation when solved

**Symbol Displays:**
- Show mathematical operators (+, -, =, >, <)
- Light up or change color based on game state
- Provide visual feedback for player actions

**Pressure Plates:**
- Activate when player stands on them
- Can trigger multiple effects simultaneously
- Visual indication of active state

**Movable Objects:**
- Can be pushed or pulled by player
- Have numerical values or properties
- Used to solve positioning/counting puzzles

**Number Generators:**
- Display changing numbers
- Stop when player interacts
- Used for selection puzzles

### 2.3 Core Puzzle Mechanics

**Mechanism 1: Activation Counting**
- Players activate objects to reach target quantities
- Visual feedback shows current count
- Win condition: reach specific number

**Mechanism 2: Addition/Subtraction via Combination**
- Select two or more objects
- System combines their values
- Door opens when target sum reached

**Mechanism 3: Pattern Recognition**
- Objects behave according to mathematical rules
- Players discover the pattern through experimentation
- Apply pattern to solve puzzle

**Mechanism 4: Comparison & Ordering**
- Arrange objects by size/value
- Compare quantities
- Greater than/less than concepts

**Mechanism 5: Part-Whole Relationships**
- Decompose numbers into components
- Multiple ways to make the same total
- Discover number bonds (e.g., 6 = 2+4 = 3+3 = 1+5)

---

## 3. Puzzle Design Philosophy

### 3.1 Discovery-Based Design Principles

**Principle 1: Show, Don't Tell**
- No text-based tutorials or instructions
- Puzzle elements are self-explanatory through design
- Visual affordances communicate possible actions

**Principle 2: Scaffolded Complexity**
- First encounter with mechanic is constrained (limited options)
- Subsequent puzzles add complexity gradually
- Each puzzle teaches one new concept or combination

**Principle 3: Multiple Solution Paths**
- Where appropriate, allow different solving strategies
- Encourage creative problem-solving
- Reward both systematic and intuitive approaches

**Principle 4: Eureka Moments**
- Design for insight-based solving
- "Aha!" moment should feel earned but achievable
- Connection between concrete action and abstract concept

**Principle 5: Safe Failure**
- No game-over states
- Incorrect attempts provide information
- Reset functionality always available

### 3.2 Cognitive Load Management

**For 7-Year-Olds:**
- **Working Memory:** Limit active elements to 3-4 at once
- **Visual Clarity:** Large, distinct objects with clear labels
- **Spatial Complexity:** Simple, uncluttered environments
- **Temporal Demands:** No time pressure, pausable at any time

**Design Strategies:**
- Use color coding for different object types
- Consistent visual language across all puzzles
- Minimize distractions in puzzle areas
- Clear visual hierarchy (important elements stand out)

### 3.3 Educational Integration

**Stealth Learning:**
- Mathematics is the means to solve puzzles, not the explicit goal
- Players focus on "opening the door," not "solving 2+4"
- Conceptual understanding emerges from repeated application

**Concrete to Abstract Progression:**
1. **Concrete:** Physical blocks representing numbers
2. **Representational:** Blocks with number labels
3. **Abstract:** Number symbols without physical representation

**Concept Reinforcement:**
- Same concept presented through different puzzle types
- Spaced repetition built into level progression
- Increasing difficulty with same underlying concept

---

## 4. World & Level Design

### 4.1 World Structure

The game is organized into **Worlds**, each teaching a specific mathematical concept through 8-10 levels.

**World 1: Addition Adventure**
- **Concept:** Addition within 20
- **Theme:** Colorful block world
- **Levels:** 10
- **Progression:**
  - Levels 1-3: Adding to 10
  - Levels 4-7: Adding to 20
  - Levels 8-10: Multiple addends (e.g., 2+3+4)

**World 2: Subtraction Quest** (Future)
- **Concept:** Subtraction as "taking away" and inverse of addition
- **Theme:** TBD
- **Levels:** 10

**World 3: Place Value Palace** (Future)
- **Concept:** Tens and ones, two-digit numbers
- **Theme:** TBD
- **Levels:** 10

**World 4: Pattern Park** (Future)
- **Concept:** Even/odd, skip counting, number patterns
- **Theme:** TBD
- **Levels:** 10

### 4.2 Level Design Framework

Each level follows this structure:

**1. Entry:**
- Safe area with no challenges
- Visual preview of puzzle ahead
- Moment to observe before engaging

**2. Puzzle Area:**
- Clearly defined space (visual boundaries)
- All interactive elements visible
- Goal obvious (locked door, blocked path)

**3. Interactive Elements:**
- Positioned for logical exploration flow
- Number of elements appropriate for age
- Visual cues guide attention

**4. Feedback Systems:**
- Immediate response to all actions
- Visual indicators of progress
- Hint system available if stuck

**5. Exit:**
- Satisfying completion animation
- Transition to next level
- Optional reward/encouragement

### 4.3 Level Pacing

**Level Length:** 2-5 minutes per level (target)

**Difficulty Curve:**
```
Difficulty
    │      ╱
    │     ╱
    │    ╱ ╲
    │   ╱   ╲    ╱
    │  ╱     ╲  ╱
    │ ╱       ╲╱
    └─────────────────> Levels
      Tutorial  Challenging  Mastery
```

**Pacing Strategy:**
- Easy introductory level (build confidence)
- Gradual increase in complexity
- Periodic easier levels for variety
- Boss/showcase level at world end

---

## 5. Player Experience

### 5.1 Emotional Journey

**Target Emotional Progression:**

1. **Curiosity:** "What is this? What can I do?"
2. **Exploration:** "Let me try this... and this..."
3. **Confusion:** "Hmm, that didn't work. Why?"
4. **Experimentation:** "What if I try a different combination?"
5. **Pattern Recognition:** "Oh! I see a pattern here..."
6. **Hypothesis:** "I think I need to do X..."
7. **Discovery:** "Aha! That's how it works!"
8. **Success:** "I did it! I solved it!"
9. **Pride:** "I figured that out myself!"

**Design Considerations:**
- Confusion should be brief and engaging, not frustrating
- Discovery moment should feel earned
- Success should be celebrated (but not over-done)

### 5.2 Feedback Systems

**Visual Feedback:**
- Object state changes (color, size, animation)
- Particle effects for important moments
- Progress indicators (e.g., door gradually unlocking)
- Symbol displays lighting up

**Audio Feedback:**
- Satisfying sounds for correct actions
- Neutral sounds for incorrect attempts (not negative)
- Musical cues for puzzle solved
- Ambient sound for atmosphere

**Haptic Feedback (Future):**
- Controller rumble for important events
- Tablet vibration for interactions

### 5.3 Accessibility Considerations

**Visual:**
- Colorblind-friendly palette
- High contrast between elements
- Large, readable text (when used)
- Icons supplementing any text

**Auditory:**
- Visual alternatives to audio cues
- Subtitles/captions for any voice (future)
- Adjustable volume levels

**Motor:**
- Simple controls (no complex combinations)
- Mouse-only play option
- Adjustable control sensitivity (future)
- No time pressure on inputs

**Cognitive:**
- Adjustable hint frequency
- Skip puzzle option (after multiple attempts)
- Clear visual language
- Consistent interface patterns

---

## 6. Visual & Audio Design

### 6.1 Art Style

**Initial Phase: Simple/Placeholder**
- Geometric shapes (squares, circles, triangles)
- Solid colors with clear contrast
- Minimal textures
- Clean, uncluttered aesthetic

**Future Phase: Polished**
- Hand-drawn or 2D illustrated style
- Warm, inviting color palette
- Expressive character animations
- Detailed but not overwhelming environments

**Design Principles:**
- Clarity over detail (functional > decorative)
- Consistent visual language
- Child-friendly aesthetic (bright, welcoming)
- Mathematical elements clearly distinguishable

### 6.2 Color Design

**Functional Color Coding:**
- **Blue:** Interactive elements (can be activated)
- **Green:** Active/correct state
- **Gray:** Inactive/neutral state
- **Yellow:** Important/goal elements (doors, targets)
- **Red:** (Sparingly) Obstacles or reset areas

**Palette Philosophy:**
- Bright but not overwhelming
- High contrast for readability
- Colorblind-safe combinations
- Emotionally positive (warm tones)

### 6.3 Audio Design

**Music:**
- Gentle, non-intrusive background music
- Tempo appropriate for thoughtful problem-solving (not frenetic)
- Different themes for different worlds
- Adaptive music (responds to game state)

**Sound Effects:**
- **Interaction:** Click, pop, tap sounds for object activation
- **Success:** Pleasant chime or musical flourish
- **Progress:** Satisfying mechanical sounds (locks opening, doors sliding)
- **Ambient:** Subtle environmental sounds

**Audio Principles:**
- Never startling or harsh
- Positive reinforcement only (no negative sounds for errors)
- Volume-balanced (SFX don't overwhelm music)
- Loopable without annoyance

---

## 7. User Interface Design

### 7.1 Main Menu

**Elements:**
- **Title:** "Mathically" with cheerful logo
- **Play Button:** Large, central, obvious
- **Level Select:** Access completed levels
- **Settings:** Volume, controls, accessibility
- **Quit:** Exit game
- **(Future) Profile:** Multiple player profiles

**Design:**
- Minimal text, icon-based where possible
- Large buttons (easy to click for children)
- Visual preview of game world in background
- Encouraging but not patronizing tone

### 7.2 In-Game HUD

**Minimal HUD Philosophy:**
- No persistent HUD elements during puzzle solving
- Information presented contextually when needed
- Screen real estate dedicated to puzzle

**Available HUD Elements:**
- **Pause Button:** Top-right corner (☰ icon)
- **Current Level:** Small indicator (1-1, 1-2, etc.)
- **(Optional) Hint Button:** Available after time threshold
- **(Future) Progress Bar:** Shows mastery of current concept

### 7.3 Pause Menu

**Elements:**
- **Resume:** Return to game
- **Restart Level:** Reset current puzzle
- **Main Menu:** Return to main menu (with confirmation)
- **Settings:** Adjust volume, accessibility options

**Design:**
- Simple, clear hierarchy
- Easy to resume (most common action)
- Confirmation for destructive actions

### 7.4 Level Complete Screen

**Elements:**
- **Celebration Visual:** Stars, confetti, or character animation
- **Encouraging Message:** "Great job!" "Well done!" (randomized)
- **Next Level Button:** Continue progression
- **Replay Button:** Try puzzle again
- **(Future) Performance Feedback:** Time, attempts (non-judgmental)

**Design:**
- Celebratory but quick (respect player's time)
- Easy to continue to next level
- Positive reinforcement

---

## 8. Progression & Difficulty

### 8.1 Difficulty Progression

**Within a Level:**
- Starts simple (constrained options)
- Player explores mechanics
- Complexity emerges naturally
- Solution requires applying learned concept

**Within a World:**
- Level 1: Tutorial (very easy, introduces mechanic)
- Levels 2-4: Core concept with variation
- Levels 5-7: Increased complexity (more objects, larger numbers)
- Levels 8-9: Challenging applications
- Level 10: Mastery showcase (combines all world concepts)

**Across Worlds:**
- Later worlds assume mastery of earlier concepts
- Puzzles combine concepts from multiple worlds
- Mathematical difficulty increases appropriately

### 8.2 Adaptive Difficulty (Future)

**Tracking:**
- Time to solve each puzzle
- Number of attempts before success
- Hint usage frequency
- Error patterns (concept vs. execution errors)

**Adaptation:**
- Recommend easier levels if struggling
- Skip to harder levels if breezing through
- Adjust hint availability
- Suggest concept review activities

### 8.3 Unlocking & Gating

**Linear Progression (Phase 1):**
- Complete level N to unlock level N+1
- All levels in a world must be completed sequentially
- Worlds unlock in order

**Flexible Progression (Future):**
- Allow skipping after multiple failed attempts
- Unlock next world after completing 80% of current world
- Optional challenge levels for mastery

---

## 9. Specific Puzzle Examples

### 9.1 World 1, Level 1: "The Locked Door"

**Educational Goal:** Introduce addition concept (2 + 4 = 6)

**Puzzle Description:**
- Room with locked door blocking exit
- Six floor blocks on ground, numbered 1-6
- Symbol display above door shows '+'
- Symbol lights up when even number of blocks activated

**Solution Path:**
1. Player explores room, tries to open door (locked)
2. Steps on various blocks, notices numbers
3. Observes symbol lights up with 2, 4, or 6 blocks active
4. Experiments with different combinations
5. Discovers that blocks 2 and 4 (sum = 6) open door
6. **Learning:** Combining specific quantities reaches target

**Difficulty:** Very Easy (Tutorial)
**Estimated Time:** 2-3 minutes

### 9.2 World 1, Level 2: "Three Paths"

**Educational Goal:** Addition with different combinations (3 + 2 = 5, 4 + 1 = 5)

**Puzzle Description:**
- Room with three doors, only one opens
- Five blocks numbered 1-5
- Each door has a number above it (5, 7, 9)
- Activating blocks matching a door's number opens it

**Solution Path:**
1. Player sees three possible exits
2. Experiments with block combinations
3. Discovers 3+2=5 or 4+1=5 opens first door
4. **Learning:** Multiple combinations can create same sum

**Difficulty:** Easy
**Estimated Time:** 3-4 minutes

### 9.3 World 1, Level 5: "The Number Bridge"

**Educational Goal:** Addition within 20, multiple addends

**Puzzle Description:**
- Player must cross a gap using number blocks
- Blocks have values 2, 3, 5, 7
- Bridge sections require specific sums (10, 12, 15)
- Must select blocks that sum to each section's requirement

**Solution Path:**
1. Player sees bridge with missing sections
2. Each section displays required sum
3. Must place correct block combinations
4. Multiple blocks can be combined (2+3+5=10)
5. **Learning:** Adding multiple numbers, planning sequence

**Difficulty:** Medium
**Estimated Time:** 5-7 minutes

### 9.4 World 1, Level 10: "The Grand Hall" (Boss Puzzle)

**Educational Goal:** Mastery of addition within 20

**Puzzle Description:**
- Large room with multiple locked doors
- Number blocks scattered throughout
- Each door requires specific sum
- Must solve multiple addition problems in sequence
- Final door requires combining insights from previous solutions

**Solution Path:**
1. Player sees complex, multi-stage puzzle
2. Applies all techniques from World 1
3. Solves each door in logical sequence
4. Final door combines multiple concepts
5. **Learning:** Confident application of addition skills

**Difficulty:** Challenging
**Estimated Time:** 8-12 minutes

---

## 10. Success Metrics

### 10.1 Educational Success

**Primary Metric:**
- Player demonstrates understanding of mathematical concepts through gameplay
- Can solve novel puzzles using learned concepts
- Shows enthusiasm for playing and learning

**Observable Behaviors:**
- Decreasing time to solve similar puzzles (skill acquisition)
- Reduced hint usage over time (independence)
- Willingness to replay levels (engagement)
- Verbal explanations of strategies (understanding)

### 10.2 Game Design Success

**Engagement:**
- Completion rate of started levels
- Voluntary replay of levels
- Session length and frequency
- Player requests to play more

**Usability:**
- Can navigate interface without assistance
- Understands controls within first level
- Rarely uses help/hint systems inappropriately

**Difficulty Balance:**
- Levels completed in target time ranges
- Low frustration abandonment rate
- Progressive increase in completion time matching difficulty curve

### 10.3 Technical Success

**Performance:**
- Maintains 60 FPS on target hardware
- Load times under 3 seconds
- No crashes or game-breaking bugs

**Quality:**
- Zero mathematical errors in content
- Consistent visual and audio quality
- Responsive controls (< 50ms input lag)

---

## Conclusion

Mathically's game design centers on the belief that mathematics is best learned through discovery and play. Every puzzle is carefully crafted to embed mathematical concepts in engaging challenges, where success comes from understanding rather than memorization.

The design prioritizes:
1. **Player agency** - freedom to explore and experiment
2. **Clear feedback** - always knowing cause and effect
3. **Achievable challenge** - difficult but fair puzzles
4. **Intrinsic motivation** - fun drives engagement, learning follows

As development progresses, this document will be updated with playtesting insights, refined mechanics, and expanded world designs.

---

**Next Steps:**
1. Create first puzzle prototype (Locked Door)
2. User test with Evelyn
3. Iterate based on observed play patterns
4. Expand to full World 1 (10 levels)
5. Validate educational effectiveness
6. Plan World 2 based on learnings

---

*This Game Design Document is a living document and will evolve throughout development based on playtesting, user feedback, and iterative design improvements.*
