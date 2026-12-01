# Uni Guide – Smart Campus App

Group project for **ITS 610204 / ITS 64604 Principles of Software Engineering**, Taylor's University, September 2026.

Uni Guide is a smart campus guide for students, lecturers and admins: campus map and routes, timetable, exam and deadline reminders, lecturer announcements and class cancellation alerts. The screens were designed in Figma and delivered as a high-fidelity clickable HTML prototype ([Final/UniGuide_Prototype.html](Final/UniGuide_Prototype.html)).

## Team

| Name | Scrum role | Main responsibility |
| --- | --- | --- |
| Anushi | Product Owner | Requirements (FR/NFR, MoSCoW), product backlog, introduction, test plan, test cases, traceability matrix |
| Luka | Scrum Master | Sprint events, Jira, GitHub, use case diagram, architecture, report compilation and slides |
| Khant | Developer – UI/UX | Wireframes, style guide, high-fidelity Figma design, prototype, user tests |
| Mihrab | Developer – Modelling & testing | Sequence diagram, user tests |

Kim (Developer – Architecture & design) is no longer in the group as of 30 Nov 2026; his tasks were taken over by Luka.

## Links

- Jira board: https://lukakisling.atlassian.net/jira/software/projects/UG/boards
- Figma prototype: see [Design/Figma_Prototype_Link.md](Design/Figma_Prototype_Link.md)

## Folder structure (SDLC phases)

| Folder | Contents |
| --- | --- |
| [Planning](Planning) | Team roles, timeline, Scrum workflow, task distribution, meeting and retro notes, Jira backlog and screenshots |
| [Requirements](Requirements) | Functional and non-functional requirements, requirements review, use case diagram and descriptions |
| [Design](Design) | Architecture and sequence diagrams, user flow, wireframes, style guide, prototype screens |
| [Test](Test) | Test plan, test cases, test results, traceability matrix |
| [Final](Final) | Final report, presentation slides, final clickable prototype |

## How to add your work

1. Open the right folder on GitHub.
2. Click **Add file → Upload files** and drop in your file.
3. Write a short commit message that says what changed, e.g. `Add use case diagram v1` or `Update architecture diagram: add Student Information System`.
4. Click **Commit changes**.

## Naming convention

| Kind of file | Pattern | Example |
| --- | --- | --- |
| Diagrams and other report artefacts | `<report section>_<Topic>_v<N>` | `7_Architecture_v1.drawio`, `7_Architecture_v1.png` |
| Dated records: meeting notes, screenshots, exports, reviews | `YYYY-MM-DD_<Topic>` | `2026-11-17_Sprint1_Board.jpg` |
| Living documents | fixed name, listed in the folder README | `Requirements_FR_NFR.md`, `Test_Cases.csv` |

Rules:
- Upload diagrams twice: the **tool file** (.drawio, .vpp) and a **PNG export**.
- When a diagram changes, upload it as the next version (`_v2`) and keep the old one. The commit history is our evidence for tool usage.

## Timeline

| Milestone | Date |
| --- | --- |
| Requirements final | Fri 6 Nov |
| Sprint 1 ends (diagrams drafted, wireframes) | Sun 8 Nov |
| Draft check-in | Thu 12 Nov |
| Sprint 2 ends (hi-fi prototype, test cases) | Sun 15 Nov |
| Prototype tests and peer reviews | 16–17 Nov |
| Final hand-in to Luka | Wed 18 Nov, 23:59 |
| Report compiled and polished | 19–21 Nov |
| Team review | Sun 22 Nov |
| Submission and presentation | Week 10 |
