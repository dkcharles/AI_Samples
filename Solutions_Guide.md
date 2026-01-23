# AI Samples - Instructor Solutions Guide

This document provides detailed guidance on how to approach each student challenge. Use this to help students who are stuck or to verify solutions.

---

## Beginner Challenges

### Challenge 1: Speed Control

**Approach:**
Add a serialized field for speed and apply it to the NavMeshAgent in `Start()`.

**Implementation (AI_Pathfinding.cs):**
```csharp
[SerializeField] private float moveSpeed = 3.5f;

void Start()
{
    agent = GetComponent<NavMeshAgent>();
    agent.speed = moveSpeed;  // Apply the speed
    agent.stoppingDistance = stoppingDistance;
    // ... rest of Start()
}
```

**Testing:**
Set speed lower than player movement speed (typically around 3-4) and verify AI cannot catch a fleeing player.

**Common Mistakes:**
- Students set speed in Update() instead of Start(), causing unnecessary reassignment
- Forgetting that speed and acceleration both affect movement feel

---

### Challenge 2: Line of Sight

**Approach:**
Add a raycast check that tests for obstacles between AI and player before allowing chase behavior.

**Implementation (AI_BasicStates.cs):**
```csharp
[Header("Detection")]
[SerializeField] private LayerMask visionBlockingLayers;  // Assign in Inspector

private bool HasLineOfSight()
{
    if (player == null) return false;

    Vector3 directionToPlayer = player.position - transform.position;
    float distanceToPlayer = directionToPlayer.magnitude;

    // Raycast from AI toward player
    if (Physics.Raycast(transform.position, directionToPlayer.normalized,
        out RaycastHit hit, distanceToPlayer, visionBlockingLayers))
    {
        // Something is blocking the view
        return false;
    }

    return true;  // Clear line of sight
}

private void UpdateState(float distanceToPlayer)
{
    switch (currentState)
    {
        case AIState.Patrol:
            // Only chase if both in range AND visible
            if (distanceToPlayer <= chaseRange && HasLineOfSight())
                TransitionToState(AIState.Chase);
            break;

        case AIState.Chase:
            // Lose track if line of sight is lost for too long
            if (!HasLineOfSight())
            {
                // Optional: add a timer here before giving up
                TransitionToState(AIState.Patrol);
            }
            else if (distanceToPlayer <= attackRange)
                TransitionToState(AIState.Attack);
            else if (distanceToPlayer > chaseRange + chaseHysteresis)
                TransitionToState(AIState.Patrol);
            break;
        // ... rest of states
    }
}
```

**For OO_AI_States:**
Add `HasLineOfSight()` method to `AI_OO_States` and pass result to `CheckTransitions()`:
```csharp
// In AI_OO_States
public bool HasLineOfSight() { /* same implementation */ }

// In Update()
AIStateBase newState = currentState.CheckTransitions(distanceToPlayer, HasLineOfSight());

// Modify state CheckTransitions signatures
public abstract AIStateBase CheckTransitions(float distanceToPlayer, bool hasLOS);
```

**Visual Debug:**
```csharp
void OnDrawGizmos()
{
    if (player != null)
    {
        Gizmos.color = HasLineOfSight() ? Color.green : Color.red;
        Gizmos.DrawLine(transform.position, player.position);
    }
}
```

**Common Mistakes:**
- Raycasting from ground level (use `transform.position + Vector3.up` for eye height)
- Not setting up LayerMask correctly in Inspector
- Forgetting to add colliders to walls

---

### Challenge 3: Patrol Points

**Approach:**
Replace random patrol with sequential waypoint navigation using a Transform array.

**Implementation (AI_BasicStates.cs):**
```csharp
[Header("Patrol Settings")]
[SerializeField] private Transform[] patrolPoints;  // Assign in Inspector
[SerializeField] private float patrolWaitTime = 2f;
[SerializeField] private bool loopPatrol = true;  // Return to start or ping-pong

private int currentPatrolIndex = 0;

private void SetNewPatrolTarget()
{
    if (patrolPoints == null || patrolPoints.Length == 0)
    {
        Debug.LogWarning("No patrol points assigned!");
        return;
    }

    patrolTimer = 0f;
    agent.stoppingDistance = 0.5f;
    agent.SetDestination(patrolPoints[currentPatrolIndex].position);

    // Move to next point
    currentPatrolIndex++;

    if (currentPatrolIndex >= patrolPoints.Length)
    {
        if (loopPatrol)
            currentPatrolIndex = 0;  // Loop back to start
        else
            currentPatrolIndex = patrolPoints.Length - 1;  // Stay at last
    }
}
```

**Enhanced Version (Ping-Pong Pattern):**
```csharp
private int currentPatrolIndex = 0;
private int patrolDirection = 1;  // 1 = forward, -1 = backward

private void SetNewPatrolTarget()
{
    if (patrolPoints == null || patrolPoints.Length == 0) return;

    patrolTimer = 0f;
    agent.SetDestination(patrolPoints[currentPatrolIndex].position);

    currentPatrolIndex += patrolDirection;

    // Reverse direction at ends
    if (currentPatrolIndex >= patrolPoints.Length)
    {
        currentPatrolIndex = patrolPoints.Length - 2;
        patrolDirection = -1;
    }
    else if (currentPatrolIndex < 0)
    {
        currentPatrolIndex = 1;
        patrolDirection = 1;
    }
}
```

**Setup Instructions:**
1. Create empty GameObjects named "PatrolPoint_01", "PatrolPoint_02", etc.
2. Position them in the scene on the NavMesh
3. Assign to the array in Inspector

**Common Mistakes:**
- Not checking for null/empty array
- Index out of bounds errors when wrapping
- Placing patrol points off the NavMesh

---

### Challenge 4: Detection Indicator

**Approach:**
Create a visual element that changes based on AI state using a simple colored object or UI element.

**Implementation Option 1 - 3D Sphere (AI_BasicStates.cs):**
```csharp
[Header("Visual Feedback")]
[SerializeField] private GameObject detectionIndicator;  // Assign a sphere in Inspector
[SerializeField] private Color patrolColor = Color.green;
[SerializeField] private Color chaseColor = Color.yellow;
[SerializeField] private Color attackColor = Color.red;

void Start()
{
    // ... existing code ...

    // Create indicator if not assigned
    if (detectionIndicator == null)
    {
        detectionIndicator = GameObject.CreatePrimitive(PrimitiveType.Sphere);
        detectionIndicator.transform.SetParent(transform);
        detectionIndicator.transform.localPosition = Vector3.up * 2f;
        detectionIndicator.transform.localScale = Vector3.one * 0.3f;
        Destroy(detectionIndicator.GetComponent<Collider>());  // Remove collider
    }
}

private void TransitionToState(AIState newState)
{
    // ... existing transition code ...

    // Update indicator color
    if (detectionIndicator != null)
    {
        Renderer renderer = detectionIndicator.GetComponent<Renderer>();
        switch (newState)
        {
            case AIState.Patrol:
                renderer.material.color = patrolColor;
                break;
            case AIState.Chase:
                renderer.material.color = chaseColor;
                break;
            case AIState.Attack:
                renderer.material.color = attackColor;
                break;
        }
    }
}
```

**Implementation Option 2 - UI Canvas (More Advanced):**
```csharp
using UnityEngine.UI;

[SerializeField] private Image stateIndicatorUI;  // Assign UI Image in Inspector

private void TransitionToState(AIState newState)
{
    // ... existing code ...

    if (stateIndicatorUI != null)
    {
        stateIndicatorUI.color = newState switch
        {
            AIState.Patrol => patrolColor,
            AIState.Chase => chaseColor,
            AIState.Attack => attackColor,
            _ => Color.white
        };
    }
}
```

**For OO_AI_States:**
Add the indicator update to the `TransitionToState()` method in the main controller.

**Common Mistakes:**
- Forgetting to remove collider from indicator (causes physics issues)
- Not parenting indicator to AI (it stays at origin)
- Accessing renderer every frame instead of caching

---

## Intermediate Challenges

### Challenge 5: Flee State

**Approach:**
Add health tracking, a new Flee state, and logic to run away from the player.

**Implementation (AI_BasicStates.cs):**

```csharp
public enum AIState { Patrol, Chase, Attack, Flee }

[Header("Health")]
[SerializeField] private float maxHealth = 100f;
[SerializeField] private float fleeHealthThreshold = 30f;
private float currentHealth;

[Header("Flee Settings")]
[SerializeField] private float fleeDistance = 15f;  // How far to run

void Start()
{
    // ... existing code ...
    currentHealth = maxHealth;
}

private void UpdateState(float distanceToPlayer)
{
    // Check flee condition first (highest priority)
    if (currentHealth <= fleeHealthThreshold && currentState != AIState.Flee)
    {
        TransitionToState(AIState.Flee);
        return;
    }

    switch (currentState)
    {
        // ... existing cases ...

        case AIState.Flee:
            // Return to patrol if health restored or far enough away
            if (currentHealth > fleeHealthThreshold || distanceToPlayer > chaseRange + 5f)
            {
                TransitionToState(AIState.Patrol);
            }
            break;
    }
}

private void ExecuteState()
{
    switch (currentState)
    {
        // ... existing cases ...

        case AIState.Flee:
            Flee();
            break;
    }
}

private void Flee()
{
    if (player == null) return;

    // Calculate direction away from player
    Vector3 directionAwayFromPlayer = transform.position - player.position;
    directionAwayFromPlayer.y = 0;  // Keep on same height
    directionAwayFromPlayer.Normalize();

    // Set destination away from player
    Vector3 fleeTarget = transform.position + directionAwayFromPlayer * fleeDistance;

    // Find valid position on NavMesh
    if (NavMesh.SamplePosition(fleeTarget, out NavMeshHit hit, fleeDistance, NavMesh.AllAreas))
    {
        agent.SetDestination(hit.position);
    }
}

private void TransitionToState(AIState newState)
{
    if (currentState == newState) return;

    Debug.Log($"AI State: {currentState} -> {newState}");
    currentState = newState;

    switch (newState)
    {
        // ... existing cases ...

        case AIState.Flee:
            agent.isStopped = false;
            agent.speed *= 1.2f;  // Optional: flee faster
            agent.stoppingDistance = 1f;
            break;
    }
}

// Public method to take damage (call from other scripts)
public void TakeDamage(float damage)
{
    currentHealth -= damage;
    currentHealth = Mathf.Max(0, currentHealth);
    Debug.Log($"AI Health: {currentHealth}/{maxHealth}");
}
```

**For OO_AI_States:**
```csharp
// New FleeState class
public class FleeState : AIStateBase
{
    private float fleeDistance = 15f;

    public FleeState(AI_OO_States owner, NavMeshAgent agent, Transform player)
        : base(owner, agent, player) { }

    public override void Enter()
    {
        Debug.Log("Entering Flee State");
        agent.isStopped = false;
        agent.speed *= 1.2f;
    }

    public override void Execute()
    {
        if (player == null) return;

        Vector3 directionAway = (owner.transform.position - player.position).normalized;
        Vector3 fleeTarget = owner.transform.position + directionAway * fleeDistance;

        if (NavMesh.SamplePosition(fleeTarget, out NavMeshHit hit, fleeDistance, NavMesh.AllAreas))
        {
            agent.SetDestination(hit.position);
        }
    }

    public override void Exit()
    {
        agent.speed /= 1.2f;  // Reset speed
    }

    public override AIStateBase CheckTransitions(float distanceToPlayer)
    {
        if (owner.CurrentHealth > owner.FleeHealthThreshold)
            return owner.GetState<PatrolState>();
        return null;
    }
}

// In AI_OO_States main controller
[Header("Health")]
[SerializeField] private float maxHealth = 100f;
[SerializeField] private float fleeHealthThreshold = 30f;
private float currentHealth;

public float CurrentHealth => currentHealth;
public float FleeHealthThreshold => fleeHealthThreshold;

private FleeState fleeState;

void Start()
{
    // ... existing code ...
    currentHealth = maxHealth;
    fleeState = new FleeState(this, agent, player);
}

void Update()
{
    // ... existing code ...

    // Check flee condition globally (overrides other transitions)
    if (currentHealth <= fleeHealthThreshold && !(currentState is FleeState))
    {
        TransitionToState(fleeState);
        return;
    }

    // ... rest of Update
}
```

**Testing:**
Create a simple damage trigger or UI button:
```csharp
void OnGUI()
{
    if (GUI.Button(new Rect(10, 10, 150, 30), "Damage AI (20)"))
    {
        TakeDamage(20);
    }
}
```

**Common Mistakes:**
- Flee direction not normalized (causes variable flee distances)
- Not checking NavMesh validity (AI tries to flee off-mesh)
- Forgetting to reset speed modifier in Exit()
- Flee threshold too high (AI always fleeing)

---

### Challenge 6: Alert System

**Approach:**
Use Physics.OverlapSphere to find nearby AIs and notify them when one spots the player.

**Implementation (AI_BasicStates.cs):**

```csharp
[Header("Alert System")]
[SerializeField] private float alertRadius = 20f;
[SerializeField] private LayerMask aiLayer;  // Set to AI layer in Inspector
private bool isAlerted = false;

private void UpdateState(float distanceToPlayer)
{
    switch (currentState)
    {
        case AIState.Patrol:
            // Direct detection
            if (distanceToPlayer <= chaseRange)
            {
                TransitionToState(AIState.Chase);
                AlertNearbyAIs();  // Tell others about the player
            }
            // Alerted by another AI
            else if (isAlerted)
            {
                TransitionToState(AIState.Chase);
                isAlerted = false;  // Clear alert flag
            }
            break;
        // ... rest of states
    }
}

private void AlertNearbyAIs()
{
    Collider[] nearbyAIs = Physics.OverlapSphere(transform.position, alertRadius, aiLayer);

    foreach (Collider col in nearbyAIs)
    {
        if (col.gameObject == gameObject) continue;  // Skip self

        AI_BasicStates otherAI = col.GetComponent<AI_BasicStates>();
        if (otherAI != null)
        {
            otherAI.ReceiveAlert(player.position);
        }
    }

    Debug.Log($"Alerted {nearbyAIs.Length - 1} nearby AIs");
}

public void ReceiveAlert(Vector3 playerPosition)
{
    // Only respond if currently patrolling
    if (currentState == AIState.Patrol)
    {
        isAlerted = true;
        Debug.Log($"{gameObject.name} received alert!");

        // Optional: set destination to reported player position
        agent.SetDestination(playerPosition);
    }
}

private void OnDrawGizmosSelected()
{
    // ... existing gizmos ...

    // Show alert radius
    Gizmos.color = Color.cyan;
    Gizmos.DrawWireSphere(transform.position, alertRadius);
}
```

**Enhanced Version - Alert Cooldown:**
```csharp
private float lastAlertTime = -999f;
[SerializeField] private float alertCooldown = 5f;

private void AlertNearbyAIs()
{
    // Prevent spam alerts
    if (Time.time - lastAlertTime < alertCooldown) return;

    lastAlertTime = Time.time;
    // ... rest of alert code
}
```

**For OO_AI_States:**
Add `ReceiveAlert()` method to main controller and check `isAlerted` flag in `PatrolState.CheckTransitions()`.

**Setup:**
1. Create a new layer called "AI"
2. Assign all AI GameObjects to this layer
3. Set the aiLayer field in Inspector to only include AI layer

**Common Mistakes:**
- Not excluding self from overlap results
- Alerting AIs that are already chasing
- No cooldown on alerts (spam)
- Wrong layer mask configuration

---

### Challenge 7: Attack Cooldown

**Approach:**
Add a timer that tracks when the last attack occurred and only attack when cooldown expires.

**Implementation (AI_BasicStates.cs):**

```csharp
[Header("Attack Settings")]
[SerializeField] private float attackCooldown = 2f;
private float lastAttackTime = -999f;  // Initialize to allow immediate first attack

private void Attack()
{
    if (player == null) return;

    // Always face the player
    transform.LookAt(new Vector3(player.position.x, transform.position.y, player.position.z));

    // Check if cooldown has elapsed
    if (Time.time >= lastAttackTime + attackCooldown)
    {
        PerformAttack();
        lastAttackTime = Time.time;
    }
}

private void PerformAttack()
{
    Debug.Log($"ATTACK! Time: {Time.time}");

    // Visual feedback (optional)
    Debug.DrawRay(transform.position, transform.forward * 2f, Color.red, 0.5f);

    // Here you would:
    // - Play attack animation
    // - Apply damage to player
    // - Spawn attack VFX
}
```

**Enhanced Version - Visual Cooldown Indicator:**
```csharp
[SerializeField] private GameObject attackIndicator;  // A simple sphere or particle

private void Attack()
{
    if (player == null) return;

    transform.LookAt(new Vector3(player.position.x, transform.position.y, player.position.z));

    float cooldownProgress = (Time.time - lastAttackTime) / attackCooldown;

    // Visual feedback of cooldown state
    if (attackIndicator != null)
    {
        Renderer renderer = attackIndicator.GetComponent<Renderer>();
        renderer.material.color = cooldownProgress >= 1f ? Color.red : Color.gray;
    }

    if (cooldownProgress >= 1f)
    {
        PerformAttack();
        lastAttackTime = Time.time;
    }
}
```

**For OO_AI_States:**
```csharp
public class AttackState : AIStateBase
{
    private float attackCooldown = 2f;
    private float lastAttackTime = -999f;

    public override void Execute()
    {
        if (player == null) return;

        Vector3 lookPos = new Vector3(player.position.x, owner.transform.position.y, player.position.z);
        owner.transform.LookAt(lookPos);

        if (Time.time >= lastAttackTime + attackCooldown)
        {
            Debug.Log($"ATTACK! Time: {Time.time}");
            lastAttackTime = Time.time;

            // Trigger attack logic here
        }
    }
}
```

**Advanced - UI Cooldown Display:**
```csharp
using UnityEngine.UI;

[SerializeField] private Image cooldownUI;  // UI Image with fillAmount

void Update()
{
    // ... existing code ...

    // Update cooldown UI
    if (cooldownUI != null && currentState == AIState.Attack)
    {
        float cooldownProgress = Mathf.Clamp01((Time.time - lastAttackTime) / attackCooldown);
        cooldownUI.fillAmount = cooldownProgress;
    }
}
```

**Common Mistakes:**
- Using `Time.deltaTime` instead of `Time.time` for cooldown tracking
- Not initializing `lastAttackTime` (causes no attack on first attempt)
- Forgetting cooldown resets when leaving/re-entering Attack state

---

### Challenge 8: Memory System

**Approach:**
Store the last known player position and investigate it before returning to patrol.

**Implementation (AI_BasicStates.cs):**

```csharp
public enum AIState { Patrol, Chase, Attack, Investigate }

[Header("Memory System")]
[SerializeField] private float investigateWaitTime = 3f;  // Time to search last known position
private Vector3 lastKnownPlayerPosition;
private bool hasLastKnownPosition = false;
private float investigateTimer = 0f;

private void UpdateState(float distanceToPlayer)
{
    switch (currentState)
    {
        // ... existing cases ...

        case AIState.Chase:
            if (distanceToPlayer <= attackRange)
            {
                TransitionToState(AIState.Attack);
            }
            else if (distanceToPlayer > chaseRange + chaseHysteresis)
            {
                // Store last position before losing track
                lastKnownPlayerPosition = player.position;
                hasLastKnownPosition = true;
                TransitionToState(AIState.Investigate);
            }
            break;

        case AIState.Investigate:
            // Found player again
            if (distanceToPlayer <= chaseRange)
            {
                TransitionToState(AIState.Chase);
            }
            // Finished investigating, no player found
            else if (investigateTimer >= investigateWaitTime)
            {
                hasLastKnownPosition = false;
                TransitionToState(AIState.Patrol);
            }
            break;
    }
}

private void ExecuteState()
{
    switch (currentState)
    {
        // ... existing cases ...

        case AIState.Investigate:
            Investigate();
            break;
    }
}

private void Investigate()
{
    // Move to last known position
    if (hasLastKnownPosition)
    {
        agent.SetDestination(lastKnownPlayerPosition);

        // Check if we've reached the investigation point
        if (!agent.pathPending && agent.remainingDistance <= agent.stoppingDistance)
        {
            investigateTimer += Time.deltaTime;

            // Optional: Look around while investigating
            transform.Rotate(Vector3.up, 30f * Time.deltaTime);
        }
    }
}

private void TransitionToState(AIState newState)
{
    if (currentState == newState) return;

    Debug.Log($"AI State: {currentState} -> {newState}");
    currentState = newState;

    switch (newState)
    {
        // ... existing cases ...

        case AIState.Investigate:
            agent.isStopped = false;
            agent.stoppingDistance = 2f;
            investigateTimer = 0f;
            break;
    }
}

// Visualize last known position in Scene view
private void OnDrawGizmos()
{
    if (hasLastKnownPosition)
    {
        Gizmos.color = Color.magenta;
        Gizmos.DrawWireSphere(lastKnownPlayerPosition, 1f);
        Gizmos.DrawLine(transform.position, lastKnownPlayerPosition);
    }
}
```

**For OO_AI_States:**
```csharp
public class InvestigateState : AIStateBase
{
    private Vector3 investigatePosition;
    private float investigateTimer = 0f;
    private float investigateWaitTime = 3f;

    public InvestigateState(AI_OO_States owner, NavMeshAgent agent, Transform player, Vector3 position)
        : base(owner, agent, player)
    {
        investigatePosition = position;
    }

    public void SetInvestigatePosition(Vector3 position)
    {
        investigatePosition = position;
    }

    public override void Enter()
    {
        Debug.Log($"Investigating position: {investigatePosition}");
        agent.isStopped = false;
        agent.stoppingDistance = 2f;
        agent.SetDestination(investigatePosition);
        investigateTimer = 0f;
    }

    public override void Execute()
    {
        if (!agent.pathPending && agent.remainingDistance <= agent.stoppingDistance)
        {
            investigateTimer += Time.deltaTime;

            // Look around
            owner.transform.Rotate(Vector3.up, 30f * Time.deltaTime);
        }
    }

    public override void Exit()
    {
        investigateTimer = 0f;
    }

    public override AIStateBase CheckTransitions(float distanceToPlayer)
    {
        // Re-spotted player
        if (distanceToPlayer <= owner.ChaseRange)
            return owner.GetState<ChaseState>();

        // Finished investigating
        if (investigateTimer >= investigateWaitTime)
            return owner.GetState<PatrolState>();

        return null;
    }
}

// In ChaseState.CheckTransitions()
if (distanceToPlayer > owner.ChaseRange + owner.ChaseHysteresis)
{
    InvestigateState investigateState = owner.GetState<InvestigateState>();
    investigateState.SetInvestigatePosition(player.position);
    return investigateState;
}
```

**Enhanced Version - Multiple Memory Points:**
```csharp
private Queue<Vector3> memoryPoints = new Queue<Vector3>();
[SerializeField] private int maxMemoryPoints = 3;

// In Chase state, periodically store positions
private float memoryUpdateTimer = 0f;

void Update()
{
    if (currentState == AIState.Chase)
    {
        memoryUpdateTimer += Time.deltaTime;
        if (memoryUpdateTimer >= 1f)  // Store position every second
        {
            StoreMemoryPoint(player.position);
            memoryUpdateTimer = 0f;
        }
    }
}

private void StoreMemoryPoint(Vector3 position)
{
    memoryPoints.Enqueue(position);
    if (memoryPoints.Count > maxMemoryPoints)
        memoryPoints.Dequeue();
}

// Investigate each stored position in sequence
```

**Common Mistakes:**
- Not resetting investigate timer
- Storing position before player is out of range
- No stopping condition for investigate state

---

## Advanced Challenges

### Challenge 9: Noise Detection

**Approach:**
Track player velocity and create a detection radius based on movement speed. Add an Investigate state for suspicious sounds.

**Implementation:**

```csharp
public enum AIState { Patrol, Chase, Attack, Investigate }

[Header("Sound Detection")]
[SerializeField] private float baseHearingRange = 8f;
[SerializeField] private float maxHearingRange = 20f;
[SerializeField] private float soundMultiplier = 2f;  // How much speed affects noise

private Vector3 lastPlayerPosition;
private float playerSpeed;

void Update()
{
    if (agent == null) return;

    // Calculate player velocity
    if (player != null)
    {
        playerSpeed = (player.position - lastPlayerPosition).magnitude / Time.deltaTime;
        lastPlayerPosition = player.position;
    }

    float distanceToPlayer = player != null
        ? Vector3.Distance(transform.position, player.position)
        : float.MaxValue;

    // Calculate noise-based hearing range
    float currentHearingRange = Mathf.Clamp(
        baseHearingRange + (playerSpeed * soundMultiplier),
        baseHearingRange,
        maxHearingRange
    );

    UpdateState(distanceToPlayer, currentHearingRange);
    ExecuteState();
}

private void UpdateState(float distanceToPlayer, float hearingRange)
{
    switch (currentState)
    {
        case AIState.Patrol:
            // Visual detection (requires line of sight)
            if (distanceToPlayer <= chaseRange && HasLineOfSight())
            {
                TransitionToState(AIState.Chase);
            }
            // Sound detection (doesn't require line of sight)
            else if (distanceToPlayer <= hearingRange)
            {
                Debug.Log($"Heard something! Player speed: {playerSpeed:F2}");
                TransitionToState(AIState.Investigate);
            }
            break;

        case AIState.Investigate:
            // Spotted player while investigating sound
            if (distanceToPlayer <= chaseRange && HasLineOfSight())
            {
                TransitionToState(AIState.Chase);
            }
            // Finished investigating
            else if (investigateTimer >= investigateWaitTime)
            {
                TransitionToState(AIState.Patrol);
            }
            break;

        // ... other states
    }
}

private bool HasLineOfSight()
{
    if (player == null) return false;

    Vector3 directionToPlayer = player.position - transform.position;

    if (Physics.Raycast(transform.position + Vector3.up, directionToPlayer.normalized,
        out RaycastHit hit, directionToPlayer.magnitude))
    {
        return hit.transform == player;
    }

    return true;
}

private void Investigate()
{
    if (player == null) return;

    // Move toward sound source
    agent.SetDestination(player.position);

    if (!agent.pathPending && agent.remainingDistance <= agent.stoppingDistance)
    {
        investigateTimer += Time.deltaTime;

        // Look around
        transform.Rotate(Vector3.up, 45f * Time.deltaTime);
    }
}

// Visualize hearing range
private void OnDrawGizmos()
{
    if (player != null)
    {
        float currentHearingRange = Mathf.Clamp(
            baseHearingRange + (playerSpeed * soundMultiplier),
            baseHearingRange,
            maxHearingRange
        );

        Gizmos.color = new Color(1f, 1f, 0f, 0.3f);
        Gizmos.DrawWireSphere(transform.position, currentHearingRange);

        // Show noise level
        Gizmos.color = Color.white;
        Vector3 labelPos = transform.position + Vector3.up * 3f;
        // Note: Can't draw text in Gizmos, use Debug.Log or custom editor
    }
}
```

**Enhanced Version - Noise Propagation:**
```csharp
// Create a NoiseEvent class
public class NoiseEvent
{
    public Vector3 position;
    public float intensity;
    public float timestamp;

    public NoiseEvent(Vector3 pos, float loud, float time)
    {
        position = pos;
        intensity = loud;
        timestamp = time;
    }
}

// Noise manager (attach to a manager object)
public class NoiseManager : MonoBehaviour
{
    private static List<NoiseEvent> activeNoises = new List<NoiseEvent>();
    [SerializeField] private float noiseDuration = 2f;

    public static void CreateNoise(Vector3 position, float intensity)
    {
        activeNoises.Add(new NoiseEvent(position, intensity, Time.time));
        Debug.Log($"Noise created at {position} with intensity {intensity}");
    }

    public static NoiseEvent GetNearestNoise(Vector3 listener, float maxRange)
    {
        NoiseEvent nearest = null;
        float nearestDist = maxRange;

        foreach (NoiseEvent noise in activeNoises)
        {
            float dist = Vector3.Distance(listener, noise.position);
            if (dist < nearestDist)
            {
                nearestDist = dist;
                nearest = noise;
            }
        }

        return nearest;
    }

    void Update()
    {
        // Remove old noises
        activeNoises.RemoveAll(n => Time.time - n.timestamp > noiseDuration);
    }
}

// In player movement script
void Update()
{
    // ... movement code ...

    if (velocity.magnitude > 5f)  // Running
    {
        NoiseManager.CreateNoise(transform.position, velocity.magnitude);
    }
}
```

**Common Mistakes:**
- Dividing by zero when calculating velocity on first frame
- Not clamping hearing range (can become infinite)
- Sound detection working through walls (needs separate check)

---

### Challenge 10: Predictive Interception

**Approach:**
Calculate where the player will be based on their velocity and aim for that position instead of current position.

**Implementation:**

```csharp
[Header("Prediction")]
[SerializeField] private bool usePrediction = true;
[SerializeField] private float predictionTime = 0.5f;  // Look ahead time

private Vector3 lastPlayerPosition;
private Vector3 playerVelocity;

void Update()
{
    if (player != null)
    {
        // Calculate player velocity
        Vector3 currentPosition = player.position;
        playerVelocity = (currentPosition - lastPlayerPosition) / Time.deltaTime;
        lastPlayerPosition = currentPosition;
    }

    // ... rest of Update
}

private void Chase()
{
    if (player == null) return;

    Vector3 targetPosition;

    if (usePrediction)
    {
        // Predict where player will be
        targetPosition = player.position + (playerVelocity * predictionTime);

        // Make sure predicted position is on NavMesh
        if (!NavMesh.SamplePosition(targetPosition, out NavMeshHit hit, 5f, NavMesh.AllAreas))
        {
            // Fall back to current position if prediction is off-mesh
            targetPosition = player.position;
        }
        else
        {
            targetPosition = hit.position;
        }
    }
    else
    {
        targetPosition = player.position;
    }

    agent.SetDestination(targetPosition);
}
```

**Advanced Version - Lead Target Calculation:**
```csharp
private Vector3 CalculateInterceptPoint()
{
    if (player == null) return transform.position;

    Vector3 toPlayer = player.position - transform.position;
    float distance = toPlayer.magnitude;

    // Estimate time to reach player
    float timeToReach = distance / agent.speed;

    // Where will player be in that time?
    Vector3 predictedPosition = player.position + (playerVelocity * timeToReach);

    // Validate position is reachable
    if (NavMesh.SamplePosition(predictedPosition, out NavMeshHit hit, 10f, NavMesh.AllAreas))
    {
        return hit.position;
    }

    return player.position;
}

private void Chase()
{
    if (player == null) return;

    Vector3 interceptPoint = usePrediction ? CalculateInterceptPoint() : player.position;
    agent.SetDestination(interceptPoint);
}

// Visualize prediction
private void OnDrawGizmos()
{
    if (player != null && usePrediction)
    {
        Vector3 predictedPos = CalculateInterceptPoint();

        Gizmos.color = Color.cyan;
        Gizmos.DrawLine(player.position, predictedPos);
        Gizmos.DrawWireSphere(predictedPos, 0.5f);
    }
}
```

**Enhanced - Dynamic Prediction Time:**
```csharp
private float CalculatePredictionTime()
{
    float distance = Vector3.Distance(transform.position, player.position);

    // Further away = predict further ahead
    return Mathf.Clamp(distance / agent.speed, 0.2f, 2f);
}

private void Chase()
{
    float dynamicPredictionTime = CalculatePredictionTime();
    Vector3 predictedPosition = player.position + (playerVelocity * dynamicPredictionTime);

    if (NavMesh.SamplePosition(predictedPosition, out NavMeshHit hit, 10f, NavMesh.AllAreas))
    {
        agent.SetDestination(hit.position);
    }
    else
    {
        agent.SetDestination(player.position);
    }
}
```

**Common Mistakes:**
- Not initializing `lastPlayerPosition` (causes huge velocity on first frame)
- Predicting positions off the NavMesh
- Prediction time too high (AI runs to wrong places)
- Not handling the case when player is stationary

**Testing:**
The difference is most noticeable when:
- Player runs in a straight line
- Player circles around the AI
- AI chases from a distance

---

### Challenge 11: Dynamic Difficulty

**Approach:**
Track player performance metrics and adjust AI parameters to maintain challenge.

**Implementation:**

```csharp
[Header("Dynamic Difficulty")]
[SerializeField] private bool useDynamicDifficulty = true;
[SerializeField] private float adjustmentInterval = 10f;  // Check every 10 seconds

private int playerEscapes = 0;
private int playerCaught = 0;
private float lastAdjustmentTime = 0f;

// Difficulty parameters
private float difficultyMultiplier = 1f;
private float baseSpeed;
private float baseChaseRange;

void Start()
{
    // ... existing code ...

    // Store base values
    baseSpeed = agent.speed;
    baseChaseRange = chaseRange;
}

void Update()
{
    // ... existing update code ...

    if (useDynamicDifficulty && Time.time - lastAdjustmentTime >= adjustmentInterval)
    {
        AdjustDifficulty();
        lastAdjustmentTime = Time.time;
    }
}

private void AdjustDifficulty()
{
    int totalEncounters = playerEscapes + playerCaught;

    if (totalEncounters == 0) return;

    float successRate = (float)playerCaught / totalEncounters;

    Debug.Log($"Performance: Caught={playerCaught}, Escaped={playerEscapes}, Success={successRate:P0}");

    // Target 40-60% success rate (AI catches player about half the time)
    if (successRate < 0.4f)
    {
        // AI is too weak - make it stronger
        difficultyMultiplier += 0.1f;
        Debug.Log("Increasing AI difficulty");
    }
    else if (successRate > 0.6f)
    {
        // AI is too strong - make it weaker
        difficultyMultiplier -= 0.1f;
        Debug.Log("Decreasing AI difficulty");
    }

    // Clamp difficulty
    difficultyMultiplier = Mathf.Clamp(difficultyMultiplier, 0.5f, 2f);

    // Apply difficulty adjustments
    agent.speed = baseSpeed * difficultyMultiplier;
    chaseRange = baseChaseRange * difficultyMultiplier;

    Debug.Log($"Difficulty multiplier: {difficultyMultiplier:F2}");
}

// Call these from appropriate places
private void OnPlayerCaught()
{
    playerCaught++;
    Debug.Log($"Player caught! Total: {playerCaught}");
}

private void OnPlayerEscaped()
{
    playerEscapes++;
    Debug.Log($"Player escaped! Total: {playerEscapes}");
}

// Example: Track when player escapes
private void UpdateState(float distanceToPlayer)
{
    switch (currentState)
    {
        // ... existing code ...

        case AIState.Chase:
            if (distanceToPlayer <= attackRange)
            {
                TransitionToState(AIState.Attack);
            }
            else if (distanceToPlayer > chaseRange + chaseHysteresis)
            {
                OnPlayerEscaped();  // Player got away
                TransitionToState(AIState.Patrol);
            }
            break;

        case AIState.Attack:
            // If attack connects, count as caught
            if (Time.time >= lastAttackTime + attackCooldown)
            {
                OnPlayerCaught();
                lastAttackTime = Time.time;
            }
            break;
    }
}
```

**Enhanced Version - Multiple Difficulty Factors:**
```csharp
[System.Serializable]
public class DifficultySettings
{
    public float speedMultiplier = 1f;
    public float chaseRangeMultiplier = 1f;
    public float attackCooldownMultiplier = 1f;
    public float reactionTimeMultiplier = 1f;
}

private DifficultySettings currentDifficulty = new DifficultySettings();

private void AdjustDifficulty()
{
    int total = playerEscapes + playerCaught;
    if (total == 0) return;

    float successRate = (float)playerCaught / total;

    // Gradual adjustment
    float adjustment = 0.05f;

    if (successRate < 0.4f)
    {
        // Make harder
        currentDifficulty.speedMultiplier += adjustment;
        currentDifficulty.chaseRangeMultiplier += adjustment;
        currentDifficulty.attackCooldownMultiplier -= adjustment;  // Attack faster
    }
    else if (successRate > 0.6f)
    {
        // Make easier
        currentDifficulty.speedMultiplier -= adjustment;
        currentDifficulty.chaseRangeMultiplier -= adjustment;
        currentDifficulty.attackCooldownMultiplier += adjustment;  // Attack slower
    }

    // Apply clamping
    currentDifficulty.speedMultiplier = Mathf.Clamp(currentDifficulty.speedMultiplier, 0.5f, 2f);
    currentDifficulty.chaseRangeMultiplier = Mathf.Clamp(currentDifficulty.chaseRangeMultiplier, 0.7f, 1.5f);
    currentDifficulty.attackCooldownMultiplier = Mathf.Clamp(currentDifficulty.attackCooldownMultiplier, 0.5f, 2f);

    // Apply to AI
    agent.speed = baseSpeed * currentDifficulty.speedMultiplier;
    chaseRange = baseChaseRange * currentDifficulty.chaseRangeMultiplier;
    attackCooldown = baseAttackCooldown * currentDifficulty.attackCooldownMultiplier;
}
```

**Advanced - Smoothed Performance Tracking:**
```csharp
private Queue<bool> recentEncounters = new Queue<bool>();  // true = caught, false = escaped
private int maxEncounterHistory = 10;

private void RecordEncounter(bool playerWasCaught)
{
    recentEncounters.Enqueue(playerWasCaught);

    if (recentEncounters.Count > maxEncounterHistory)
        recentEncounters.Dequeue();
}

private float GetRecentSuccessRate()
{
    if (recentEncounters.Count == 0) return 0.5f;

    int successes = 0;
    foreach (bool caught in recentEncounters)
    {
        if (caught) successes++;
    }

    return (float)successes / recentEncounters.Count;
}
```

**Common Mistakes:**
- Adjusting too frequently (causes oscillation)
- Adjustment increments too large (unstable difficulty)
- Not storing base values (compounds adjustments)
- No upper/lower bounds on difficulty

---

### Challenge 12: Cover System

**Approach:**
Identify cover positions, evaluate their quality, and navigate to the best cover when health is low.

**Implementation:**

```csharp
public enum AIState { Patrol, Chase, Attack, TakeCover }

[Header("Cover System")]
[SerializeField] private string coverTag = "Cover";
[SerializeField] private float coverSearchRadius = 20f;
[SerializeField] private float coverStayTime = 5f;
private GameObject currentCover;
private float coverTimer = 0f;

private void UpdateState(float distanceToPlayer)
{
    // High priority: take cover when low health
    if (currentHealth <= fleeHealthThreshold && currentState != AIState.TakeCover)
    {
        GameObject bestCover = FindBestCover();
        if (bestCover != null)
        {
            currentCover = bestCover;
            TransitionToState(AIState.TakeCover);
            return;
        }
    }

    switch (currentState)
    {
        // ... existing states ...

        case AIState.TakeCover:
            // Recovered health or cover time expired
            if (currentHealth > fleeHealthThreshold * 1.5f || coverTimer >= coverStayTime)
            {
                currentCover = null;
                TransitionToState(AIState.Patrol);
            }
            // Player too close - forced out of cover
            else if (distanceToPlayer <= attackRange * 2f)
            {
                TransitionToState(AIState.Flee);
            }
            break;
    }
}

private GameObject FindBestCover()
{
    // Find all cover objects
    GameObject[] coverObjects = GameObject.FindGameObjectsWithTag(coverTag);

    if (coverObjects.Length == 0)
    {
        Debug.LogWarning("No cover objects found!");
        return null;
    }

    GameObject bestCover = null;
    float bestScore = float.MinValue;

    foreach (GameObject cover in coverObjects)
    {
        float distance = Vector3.Distance(transform.position, cover.transform.position);

        // Skip if too far
        if (distance > coverSearchRadius) continue;

        // Evaluate cover quality
        float score = EvaluateCover(cover);

        // Prefer closer cover
        score -= distance * 0.1f;

        if (score > bestScore)
        {
            bestScore = score;
            bestCover = cover;
        }
    }

    return bestCover;
}

private float EvaluateCover(GameObject cover)
{
    if (player == null) return 0f;

    Vector3 coverPosition = cover.transform.position;
    float score = 0f;

    // Check if cover blocks line of sight from player
    Vector3 directionFromPlayer = coverPosition - player.position;

    if (Physics.Raycast(player.position + Vector3.up, directionFromPlayer.normalized,
        out RaycastHit hit, directionFromPlayer.magnitude))
    {
        if (hit.collider.gameObject == cover)
        {
            score += 50f;  // Good cover - blocks LOS
        }
    }

    // Prefer cover between AI and player
    Vector3 toPlayer = player.position - transform.position;
    Vector3 toCover = coverPosition - transform.position;
    float angle = Vector3.Angle(toPlayer, toCover);

    if (angle < 45f)
    {
        score += 30f;  // Cover is in direction of threat
    }

    // Check if position is on NavMesh
    if (!NavMesh.SamplePosition(coverPosition, out NavMeshHit navHit, 2f, NavMesh.AllAreas))
    {
        score -= 100f;  // Can't reach this cover
    }

    return score;
}

private void TakeCover()
{
    if (currentCover == null)
    {
        TransitionToState(AIState.Patrol);
        return;
    }

    // Move to cover
    agent.SetDestination(currentCover.transform.position);

    // Once in cover, stay there
    if (!agent.pathPending && agent.remainingDistance <= agent.stoppingDistance)
    {
        coverTimer += Time.deltaTime;

        // Peek toward player
        if (player != null)
        {
            Vector3 lookDir = player.position - transform.position;
            lookDir.y = 0;
            transform.rotation = Quaternion.Slerp(
                transform.rotation,
                Quaternion.LookRotation(lookDir),
                Time.deltaTime * 2f
            );
        }
    }
}

private void TransitionToState(AIState newState)
{
    // ... existing code ...

    switch (newState)
    {
        // ... existing cases ...

        case AIState.TakeCover:
            agent.isStopped = false;
            agent.stoppingDistance = 1f;
            coverTimer = 0f;
            Debug.Log($"Taking cover behind {currentCover.name}");
            break;
    }
}

// Visualize cover evaluation
private void OnDrawGizmosSelected()
{
    // ... existing gizmos ...

    if (currentCover != null)
    {
        Gizmos.color = Color.green;
        Gizmos.DrawLine(transform.position, currentCover.transform.position);
        Gizmos.DrawWireCube(currentCover.transform.position, Vector3.one * 2f);
    }

    // Show cover search radius
    Gizmos.color = new Color(0, 1, 0, 0.2f);
    Gizmos.DrawWireSphere(transform.position, coverSearchRadius);
}
```

**Enhanced - Cover Points System:**
```csharp
// Create a CoverPoint component
public class CoverPoint : MonoBehaviour
{
    public float coverQuality = 1f;  // 0-1, how good this cover is
    public Vector3 GetCoverPosition() => transform.position;

    private void OnDrawGizmos()
    {
        Gizmos.color = Color.Lerp(Color.red, Color.green, coverQuality);
        Gizmos.DrawWireCube(transform.position, Vector3.one);
    }
}

// In AI script
private CoverPoint FindBestCoverPoint()
{
    Collider[] colliders = Physics.OverlapSphere(transform.position, coverSearchRadius);

    CoverPoint bestCover = null;
    float bestScore = float.MinValue;

    foreach (Collider col in colliders)
    {
        CoverPoint coverPoint = col.GetComponent<CoverPoint>();
        if (coverPoint == null) continue;

        float score = EvaluateCoverPoint(coverPoint);

        if (score > bestScore)
        {
            bestScore = score;
            bestCover = coverPoint;
        }
    }

    return bestCover;
}

private float EvaluateCoverPoint(CoverPoint cover)
{
    Vector3 coverPos = cover.GetCoverPosition();
    float score = cover.coverQuality * 50f;

    // Distance penalty
    float distance = Vector3.Distance(transform.position, coverPos);
    score -= distance * 0.5f;

    // Check if it blocks LOS from player
    if (IsPositionInCover(coverPos))
    {
        score += 100f;
    }

    return score;
}

private bool IsPositionInCover(Vector3 position)
{
    if (player == null) return false;

    Vector3 dirFromPlayer = position - player.position;

    return Physics.Raycast(
        player.position + Vector3.up,
        dirFromPlayer.normalized,
        dirFromPlayer.magnitude
    );
}
```

**Setup:**
1. Create cover objects (boxes, walls, etc.)
2. Tag them as "Cover" or add CoverPoint component
3. Ensure they have colliders
4. Test by reducing AI health

**Common Mistakes:**
- Cover positions off NavMesh
- Not validating cover actually blocks LOS
- Choosing cover behind the AI (away from player)
- Cover too far away to reach in time

---

## General Tips for Students

### Debugging Strategies
1. Use `Debug.Log()` to track state transitions
2. Use `OnDrawGizmos()` to visualize ranges and paths
3. Add `[SerializeField]` to private fields for Inspector debugging
4. Use conditional breakpoints for specific states

### Code Organization
1. Keep related variables together with `[Header()]`
2. Use meaningful variable names
3. Comment complex calculations
4. Extract repeated code into methods

### Testing Checklist
- Test at extreme distances (very close, very far)
- Test with multiple AIs
- Test when player stands still
- Test when player runs away continuously
- Test at different speeds and ranges

### Performance Considerations
- Cache component references (don't use GetComponent every frame)
- Use `sqrMagnitude` instead of `Distance` when you don't need exact value
- Limit raycast frequency with timers
- Use layers to filter Physics queries

---

## Extension Resources

### Unity Documentation
- NavMesh API: https://docs.unity3d.com/ScriptReference/AI.NavMesh.html
- NavMeshAgent: https://docs.unity3d.com/ScriptReference/AI.NavMeshAgent.html
- Physics.Raycast: https://docs.unity3d.com/ScriptReference/Physics.Raycast.html

### Design Patterns
- State Pattern: Research the Gang of Four state pattern
- Observer Pattern: For AI communication systems
- Command Pattern: For queuing AI actions

### Advanced Topics to Explore
- Behavior Trees
- Utility AI
- GOAP (Goal-Oriented Action Planning)
- Influence Maps
- A* Pathfinding customization