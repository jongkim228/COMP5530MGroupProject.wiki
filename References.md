# References (rough tracker)

Quick link store. One row per reference. **"Why" is required.** Formal BibTeX comes later.

| Link | Why it's here (which part of the project) | Task / issue |
|---|---|---|
| [Smith et al. 2012 – Dual arm manipulation survey](https://people.kth.se/~dimos/DualSurvey.pdf) | Taxonomy behind task 4's stages (uncoordinated → coordinated → bimanual) | T4 · stages |
| [Modern Robotics – Lynch & Park (free book + videos)](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) | C-space, IK, motion planning fundamentals | T2, T4, shared C-space |
| [mink – MuJoCo IK with collision avoidance](https://github.com/kevinzakka/mink) | Working code for arm-to-arm collision avoidance + ALOHA bimanual example | T4 · #3, #4 |
| [ALOHA 2 – MuJoCo bimanual model](https://aloha-2.github.io) | Ready-made two-arm MuJoCo model to test ideas on | T4 · setup |
| [Centralized vs decoupled dual-arm planning (2024)](https://arxiv.org/pdf/2401.08443) | Evidence for the planner decision | T4 · #4 decision |
| [iAPF – dual-arm inter-arm collision avoidance (2025)](https://www.frontiersin.org/articles/10.3389/frobt.2025.1604506/full) | Reactive avoidance option (potential fields) | T4 · #4 decision |
| [Caccavale & Uchiyama – Cooperative Manipulation (Springer Handbook)](https://link.springer.com/10.1007/978-3-319-32552-1_39) | Leader–follower vs symmetric coordination; force control on a shared object | T4 · #5, #7 decisions |
| [Systematic review of cooperative dual-arm manipulators (2023)](https://link.springer.com/content/pdf/10.1007/s41315-023-00292-0.pdf) | Control strategy tables for the literature review | T4 · background |
| [SayCan – Ahn et al. 2022](https://arxiv.org/pdf/2204.01691) | "LLM proposes, robot checks feasibility" split between task 5 and task 4; plan format example (App. D.3, E.1) | T4, T5 · #9, plan format |
| [LLM+MAP – bimanual planning with LLM + PDDL (2025)](https://arxiv.org/abs/2503.17309) | LLM-based arm allocation for two-arm robots; stretch/novelty idea | T4, T5 · #9, #10 |
| [BiManiBench (2026)](https://arxiv.org/html/2602.08392) | Evidence that LLMs mis-assign arms, so task 4 should have the final say | T4, T5 · #9 decision |
| [Task-aware bimanual affordance prediction (2026)](https://www.emergentmind.com/papers/2604.08726) | Counter-argument: arm allocation needs semantics, not just geometry | T4, T5 · #9 decision |
| [Survey: embodied intelligence from simulators (2025) – BUDS mention](https://arxiv.org/pdf/2507.00917) | Stabiliser / executor roles for asymmetric tasks | T4 · #5 |
| [REFLECT – failure explanation and correction (2023)](https://roboreflect.github.io/) | LLM explains a robot failure and plans a correction; closest match to our failure-recovery idea | T4, T5 · failure recovery |
| [Inner Monologue (2022)](https://innermonologue.github.io) | Feeding success/failure feedback back into the LLM prompt so it re-plans | T5, T4 · failure recovery |
| [Pettersson 2005 – Execution monitoring in robotics: a survey](https://doi.org/10.1016/j.robot.2005.09.004) | Background on detecting and diagnosing robot failures (pre-LLM) | T4 · failure detection |
| [MuJoCo documentation](https://mujoco.readthedocs.io) | Collision filtering, distance queries, XML model reference | All |