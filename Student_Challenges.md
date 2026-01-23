# AI Samples - Student Challenges

These challenges will help you test and extend your understanding of the Game AI concepts demonstrated in the three sample scenes. Work through them progressively, as later challenges build on earlier ones.

---

## Beginner Challenges

### Challenge 1: Speed Control
**Difficulty:** ⭐
**Scene:** Pathfinding

Modify the AI so it moves slower than the player. Add a public speed variable and apply it to the NavMeshAgent.

**Learning Goal:** Understanding NavMeshAgent properties

---

### Challenge 2: Line of Sight
**Difficulty:** ⭐⭐
**Scene:** Basic_AI_States or OO_AI_States

The AI currently detects the player through walls. Add a raycast check so the AI only chases if it has a clear line of sight to the player.

**Learning Goal:** Physics raycasting and layered detection logic

**Hint:** Use `Physics.Raycast()` in combination with distance checks

---

### Challenge 3: Patrol Points
**Difficulty:** ⭐⭐
**Scene:** Basic_AI_States or OO_AI_States

Instead of random patrol positions, make the AI patrol between a list of predefined waypoints. Create empty GameObjects as waypoints and assign them in the Inspector.

**Learning Goal:** Working with Transform arrays and sequential navigation

---

### Challenge 4: Detection Indicator
**Difficulty:** ⭐
**Scene:** Any

Add a visual indicator showing when the player has been detected. This could be a colored sphere above the AI's head or a UI element that changes color based on the current state.

**Learning Goal:** Connecting AI logic to visual feedback

---

## Intermediate Challenges

### Challenge 5: Flee State
**Difficulty:** ⭐⭐⭐
**Scene:** Basic_AI_States or OO_AI_States

Add a new "Flee" state. When the AI's health drops below 30%, it should run away from the player instead of attacking. You'll need to:
- Add a health variable
- Create the Flee state
- Calculate a flee direction away from the player
- Handle transitions to/from Flee state

**Learning Goal:** Adding new states and inverse pathfinding logic

---

### Challenge 6: Alert System
**Difficulty:** ⭐⭐⭐
**Scene:** Basic_AI_States or OO_AI_States

Create a system where multiple AI agents can alert each other. When one AI spots the player, nearby AIs should also transition to Chase state, even if they haven't seen the player themselves.

**Learning Goal:** Communication between AI agents

**Hint:** Consider using `Physics.OverlapSphere()` to find nearby AIs

---

### Challenge 7: Attack Cooldown
**Difficulty:** ⭐⭐
**Scene:** Basic_AI_States or OO_AI_States

Make attacks happen at intervals rather than continuously. Add a timer so the AI only attacks once every 2 seconds. Display a debug message or visual effect when the actual attack occurs.

**Learning Goal:** Time-based behavior and cooldown systems

---

### Challenge 8: Memory System
**Difficulty:** ⭐⭐⭐
**Scene:** Basic_AI_States or OO_AI_States

Give the AI a "memory" of where it last saw the player. When the player leaves chase range, the AI should investigate the last known position before returning to patrol.

**Learning Goal:** Creating intermediate behaviors and position tracking

---

## Advanced Challenges

### Challenge 9: Noise Detection
**Difficulty:** ⭐⭐⭐⭐
**Scene:** Basic_AI_States or OO_AI_States

Add a "hearing" system where the AI can detect the player's movement even without line of sight. Faster player movement creates more "noise" with a larger detection radius. Add an Investigate state where the AI moves toward suspicious sounds.

**Learning Goal:** Multi-sensory detection systems and signal propagation

---

### Challenge 10: Predictive Interception
**Difficulty:** ⭐⭐⭐⭐
**Scene:** Any

Instead of chasing directly toward the player's current position, calculate an intercept point based on the player's velocity. Make the AI move to where the player will be, not where they are.

**Learning Goal:** Vector math and predictive algorithms

**Hint:** Calculate player velocity using position delta over time

---

### Challenge 11: Dynamic Difficulty
**Difficulty:** ⭐⭐⭐
**Scene:** Basic_AI_States or OO_AI_States

Implement a system that adjusts AI behavior based on player performance. Track how often the player escapes or is caught. Adjust chase range, speed, or reaction time dynamically to balance difficulty.

**Learning Goal:** Adaptive AI and player performance tracking

---

### Challenge 12: Cover System
**Difficulty:** ⭐⭐⭐⭐⭐
**Scene:** OO_AI_States

Add a "Take Cover" state. Create cover objects in your scene (tagged appropriately). When the AI's health is low, it should find the nearest cover point that blocks line of sight from the player and move there.

**Learning Goal:** Spatial reasoning, position evaluation, and tactical AI

**Hint:** Use raycasts from the player toward cover positions to validate cover quality

---

## Open-Ended Challenges

### Challenge 13: State Visualization
**Difficulty:** ⭐⭐

Create a debugging UI that displays:
- Current AI state
- Distance to player
- Last state transition time
- Any other relevant data

This helps visualize what the AI is "thinking" in real-time.

---

### Challenge 14: Your Own State
**Difficulty:** Varies

Design and implement your own unique AI state. Examples:
- **Ambush:** AI hides and waits for player to get close
- **Circle Strafe:** AI maintains constant distance while circling
- **Call for Backup:** AI retreats to a spawn point to trigger reinforcements
- **Confused:** AI lost sight and wanders erratically searching

---

## Extension Ideas

- Add animations that play during different states
- Implement different AI personalities (aggressive, cautious, territorial)
- Create a stealth system where player can avoid detection by moving slowly
- Add terrain preferences (AI prefers high ground or avoids water)
- Implement group behaviors (flanking, formations, coordinated attacks)

---

## Testing Your Work

For each challenge, make sure to test:
1. Does it work in normal conditions?
2. What happens at edge cases? (AI stuck, player very far/close, no valid positions)
3. Does it still work with the original functionality?
4. Can other students understand your code if they read it?

**Remember:** Clean, readable code is more valuable than complex features that only you understand!
