# Unity AI Samples - Teaching Guide

This project demonstrates three progressive approaches to Game AI, from basic pathfinding to advanced state machine patterns. Each scene builds on concepts from the previous one.

---

## Scene 1: Basic Pathfinding

**Script:** [AI_Pathfinding.cs](Assets/_game/Scripts/AI_Pathfinding.cs)
**Scene:** [Pathfinding.unity](Assets/_game/Scenes/Pathfinding.unity)

### What It Does
The AI agent continuously follows the player using Unity's NavMesh system.

### Key Concepts

**NavMeshAgent Component**
- Handles pathfinding and movement automatically
- `SetDestination()` calculates the path to a target position
- `stoppingDistance` defines how close the agent gets before stopping

### Code Breakdown

```csharp
void Update()
{
    if (player != null && agent != null)
    {
        agent.SetDestination(player.position);
    }
}
```

Every frame, the agent updates its destination to the player's current position. The NavMeshAgent handles all pathfinding, obstacle avoidance, and movement.

### Learning Points
- NavMeshAgent basics
- Continuous target tracking
- Minimum setup for AI movement

---

## Scene 2: Enum-Based State Machine

**Script:** [AI_BasicStates.cs](Assets/_game/Scripts/AI_BasicStates.cs)
**Scene:** [Basic_AI_States.unity](Assets/_game/Scenes/Basic_AI_States.unity)

### What It Does
The AI switches between three behaviors based on distance to the player:
- **Patrol:** Wander randomly when player is far away
- **Chase:** Pursue the player when they enter detection range
- **Attack:** Stop and face the player when close enough

### Key Concepts

**Enum State Machine**
```csharp
public enum AIState { Patrol, Chase, Attack }
private AIState currentState = AIState.Patrol;
```

States are represented as enum values. Behavior is controlled by `switch` statements.

**Hysteresis**
```csharp
[SerializeField] private float chaseHysteresis = 2f;
```

Prevents "flickering" between states when the player is right at a threshold boundary. The AI requires the player to move an extra distance before transitioning back.

**NavMesh Sampling**
```csharp
if (NavMesh.SamplePosition(randomDirection, out NavMeshHit hit, patrolRadius, NavMesh.AllAreas))
{
    agent.SetDestination(hit.position);
}
```

Finds the nearest walkable point on the NavMesh to ensure patrol destinations are valid.

### Code Structure

**Separation of Concerns:**
- `UpdateState()` - Checks transition conditions
- `ExecuteState()` - Runs current state behavior
- `TransitionToState()` - Handles state entry/exit logic

**Example Transition Logic:**
```csharp
case AIState.Chase:
    if (distanceToPlayer <= attackRange)
        TransitionToState(AIState.Attack);
    else if (distanceToPlayer > chaseRange + chaseHysteresis)
        TransitionToState(AIState.Patrol);
    break;
```

### Learning Points
- Basic state machine architecture
- Distance-based behavior switching
- Hysteresis to prevent state oscillation
- Random patrol point generation using NavMesh

### Limitations
As states increase, `switch` statements grow unwieldy. Adding new states requires modifying multiple methods. This leads to Scene 3's approach.

---

## Scene 3: Object-Oriented State Machine

**Script:** [AI_OO_States.cs](Assets/_game/Scripts/AI_OO_States.cs)
**Scene:** [OO_AI_States.unity](Assets/_game/Scenes/OO_AI_States.unity)

### What It Does
Functionally identical to Scene 2, but uses an object-oriented pattern where each state is a separate class.

### Key Concepts

**State Base Class**
```csharp
public abstract class AIStateBase
{
    public abstract void Enter();
    public abstract void Execute();
    public abstract void Exit();
    public abstract AIStateBase CheckTransitions(float distanceToPlayer);
}
```

All states inherit from `AIStateBase` and implement these four methods, creating a consistent interface.

**State Encapsulation**
Each state is a self-contained class:
```csharp
public class PatrolState : AIStateBase
{
    public override void Enter() { /* Initialize patrol */ }
    public override void Execute() { /* Wander behavior */ }
    public override void Exit() { /* Cleanup */ }
    public override AIStateBase CheckTransitions(float distance)
    {
        if (distance <= owner.ChaseRange)
            return owner.GetState<ChaseState>();
        return null;
    }
}
```

**State Lifecycle**
```csharp
private void TransitionToState(AIStateBase newState)
{
    currentState?.Exit();   // Cleanup old state
    currentState = newState;
    currentState.Enter();   // Initialize new state
}
```

### Code Architecture

**Main Controller ([AI_OO_States.cs](Assets/_game/Scripts/AI_OO_States.cs:200))**
- Creates state instances once in `Start()`
- Manages current state reference
- Calls `CheckTransitions()` and `Execute()` each frame
- Provides access to configuration values via properties

**Property Exposure:**
```csharp
public float ChaseRange => chaseRange;
```

States access Inspector values through properties rather than directly accessing private fields. This allows states to read values without creating tight coupling.

**Generic State Retrieval:**
```csharp
public T GetState<T>() where T : AIStateBase
{
    if (typeof(T) == typeof(PatrolState)) return patrolState as T;
    // ...
}
```

States request transitions by type rather than holding direct references to other states.

### Learning Points
- Separation of concerns through class-per-state design
- State lifecycle management (Enter/Execute/Exit pattern)
- Reduced coupling between states
- Easier to add new states without modifying existing code

### Advantages Over Scene 2
- **Scalability:** Adding a new state = adding a new class
- **Readability:** Each state's logic is isolated and easier to understand
- **Maintainability:** Changes to one state don't affect others
- **Testability:** Individual states can be tested in isolation

---

## Scene Setup Requirements

All three scenes require:
1. **Player GameObject** with `"Player"` tag
2. **NavMesh** baked on walkable surfaces
3. **AI GameObject** with:
   - NavMeshAgent component
   - One of the three AI scripts attached

### Inspector Configuration

Adjust these values to change AI behavior:

- **Chase Range:** Detection radius for spotting the player
- **Attack Range:** Distance at which AI stops to attack
- **Hysteresis Values:** Buffer zones preventing state flickering
- **Patrol Radius:** How far AI wanders from current position
- **Patrol Wait Time:** Pause duration at each patrol point

### Visualizing Detection Ranges

When an AI GameObject is selected in the Scene view, colored wireframe spheres show:
- **Yellow:** Chase detection range
- **Red:** Attack range
- **Blue:** Patrol radius

---

## Teaching Progression

1. **Start with Scene 1:** Understand NavMeshAgent fundamentals
2. **Move to Scene 2:** Learn state machines and behavior switching
3. **Finish with Scene 3:** See how OOP principles improve state machine design

Each scene demonstrates the same behaviors but with increasing architectural sophistication, showing students how code organization improves as project complexity grows.
