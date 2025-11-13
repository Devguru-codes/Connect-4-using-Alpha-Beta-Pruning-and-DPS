# Visual Reference - Minimax and Alpha-Beta Pruning

## 1. Game Tree Structure for Connect 4

```
DEPTH 0 (Current position - evaluation point)
├─ DEPTH 1 (We make a move)
│  ├─ Player 1 move: Drop in column 0
│  ├─ Player 1 move: Drop in column 1
│  ├─ Player 1 move: Drop in column 2
│  ├─ Player 1 move: Drop in column 3 ← (Best)
│  ├─ Player 1 move: Drop in column 4
│  ├─ Player 1 move: Drop in column 5
│  └─ Player 1 move: Drop in column 6
│
└─ DEPTH 2 (Opponent responds to our move)
   ├─ Opponent move: Drop in column 0
   ├─ Opponent move: Drop in column 1
   └─ Opponent move: Drop in column 2
       (And so on... up to depth 6 or 8)
```

---

## 2. Minimax Decision Tree (Simplified)

```
                        MAX (We choose)
                       /    |    \
                      /     |     \
                   MIN     MIN     MIN  (Opponent chooses)
                  / | \    / | \   / | \
                 M  M  M  M  M  M M  M  M  (We choose again)
                /| /| /|  (scores) ...
               5 3 8 9 2 6 1 4 7

Step 1: Evaluate leaf nodes
        Scores: 5, 3, 8, 9, 2, 6, 1, 4, 7

Step 2: Propagate up (MIN layer)
        Group 1: min(5, 3, 8) = 3
        Group 2: min(9, 2, 6) = 2
        Group 3: min(1, 4, 7) = 1
        After MIN: [3, 2, 1]

Step 3: Propagate up (MAX layer)
        max(3, 2, 1) = 3
        
Result: Best move leads to score of 3
```

---

## 3. Alpha-Beta Pruning in Action

### Example: 3 levels deep (depth 3)

```
STEP 1: Start search
                        MAX (α=-∞, β=+∞)
                       /    |    \
                      /     |     \

STEP 2: Evaluate first branch
                        MAX (α=5)          ← Updated α=5
                       /    |    \
                      /     |     \
                   MIN(3)   MIN    MIN   (min(5)=5 so far)
                  /        
                 5         ← First leaf: score 5

STEP 3: Opponent's move (still in first branch)
                      MAX (α=5)
                     /    |    \
                    /     |     \
                 MIN(2)   MIN    MIN      (found score 2, β=2)
                /  \      
               5    2     ← This MIN now has β=2

STEP 4: Back to MAX level
                      MAX (α=5)
                     /    |    \        ← But α=5 > β=2
                    /     |     \       ← STOP! Pruning occurs
                 MIN(2)   [PRUNED] ...  ← Don't evaluate this
                /  \      
               5    2     
            
KEY: α(5) ≥ β(2), so we prune remaining branches of this MIN node!
```

---

## 4. Alpha-Beta Values Through the Search

```
                           Depth
Initial state (no moves):    0
                             
MAX (AI's 1st move)          1    α=-∞, β=+∞
├─ Drop col 0
│  └─ MIN (opp's response)   2    α=-∞, β=+∞
│     ├─ score: 15           
│     │  α still -∞, β=15
│     └─ score: 8
│        β=8 (min of 15,8)
│        → MIN done, returns 8
│  α = max(-∞, 8) = 8
│
├─ Drop col 1
│  └─ MIN                    2    α=8, β=+∞ ← Changed!
│     ├─ score: 20
│     │  β=20
│     ├─ score: 5
│     │  β=5 (min of 20,5)
│     │  WAIT: α=8 > β=5!
│     │  → PRUNE! Don't evaluate more
│     └─ [PRUNED]
│  returns 5
│
└─ Drop col 2
   └─ ...
```

---

## 5. Heuristic Scoring Table

```
┌─────────────────────────────────────────────────────────┐
│           CONNECT 4 SCORING HEURISTIC                   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Position Type          │  Score   │  Reasoning        │
│  ─────────────────────────────────────────────────────  │
│  4 in a row (AI)        │ +100,000 │ Immediate win!    │
│  4 in a row (Opponent)  │ -100,000 │ Block at once     │
│  3 in a row (AI)        │   +500   │ Critical threat   │
│  3 in a row (Opp)       │   -500   │ Stop threat       │
│  2 in a row (AI)        │    +50   │ Build momentum    │
│  2 in a row (Opp)       │    -50   │ Reduce their lead │
│  Center piece (col 3)   │     +3   │ Strategic control │
│  Near-center (col 2,4)  │     +2   │ Good position     │
│  Side (col 1,5)         │     +1   │ Okay position     │
│  Edge (col 0,6)         │     0    │ Weak position     │
│                                                         │
└─────────────────────────────────────────────────────────┘

Example Board Evaluation:
```

```
  0 1 2 3 4 5 6
  ⚪ ⚪ ⚪ ⚪ ⚪ ⚪ ⚪
  ⚪ ⚪ 🟡 🔴 ⚪ ⚪ ⚪
  ⚪ 🟡 🟡 🔴 🔴 ⚪ ⚪
  🟡 🟡 🔴 🔴 🔴 🔴 ⚪  ← AI has 4! Score: +100,000
  
Score calculation:
  + 100,000 (AI has 4 in a row in row 3, cols 2-5)
  -     500 (Opponent could get 3 in a row)
  +      15 (3 center pieces for AI)
  ────────
   +99,515 (Strong advantage)
```

---

## 6. Performance Scaling

```
Depth vs Nodes Evaluated (Connect 4)

                    WITHOUT PRUNING      WITH PRUNING
                    ─────────────────    ────────────
          100000 │         ╱╱╱╱
                 │        ╱  
           50000 │       ╱   
                 │      ╱    ·······
           20000 │     ╱    ·· ← Pruning gets better
                 │    ╱   ··
           10000 │   ╱  ··
                 │  ╱ ··
            5000 │╱··
                 │
            1000 │
             500 │
             250 │
                 └─────────────────────────
                   3 4 5 6 7 8
                   SEARCH DEPTH

At depth 6:
  - Basic: 117,649 nodes
  - Pruned: 4,500 nodes
  - Reduction: 96%
```

---

## 7. Alpha-Beta Pruning Efficiency

```
BRANCH ORDERING EFFECT

Poor ordering (try bad moves first):
  ╭─ Bad move 1 ─ Fully explored
  ├─ Bad move 2 ─ Fully explored
  ├─ Bad move 3 ─ Fully explored
  └─ Good move ─ Might get pruning
  
  Result: Little pruning (mostly O(b^d) nodes)

Good ordering (try best moves first):
  ╭─ Good move 1 ─ Sets strong α/β bounds
  ├─ Bad move 2 ─ PRUNED (α≥β)
  ├─ Bad move 3 ─ PRUNED (α≥β)
  └─ Bad move 4 ─ PRUNED (α≥β)
  
  Result: Massive pruning (down to O(b^(d/2)) nodes)

KEY INSIGHT: Move ordering is 80% of pruning effectiveness!
```

---

## 8. Game Tree at Different Depths

```
DEPTH 0: Current position (1 node)
  └─ Evaluate immediately

DEPTH 1: All possible first moves (7 nodes)
  ├─ Move to col 0
  ├─ Move to col 1
  ├─ Move to col 2
  ├─ Move to col 3 ← (best)
  ├─ Move to col 4
  ├─ Move to col 5
  └─ Move to col 6

DEPTH 2: Opponent's responses (7×7 = 49 nodes)
DEPTH 3: Our second moves (7×7×7 = 343 nodes)
DEPTH 4: Opponent's second moves (7^4 = 2,401 nodes)
DEPTH 5: Our third moves (7^5 = 16,807 nodes)
DEPTH 6: Opponent's third moves (7^6 = 117,649 nodes) ← Without pruning

WITH PRUNING:
DEPTH 6: ~4,500 nodes (96% reduction!)
```

---

## 9. State Space During Search

```
MAXIMIZING LAYER (AI)
─────────────────────
α = max score AI can guarantee
Only increases as we explore
Represents: "I'm securing at least α"

         α = -∞       α = 5        α = 8
          │            │            │
START ────┼────────────┼────────────┼──→ GOAL
       (No moves)   (Found 5)   (Found 8)

MINIMIZING LAYER (Opponent)  
──────────────────────────────
β = score opponent can limit us to
Only decreases as we explore
Represents: "Opponent limits me to β"

         β = +∞       β = 20       β = 5
          │            │            │
START ────┼────────────┼────────────┼──→ GOAL
       (No limit)   (Found 20)  (Found 5)

PRUNING CONDITION: α ≥ β
When: 8 ≥ 5 → STOP searching! ✓
```

---

## 10. Decision Making Flow

```
START: Need to choose best move
  │
  ├─ Get all valid moves: [0, 1, 2, 3, 4, 5, 6]
  │
  ├─ TRY MOVE TO COL 0:
  │  ├─ Drop piece → New board state
  │  ├─ Call minimax(depth=5, α=-∞, β=+∞, minimizing)
  │  ├─ Get score → 12
  │  ├─ Undo move → Back to original board
  │  └─ Remember: Move 0 → Score 12
  │
  ├─ TRY MOVE TO COL 1:
  │  ├─ Drop piece
  │  ├─ Call minimax(depth=5, α=-∞, β=+∞, minimizing)
  │  ├─ Get score → 8
  │  ├─ Undo move
  │  └─ Remember: Move 1 → Score 8
  │
  ├─ TRY MOVE TO COL 2:
  │  ├─ Drop piece
  │  ├─ Call minimax(depth=5, α=-∞, β=+∞, minimizing)
  │  ├─ Get score → 15
  │  ├─ Undo move
  │  └─ Remember: Move 2 → Score 15 ← BEST SO FAR
  │
  ├─ TRY MOVE TO COL 3:
  │  └─ Similar...
  │
  └─ SELECT: Move with highest score → Play it!

OUTPUT: Best move = Column 2 (score 15)
```

---

## 11. Memory Usage Pattern

```
RECURSION STACK GROWTH
(For depth 6 search)

Depth 6 ─────────────────────────────┐
        │  (recursion stack at peak) │
Depth 5 ─────────────────────────────┤
        │                            │
Depth 4 ─────────────────────────────┤
        │                            ├─ ~50KB stack
Depth 3 ─────────────────────────────┤
        │                            │
Depth 2 ─────────────────────────────┤
        │                            │
Depth 1 ─────────────────────────────┤
        │                            │
Depth 0 ─────────────────────────────┘

Stack memory: ~50KB (small)
Board copies: Minimal (undo not copy)
Total: <1MB typical
```

---

## 12. Comparison: Human vs AI

```
┌────────────────────────────────────────────────┐
│        HUMAN vs AI DECISION MAKING            │
├────────────────────────────────────────────────┤
│                                               │
│  HUMAN PLAYER:                                │
│  ├─ Can see 2-3 moves ahead                   │
│  ├─ Uses pattern recognition                  │
│  ├─ Intuition-based                           │
│  ├─ Decision time: 10-30 seconds              │
│  └─ Win rate: ~60% vs novice AI               │
│                                               │
│  AI (Depth 4):                                │
│  ├─ Sees 4 moves ahead                        │
│  ├─ Exhaustive search + heuristics            │
│  ├─ Perfectly logical                         │
│  ├─ Decision time: 0.1 seconds                │
│  └─ Win rate: ~95% vs human                   │
│                                               │
│  AI (Depth 6+):                               │
│  ├─ Sees 6 moves ahead                        │
│  ├─ Exhaustive + pruning optimization         │
│  ├─ Nearly unbeatable                         │
│  ├─ Decision time: <1 second                  │
│  └─ Win rate: ~99.9% vs human                 │
│                                               │
└────────────────────────────────────────────────┘
```

---

## 13. Key Insights Visualization

```
MINIMAX IS LIKE:

Think of each player as asking:
  
  "What's the BEST outcome I can get,
   assuming opponent plays optimally?"

AI: "I'll pick the move that maximizes MY score"
Opponent: "I'll pick the move that minimizes YOUR score"

Both play perfectly → Optimal result

ALPHA-BETA PRUNING IS LIKE:

"If I already know the worst case is bad,
 I don't need to check all the details."

Example from everyday life:
  - You're comparing two apartments
  - First apartment: Expensive, bad location, tiny
  - You don't need to inspect every room
  - You already know you'll reject it
  - That's pruning!

Same decision, less work!
```

---

## 14. Timeline of a Game

```
GAME PROGRESSION WITH DEPTH 6 AI

Move 1: AI chooses (evaluation: 100,000 nodes) → Takes 0.8s
  Board: [____🟡____]
         
Move 2: Player plays
  Board: [____🟡____]
         [___🔴____]
         
Move 3: AI chooses (fewer valid moves, faster) → Takes 0.6s
  Board: [____🟡____]
         [___🔴____]
         [___🟡____]

Move 4: Player plays
  ...continuing...

Move 10-15: Game typically decided (someone got 4 in a row)

TOTAL TIME: ~4-6 seconds of AI thinking across entire game
HUMAN TIME: ~30-60 seconds for all moves
```

---

## Summary

This visual guide shows:
- ✅ How game trees work
- ✅ How minimax evaluates positions
- ✅ How alpha-beta pruning cuts off branches
- ✅ Scoring heuristics at a glance
- ✅ Performance scaling with depth
- ✅ Decision-making flow
- ✅ Human vs AI capabilities

**Core Insight**: Alpha-Beta Pruning gets the same perfect answer as basic minimax, but 10-25x faster by cutting off branches that can't affect the result!
