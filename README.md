# Refactor Planner

Plans a safe step-by-step refactor: current state, target state, small reversible steps with a test checkpoint after each, and a rollback note per step. A safe refactor is a staircase, not a leap — it breaks the change into steps small enough that tests pass after every single one, so a break is always the last step and can be undone cleanly.

## How to use

Run `/refactor-planner` followed by what is being refactored, the goal and the test situation — or just say "Plan a refactor of".

Created by Aryanmouli Cherupalli.
