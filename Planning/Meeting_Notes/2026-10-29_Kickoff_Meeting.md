# Kick-off meeting – 29 Oct 2026

**Organiser:** Luka (Scrum Master)
**Type:** Kick-off / Sprint 0 planning
**Goal:** leave with confirmed roles, one agreed Smart Campus problem, working tools and an owner for every Sprint 0 task.

## Agenda (about 45 min)
1. Roles and names (5 min): confirm who has which role, collect student IDs
2. Problem and scope (15 min): pick one Smart Campus problem, agree 3–5 core features for the prototype
3. Tools and ways of working (5 min): GitHub, Jira, chat, stand-up day and time, Definition of Done
4. Timeline and tasks (15 min): walk through the plan, assign every Sprint 0 task
5. Lecturer questions and next meeting (5 min): who asks, when we meet again

## Team
| Role | Name | Reviews the work of |
| --- | --- | --- |
| Product Owner | Anushi | Mihrab |
| Scrum Master | Luka | Anushi |
| Developer (UI) | Khant | Luka |
| Developer (back end) | Kim | Khant |
| Developer (modelling and testing) | Mihrab | Kim |

Student IDs are kept out of this public repository.

## Decisions
| Topic | Decision |
| --- | --- |
| Smart Campus problem we solve | Make it easier for students to have all the information in one app instead of scattered across multiple ones. Also to be an AI-assisted app. |
| Core features (MVP) | See the first requirements draft below |
| Prototype type (coded app or clickable) and tech stack | Open – question for the lecturer |
| Tools: repo, backlog, chat | Jira |
| Weekly stand-up (day, time, online or in person) | In the group chat |
| Daily update format in chat | Done / next / blocked |
| Definition of Done | Open |
| Who asks the lecturer, and when | Luka |
| Next meeting (Sprint 1 planning) | Wednesday, 18:00 |
| Name | Uni Guide |

## Sprint 0 tasks (due Sun 1 Nov)
| Task | Role | Due |
| --- | --- | --- |
| Problem statement and domain justification | Product Owner | 1 Nov |
| FR and NFR list with IDs | Product Owner | 1 Nov |
| Product backlog in Jira with user stories, priority and story points | Product Owner (team estimates) | 1 Nov |
| GitHub repo with SDLC folders, Jira project, invites | Scrum Master | 30 Oct |
| Roles and timeline saved in the Planning folder | Scrum Master | 30 Oct |
| Send the lecturer questions | Scrum Master | 30 Oct |
| Propose tech stack and set up the prototype project | Developer (back end) | 1 Nov |
| Collect 2–3 example apps or screens for UI ideas | Developer (UI) | 1 Nov |
| Draft list of actors and use cases from the requirements | Developer (modelling and testing) | 1 Nov |

## Notes
Question for the lecturer (Dr Din):
- What is the final prototype? *(Answered later: a clickable high-fidelity prototype in a UI/UX tool such as Figma is accepted, no coding needed.)*

## First requirements draft
Draft assuming Uni Guide is a smart campus guide app (navigation, rooms, facilities, events) for students, lecturers and admins. This draft was superseded the same week by the Requirements Review (`Requirements/Requirements_Review_2026-10-29.md`), which merged everyone's ideas into FR01–FR21 and NFR01–NFR10.

### Functional requirements
| ID | Requirement | Priority |
| --- | --- | --- |
| FR01 | The system shall let users log in with their university credentials. | Must |
| FR02 | The system shall show an interactive campus map with buildings, rooms and facilities. | Must |
| FR03 | The system shall let users search for a building, room, lecturer office or facility by name or code. | Must |
| FR04 | The system shall give step-by-step directions from the user's location to a selected place. | Must |
| FR05 | The system shall show details of a place: opening hours, floor, contact and photos. | Must |
| FR06 | The system shall show live availability of study rooms and labs (free or occupied). | Must |
| FR07 | The system shall let students book a study room for a time slot. | Should |
| FR08 | The system shall show the student's timetable with the location of each class. | Should |
| FR09 | The system shall send a reminder before a class or booking, with directions to the room. | Should |
| FR10 | The system shall list upcoming campus events and let users save them. | Should |
| FR11 | The system shall let users save favourite places for quick access. | Could |
| FR12 | The system shall let users report a problem at a location (e.g. broken equipment). | Could |
| FR13 | The system shall let admins add, edit and remove buildings, rooms and facilities. | Must |
| FR14 | The system shall let admins publish announcements and events. | Should |
| FR15 | The system shall let admins view usage reports (most searched places, room bookings). | Could |
| FR16 | Something that the Taylor's app does not have (open idea) | – |

### Non-functional requirements
| ID | Category | Requirement |
| --- | --- | --- |
| NFR01 | Performance | Search results shall appear within 2 seconds. |
| NFR02 | Performance | The map shall load within 3 seconds on a normal campus Wi-Fi connection. |
| NFR03 | Usability | A new student shall be able to find a room without help within 5 minutes of first use. |
| NFR04 | Usability | The app shall work on phone screens and follow a consistent, simple layout. |
| NFR05 | Security | Only logged-in users shall access bookings and timetables; passwords are never stored in plain text. |
| NFR06 | Security | Only admins shall be able to change campus data. |
| NFR07 | Reliability | The app shall be available 99% of the time during the semester. |
| NFR08 | Scalability | The system shall support at least 1,000 users at the same time. |
| NFR09 | Maintainability | Campus data shall be editable by admins without changing the code. |
| NFR10 | Compatibility | The app shall run on current versions of Chrome, Safari, Android and iOS. |
| NFR11 | Privacy | Location data shall only be used for directions and not stored after the session. |
