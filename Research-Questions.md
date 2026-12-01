# Research Questions

Starting ideas only. These are simply suggestions, owners will choose their own question after reading more into it.

**Kinds of contribution:** Adapt (make a known method work for us) · Develop (new method) · Compare (test 2–3 methods, recommend one)

| Task | Possible question | Existing work to start from | Kind |
|---|---|---|---|
| Base | Where should the wheelchair stop so the arms can reach the object? | Reachability maps for base placement ([Reuleaux](https://arxiv.org/pdf/1710.01328)) | Compare |
| Arm | How should an arm move safely close to the seated user? | Robot-assisted dressing: safety = avoid collision *or* only safe contact ([Li et al. 2021](https://people.csail.mit.edu/ajshah/publication/li-2021-rss)) | Adapt / Compare |
| Hand | How reinforcement learning can improve dexterous manipulation for everyday objects | Learning Dexterous In-Hand Manipulation: a learning-based approach ([OpenAI et al. 2018](https://arxiv.org/abs/1808.00177)) | Develop |
| Bimanual | How should both arms coordinate without hard-coded motions? | Dual-arm survey ([Smith 2012](https://people.kth.se/~dimos/DualSurvey.pdf)); centralised vs decoupled planning ([2024](https://arxiv.org/pdf/2401.08443)) | Compare |
| LLM planning | How can the robot re-plan after a failure? (joint with Bimanual) | Feedback into the LLM ([Inner Monologue](https://innermonologue.github.io)); failure explanation + correction ([REFLECT](https://roboreflect.github.io/)) | Adapt |
| Scene planning | How should the scene (rooms, objects, positions) be described so the LLM can plan with it? | Scene graphs for LLM planning ([SayPlan](https://sayplan.github.io)) | Adapt / Compare |

## Chosen questions (fill in after discussion)

| Task | Owner | Question | Kind | How it will be evaluated |
|---|---|---|---|---|
| | | | | |