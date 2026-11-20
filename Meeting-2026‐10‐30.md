# Meeting Minutes: Robotics Group Project

| | |
|---|---|
| **Date** | Friday 30 October 2026 |
| **Time** | 11:49 – 12:30 |
| **Type** | Team meeting (no supervisor) |
| **Attendees** | Kavisha (Task 4, chair), Kito (Task 2), Jong-hyun (Task 3) |
| **Apologies** | Krish |
| **Minutes by** | Kavisha (from Wispr Flow recording, shared with the team) |


---

## 1. Task updates

**Task 2: Individual arms and self-collision (Kito)**
- Main focus is **inverse kinematics** (joint angles to reach a target position).
- Self-collision avoidance means the arm not hitting **the robot base / wheelchair / person**, done with thresholds.
- Also thresholds on joint angles the arm can't physically reach.
- Clarified: **arm-vs-arm collision belongs to Task 4** (Kavisha).

**Task 3: Hands / dexterous control (Jong-hyun)**
- Installed and launched MuJoCo.
- Plans to use **impedance control**: the hand targets a position; if a rigid object blocks it, it stops adding force, so it doesn't crush the object.
- Kavisha raised: different objects may need different grip forces, and in bimanual tasks both hands' grips must be balanced. **Revisit in later iterations.**

**Task 4: Bimanual coordination (Kavisha)**
- Both arms working together without colliding; deciding whether a task needs one arm or two (and which arm).
- Depends on Task 2 (arm control, self-collision), Task 3 (grasping), Task 1 (base positioning / reachability) and Task 5 (one vs two arms decision).
- Feedback loops are needed in every task (motors have errors, so the system must correct based on what actually happened).

**Task 5: LLM planning (Samuel)**
- Input is **voice** (e.g. "get a bottle from the table"); the LLM plans actions and adapts from feedback.
- LLMs are weak at spatial/geometric layout, so scene positions must be fed in.
- **Heaviest task: may need splitting** between people.
- For the MVP, LLM output can be **hard-coded** so other tasks aren't blocked.

**Shared concern: configuration space**
- We need **one shared configuration space** (all collision-free reachable positions). **Owner and method still to be decided.**

---

## 2. Assessment and project management
- **No project brief from the supervisor.** We define the backlog, scope and plan ourselves.
- **Management & soft skills = 10 marks** (appendix). It covers the initial plan, time per task, how closely we followed the plan, a decision/change log, adapting to problems, use of supervisor time, skills learned, fair workload, communication.
- Take **photos/screenshots of meetings and work** for the poster and presentation.
- **Individual report (20%)** covers a task you were the main contributor to, so **everyone should keep personal notes** on their own work.
- **Weekly Gradescope group activity summary** is in the Assessment Brief, but no Gradescope assignment exists yet. **To confirm with the supervisor / module leader.**
- **AI use:** must likely be disclosed (probably *amber*). Keep a separate folder/log of prompts; don't over-rely on Copilot. To confirm the rating.

## 3. Workflow and tools
- **Agile / Scrum** with **2-week sprints** (~14 sprints until submission): MVP first, then build on it.
- **GitHub** (shared repo) with a **Kanban board** for the project backlog and a **wiki**.
- **Commit work from the start:** missing early commits can cost marks.
- Planned artefacts: project backlog, MVP per task, UML dependency diagram, Gantt timeline (after the backlog).
- **Simulation environment:** Jong-hyun prefers working in local environments for now and merging later via GitHub; the team agreed we must end up in **one shared environment**. Environment description needed (number of rooms, objects; start with 1–2 rooms).
- **Robot:** likely **Franka** (same as in the lab, research standard). **To confirm with the supervisor.** A physical robot is unlikely (needs safety training).

## 4. Supervisor and publication
- Next direct supervisor meeting is in **late November**. Aim to have ready: **project backlog, draft scoping document, project plan**.
- Publication was raised: does **Prof Yao** (supervisor) want to publish this project? That would need novelty, possibly a 12-page paper. **Expectations unclear; to ask.**

---

## 5. Decisions made
| # | Decision |
|---|---|
| D1 | Use Agile Scrum with 2-week sprints, MVP first |
| D2 | Shared GitHub repo with Kanban board and wiki |
| D3 | **Scrum Master rotates**; **Kavisha takes the first block**. Everyone wants a turn, so roughly 5 weeks per person (to finalise) |
| D4 | **Weekly text check-in every Thursday** (what you worked on) in the group chat |
| D5 | **Meetings booked every Friday**; must meet at least **every 2 weeks**, extra ones if needed. Next meeting by **Fri 13 Nov** at the latest (next Friday, 6 Nov, if needed, decided after the supervisor's response) |
| D6 | Scoping document: **draft before the November supervisor meeting**, soft deadline to submit in the **first week of December** (last teaching week ends ~14 Dec) |
| D7 | MVP for Task 5 can use hard-coded inputs instead of the LLM |

## 6. Open questions (for Prof Yao, supervisor / Rafael, module leader)
- Which robot (Franka?) and is there a model or environment to give us?
- Weekly Gradescope summary: is it active, and where do we submit?
- AI usage rating and how to disclose it
- Does Prof Yao want to publish? What would be expected?
- Who owns the shared configuration space?
- Should Task 5 be split?

---

## 7. Action items
| Owner | Action | Due |
|---|---|---|
| **Kavisha** | Email/Teams the supervisor with the questions above | Today, 30 Oct |
| **Kavisha** | Create the **initial** UML dependency diagram (starting structure only) | Before next meeting |
| **Kavisha** | Share refined minutes and Wispr notes for the team to edit | Today |
| **Jong-hyun** | Set up the shared GitHub repo, add everyone, create Kanban board and wiki | ASAP |
| **Krish** | Look into the simulation environment setup (to be passed on, as absent) | TBD |
| **Everyone** | Break your task into subtasks on the Kanban (simple English), with MVP and dependencies | **Sun 1 / Mon 2 Nov** |
| **Everyone** | Add your own task's dependencies and subtasks to the UML diagram once the initial version is shared | After initial diagram is shared |
| **Everyone** | Study *Modern Robotics* Ch 2–6 (plus task-specific chapters; lecture videos available) | Ongoing |
| **Everyone** | Read the assessment brief and flag anything missing | Next week |
| **Everyone** | Keep personal notes on your own work for the individual report | Ongoing |
| **Everyone** | Contribute to the scoping document draft | Before November supervisor meeting |

**Next meeting:** Friday 6 Nov (if needed) or Friday 13 Nov.
