# Glossary

Plain-English meanings of terms we use. Add any you had to look up.

| Term | Meaning |
|---|---|
| Bimanual | Using two arms/hands together |
| Configuration space (C-space) | Every possible pose of the robot (all joint angles + base position); the collision-free part is where it can safely move |
| Collision checker | Code that says whether a pose hits anything |
| End effector | The "hand end" of an arm (gripper or hand) |
| IK (inverse kinematics) | Working out the joint angles needed to put the hand at a target position |
| Impedance control | Control that behaves like a spring: it stops pushing harder when it meets something rigid |
| Interface | The functions one task offers others: what you give it, what you get back |
| Stub | A fake version of a function that returns a fixed answer, used until the real one exists |
| MVP | Minimum viable product: the simplest version that does the core job |
| Sprint | A 2-week block of work with a planned set of cards |
| Epic | A big Kanban item (one per task) with smaller cards (sub-issues) under it |
| CI | Continuous integration: tests run automatically on every push |
| Regression | A bug that comes back after being fixed; tests prevent it |
| MuJoCo | The physics simulator we use |
| MJCF | MuJoCo's XML format for robot and scene models (e.g. `robot.xml`) |
| Parallel gripper | Two fingers closing like pliers (the Panda's own gripper) |
| Dexterous hand | A multi-fingered robot hand with many joints |
| Stabiliser / executor | In two-arm jobs, the arm that holds steady / the arm that acts (e.g. holding a glass vs pouring) |