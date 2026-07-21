# Creature Collector

Build a menu-driven app that manages a collection of creatures you design
yourself. You'll write your very first Java classes — objects that carry their
own data and behavior — then store, search, and report over a whole collection
of them. By the end it's a running program that's entirely your own invention.

Your full reference for this project is the **Arc 1 — Creature Collector**
skeleton document. This README gets you running and points you at your first
task; the skeleton has the complete detail for every phase.

## How to run

1. Clone this repo (or use "Use this template" to make your own copy).
2. Open the folder in IntelliJ IDEA.
3. Run `Main.java`. You should see the welcome message print. **That's rung 1.**

## Your climb

The dev log tracks your progress up this ladder. Mark each rung when your code
does what it says — the test is always "does my code do this? yes or no."

1. **Repo cloned and running** — the starter runs and prints its welcome.
2. **Your creature prints itself** — *(your first real task — see below)*
3. **Creatures interact** — a second class, and creatures that affect each other.
4. **A collection holds many creatures** — an ArrayList you can add to and list.
5. **The collection answers questions** — search, filter, report.
6. **A menu runs the collection** — a loop-driven menu that remembers state.
7. **The collection sorts itself** — *(extension)* display ordered by a field.

## Your first task — Rung 2

Open `Creature.java` and build one good class. It must have:

- [ ] at least **4 private fields**, at least two different types
  (mix `String` / `int` / `double` / `boolean`)
- [ ] a **constructor** that sets the fields using `this`
- [ ] **getters/setters** where needed, including **at least one setter that
  guards its value** (rejects something invalid — no negative HP)
- [ ] at least one **behavior method** (a verb a creature can do)
- [ ] a **`toString()`** that reads like a human wrote it
- [ ] in `Main`, build **3+ creatures** and print them

When that's done and printing, mark rung 2 in the dev log and keep climbing.

## A note on AI

AI is your **tutor**, not your **author**. Ask it to explain an error, to quiz
you, to tell you why your setter isn't working — not to write your Creature
class. Every dev-log reflection asks what AI helped you *understand*.