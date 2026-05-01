# 🧠 Wumpus World Logic Agent

> A Knowledge-Based AI Agent that navigates a dangerous grid using **Propositional Logic** and **Resolution Refutation** — built entirely in Vanilla JavaScript, deployable in any browser.

![HTML](https://img.shields.io/badge/built%20with-HTML%2FJS-orange)
![Status](https://img.shields.io/badge/status-live-brightgreen)

---

## 🔗 Links

| Resource | URL |
|----------|-----|
| 🌐 Live Demo | `https://tahreem03-hub.github.io/wumpus/wumpus.html` |
| 💻 GitHub Repo | `https://github.com/tahreem03-hub/wumpus` |
| 🔗 LinkedIn Post | `https://www.linkedin.com/posts/tahreem-noor-86320736a_artificialintelligence-machinelearning-ai-ugcPost-7455982507822514176-m2d5?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFuC7AsBZZPhwoCIXhFX7HOmpoUf2ScWAYo` |

---

## 📌 Overview

This project implements a **Knowledge-Based Agent** operating in the classic **Wumpus World** environment from Russell & Norvig's *Artificial Intelligence: A Modern Approach*.

The agent:
- Navigates an **N×M grid** with randomly placed Pits and a Wumpus
- Receives **percepts** (Breeze, Stench) based on its current position
- Maintains a **Propositional Logic Knowledge Base (KB)**
- Uses **Resolution Refutation** over CNF clauses to **prove cell safety** before moving
- Visualizes all decisions in real-time on a color-coded grid

---

## 🎯 Features

- ✅ Dynamic grid sizing (3×3 up to 8×8)
- ✅ Random hazard placement every episode
- ✅ Propositional Logic KB with TELL / ASK interface
- ✅ CNF clause construction from percepts
- ✅ Resolution Refutation inference engine
- ✅ BFS-based safe pathfinding
- ✅ Real-time metrics: inference steps, moves, safe cells confirmed
- ✅ Agent log showing every KB update and resolution result
- ✅ Reveal mode to see hidden hazards
- ✅ Auto-step with adjustable speed slider
- ✅ Zero dependencies — pure HTML + CSS + JavaScript



## 🧩 How It Works

### 1. Environment

The world is an N×M grid. At initialization:
- **Pits** are placed randomly (~15% of cells)
- **One Wumpus** is placed randomly
- **One Gold** is placed randomly
- The agent always starts at cell **(0, 0)**

### 2. Percepts

| Percept | Condition |
|---------|-----------|
| **Breeze** | Agent is adjacent to ≥1 Pit |
| **Stench** | Agent is adjacent to the Wumpus |

### 3. Knowledge Base (TELL)

When the agent visits cell (r, c), it **TELL**s the KB:

```
If ¬Breeze(r,c):
    For each neighbor (nr, nc): KB ⊢ ¬Pit(nr, nc)

If Breeze(r,c):
    KB ⊢ Pit(n1) ∨ Pit(n2) ∨ ... (at least one neighbor has a pit)

If ¬Stench(r,c):
    For each neighbor (nr, nc): KB ⊢ ¬Wumpus(nr, nc)

If Stench(r,c):
    KB ⊢ Wumpus(n1) ∨ Wumpus(n2) ∨ ...
```

### 4. CNF Conversion

All KB rules are expressed in **Conjunctive Normal Form (CNF)** — a conjunction of disjunctive clauses.

Example encoding:
```
¬B(1,1) → ¬P(0,1) ∧ ¬P(2,1) ∧ ¬P(1,0) ∧ ¬P(1,2)
↓ CNF clauses:
[¬P(0,1)]
[¬P(2,1)]
[¬P(1,0)]
[¬P(1,2)]

B(1,1) → P(0,1) ∨ P(2,1) ∨ P(1,0) ∨ P(1,2)
↓ CNF clause:
[P(0,1) ∨ P(2,1) ∨ P(1,0) ∨ P(1,2)]
```

### 5. Resolution Refutation (ASK)

To prove **Safe(r, c)**, the agent uses **proof by contradiction**:

```
Goal:    Prove ¬Pit(r,c) ∧ ¬Wumpus(r,c)
Method:  Assume Pit(r,c) = TRUE → add clause [Pit(r,c)] to KB
         Run Resolution → if empty clause derived → contradiction found
         Therefore ¬Pit(r,c) is proven. Repeat for Wumpus.
```

**Resolution Steps:**
1. Collect all CNF clauses from visited cells
2. Add negation of query as unit clause
3. Apply **unit propagation**: if a unit clause `[L]` exists, remove all clauses containing `L`, shorten clauses containing `¬L`
4. Apply **binary resolution**: for clauses `(A ∨ L)` and `(B ∨ ¬L)`, produce resolvent `(A ∨ B)`
5. If empty clause `[]` is derived → **contradiction → query proven**

### 6. Movement Strategy

```
1. Check adjacent cells for KB-proven safe + unvisited
2. If none adjacent, BFS over safe/visited cells to find reachable target
3. Plan shortest path using BFS through safe cells
4. Move one step along path
5. Repeat TELL → ASK → MOVE loop
```

---

## 🖥️ Running Locally

No installation required.

```bash
# Clone the repo
git clone https://github.com/your-username/wumpus-world-agent.git
cd wumpus-world-agent

# Open in browser
open index.html
# or just double-click index.html
```

## 📊 Metrics Explained

| Metric | Description |
|--------|-------------|
| **Inference Steps** | Total resolution + TELL operations performed |
| **Moves Taken** | Number of cells the agent has stepped into |
| **Safe Confirmed** | Cells proven safe by KB resolution |
| **Hazards Found** | Pits or Wumpus cells the agent discovered |

---

## 🎨 Grid Color Guide

| Color | Meaning |
|-------|---------|
| 🔵 Blue border | Agent's current position |
| 🟢 Green | KB-proven safe cell |
| 🟡 Amber | Uncertain / frontier cell |
| 🔴 Red | Confirmed Pit |
| 🔴 Pink/Magenta | Confirmed Wumpus |
| Dark gray | Visited (no hazard) |
| Dark blue | Unvisited / unknown |

---

## 📚 References

- Russell, S. & Norvig, P. — *Artificial Intelligence: A Modern Approach* (4th Ed.), Chapter 7
- Wumpus World specification — AIMA Chapter 7.2
- Resolution Refutation — AIMA Chapter 7.5
---
