# Milestones and Progress Tracking

| Milestone | Target | Status | Notes |
|---|---|---|---|
| Create GitHub repository | October 2026 | Complete | Initial project files added |
| Confirm meeting schedule | October 2026 | Complete | Tuesday Meetings |
| Initial literature review | November 2026 | Complete | Initial review completed for the interim report |
| Confirm task and success criteria | November 2026 | Complete | Grasp-and-transport task and proposed success/failure criteria documented |
| Submit interim report | November 2026 | Complete | Interim report submitted |
| Implement data pipeline | November 2026 | Not started | Record and align vision, tactile, and robot-state data |
| Collect pilot recordings | November 2026 | Not started | Check sensor synchronisation |
| Collect demonstrations | December 2026–January 2027 | Not started | Include varied objects and grasp conditions |
| Train models | December 2026–February 2027 | Not started | Baseline, tactile-only, and visuo-tactile models |
| Run robustness experiments | February 2027 | Not started | Vary placement, occlusion, and contact conditions |
| Physical-robot trials | March 2027 | Not started | Validate on project platform |
| Analyse results | March–April 2027 | Not started | Include failures and computational cost |
| Complete dissertation | Early May 2027 | Not started | Revise, check references, and submit |

## Progress Log

### October 2026

- Created GitHub repository.
- Added initial project files.
- Reviewed supervisor requirements for meetings, repository organisation, report writing, and publication planning.

### 2/10/26

- Found 5 more relevevant resources to help strenghten my literature review. Two of which are past projects within Analog which are related to my thesis. 
- Still haven't started working on the project so just working on having a solid introduction, literature review and skeleton for the thesis 

### 12/10/26
- Had first meeting with James outlining the plan and goal for the interim report along with the rest of the students he's supervising. 
- Still waiting to gain access to repos and tools for testing in Analog. Currently just finishing up onboarding courses.
- Plan is to have a strong literature review, introduction, methodolgy and plan for how the project will be conducted.
- Also plan on showing it to my manager, so he's happy with progress and plan for the project.

### 17/11/26

- Working on the interim report, including the literature review, requirements, proposed architecture, methodology, evaluation plan, and risk register.
- Refined the project to focus on whether tactile feedback improves grasp-and-transport beyond vision and robot-state information.
- Selected behaviour cloning and simple feature-level fusion as the initial approach, with three planned input configurations: vision and state, tactile and state, and all three together.
- Planned comparisons of task success, robustness to occlusion and contact changes, and inference cost.
- No implementation or experimental results yet, development and hardware access are still being established.
- Next: confirm the available tools and sensor interfaces, then build the recording pipeline and collect pilot episodes to check synchronisation.

### 1/12/26 — Weekly update

- Submitted the interim report.
- The report documented the literature review, research question, proposed methodology, evaluation plan, and project risks.
- Next: confirm access to the robot platform, tools, and sensor interfaces, then begin the data-recording pipeline and pilot recordings.

### 5/12/26 — Manager review

- My manager reviewed my work. He said the direction was right but the contribution was too generic.
- He wants a specific novel contribution, and said behaviour cloning and my early reference papers should not be the backbone of the project.

### 7/12/26 — Reading on control barrier functions

- My manager shared papers on control barrier functions (CBFs) and the idea of System 2, 1 and 0 layers, and asked me to read them.
- Read VLSA, Lee et al. (tactile-reactive QP control), the safe-learning survey, and Kim et al. 2024 (tactile CBF grasping).
- Looked at Figure's Helix 02 to see how System 2/1/0 is used.
- Learned what a CBF and a QP are, and why a learned policy plus a safety layer is useful.

### 12/12/26 — Checking existing work

- Similar work exists on tactile CBF force limits, predicting grip force from the object, tightening force limits from touch, and tactile reflex layers under a policy (for example TactileReflex).
- I did not find the exact combination I am proposing.
- Some of the ideas I thought were new already exist, so my claim is the combination, not each piece.
- I should check claims against the full papers, not just abstracts.
- Proposed: a vision model guesses safe grip limits for each object, a learned policy does the task, and a tactile CBF-QP layer keeps the grip inside the limits, raising the minimum if slip starts.
- My manager replied that these are the main points for novelty. His team is establishing the CBF pipeline first, and I would extend it in the novelty direction.
- Agreed plan: start in simulation, then move to real hardware. Stage 1 is a single gripper, stage 2 is bimanual, and stage 3 is robotic arms (optional, if time allows).
- I am going to update my interim report in this direction
- Still no access to the robot hardware or repositories, so there is no code yet.
- Next: meet my manager to confirm what is mine and what his team is building, the scope, and the base policy. Update the interim report to the new direction. Choose a simulator and start a repository when access allows.

