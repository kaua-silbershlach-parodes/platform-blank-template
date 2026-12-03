# Interlock standard

Every template built from this folder keeps the operator interlock:

- While a workflow or automated run is active, user inputs stay locked.
- The program unlocks only for its own fill and send actions, then relocks.
- Inputs unlock when the workflow completes, is stopped, or is disarmed.
- A failed or stopped run never leaves inputs half-locked.
