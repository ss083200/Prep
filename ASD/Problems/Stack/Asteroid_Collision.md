# Asteroid Collision — LC #735

**Pattern:** Stack  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft, Goldman Sachs  
**Link:** [LeetCode #735](https://leetcode.com/problems/asteroid-collision/)

---

## Problem Statement

We are given an array `asteroids` of integers representing asteroids in a row.

For each asteroid, the absolute value represents its size, and the sign represents its direction (positive = moving right, negative = moving left). Each asteroid moves at the same speed.

Find out the state of the asteroids after all collisions. If two asteroids meet, the smaller one will explode. If both are the same size, both will explode. Two asteroids moving in the same direction will never meet.

### Examples

**Example 1:**
```
Input:  asteroids = [5, 10, -5]
Output: [5, 10]
Explanation: 10 and -5 collide → 10 survives. 5 and 10 never collide (same direction).
```

**Example 2:**
```
Input:  asteroids = [8, -8]
Output: []
Explanation: 8 and -8 collide → both destroyed.
```

**Example 3:**
```
Input:  asteroids = [10, 2, -5]
Output: [10]
Explanation: 2 and -5 collide → -5 survives. 10 and -5 collide → 10 survives.
```

**Example 4:**
```
Input:  asteroids = [-2, -1, 1, 2]
Output: [-2, -1, 1, 2]
Explanation: No collisions — left-movers are already to the left of right-movers.
```

### Constraints
- `2 <= asteroids.length <= 10^4`
- `-1000 <= asteroids[i] <= 1000`
- `asteroids[i] != 0`

---

## Intuition

> **🔑 Hook: "Collision only happens when stack top is going RIGHT (+) and incoming is going LEFT (-). Otherwise, just push."**

The stack represents surviving asteroids so far. A collision happens **only** when:
- Top of stack is positive (moving right)
- Current asteroid is negative (moving left)

If both move right, or both move left, or left is already past right, no collision.

```
╔════════════════════════════════════════════════════════════════════╗
║  COLLISION CASES                                                   ║
╠════════════════════════════════════════════════════════════════════╣
║                                                                    ║
║  →  →   No collision (same direction)     [5, 10] → [5, 10]     ║
║  ←  ←   No collision (same direction)     [-5,-10] → [-5,-10]   ║
║  ←  →   No collision (moving apart)       [-5, 10] → [-5, 10]   ║
║  →  ←   COLLISION! (moving toward)        [10, -5] → [10]       ║
║                                                                    ║
║  ─────────────────────────────────────────────────────────────── ║
║                                                                    ║
║  Three collision outcomes:                                        ║
║  1. |right| > |left|  → left destroyed, right survives           ║
║     [10, -5] → [10]                                              ║
║  2. |right| < |left|  → right destroyed, keep checking left      ║
║     [2, -5] → [-5] (left may collide with next on stack!)       ║
║  3. |right| == |left| → both destroyed                           ║
║     [5, -5] → []                                                 ║
║                                                                    ║
╚════════════════════════════════════════════════════════════════════╝
```

---

## Optimal — Stack — O(N) time

```cpp
vector<int> asteroidCollision(vector<int>& asteroids) {
    vector<int> st;  // Use vector as stack for easy output
    
    for (int ast : asteroids) {
        bool alive = true;
        
        // Collision: stack top moving right (+) and current moving left (-)
        while (alive && !st.empty() && st.back() > 0 && ast < 0) {
            // Compare sizes
            if (st.back() < -ast) {
                // Stack top is smaller → it gets destroyed, keep checking
                st.pop_back();
            } else if (st.back() == -ast) {
                // Equal size → both destroyed
                st.pop_back();
                alive = false;
            } else {
                // Stack top is bigger → incoming asteroid destroyed
                alive = false;
            }
        }
        
        if (alive) {
            st.push_back(ast);
        }
    }
    
    return st;
}
```

---

## Dry Run — Visual

```
Input: [10, 2, -5]

┌──────────────────────────────────────────────────────────────────┐
│ ast=10: No collision (stack empty). Push.                         │
│   stack: [10]                                                     │
│                                                                    │
│ ast=2:  stack top=10 (→), ast=2 (→). Same dir → no collision.   │
│   Push. stack: [10, 2]                                            │
│                                                                    │
│ ast=-5: stack top=2 (→), ast=-5 (←). COLLISION!                  │
│   |2| < |-5| → 2 destroyed. Pop 2.                              │
│   stack: [10]                                                     │
│                                                                    │
│   Continue: stack top=10 (→), ast=-5 (←). COLLISION!             │
│   |10| > |-5| → -5 destroyed. alive = false.                    │
│                                                                    │
│   -5 is dead, don't push.                                        │
│   stack: [10]                                                     │
│                                                                    │
│ Result: [10] ✓                                                    │
└──────────────────────────────────────────────────────────────────┘
```

```
Input: [5, 10, -5]

┌──────────────────────────────────────────────────────────────────┐
│ ast=5:  Push. stack: [5]                                          │
│ ast=10: same dir → Push. stack: [5, 10]                          │
│ ast=-5: top=10 (→), -5 (←). COLLISION!                           │
│   |10| > |-5| → -5 destroyed. alive = false.                    │
│   stack: [5, 10]                                                  │
│                                                                    │
│ Result: [5, 10] ✓                                                 │
└──────────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Stack | O(N) | O(N) | Each asteroid pushed/popped at most once |

---

## Similar Problems
- [Removing Stars From a String (LC #2390)](https://leetcode.com/problems/removing-stars-from-a-string/)
- [Robot Collisions (LC #2751)](https://leetcode.com/problems/robot-collisions/)

## Related Patterns
- [Stack](../../Patterns/11_Monotonic_Stack.md)
