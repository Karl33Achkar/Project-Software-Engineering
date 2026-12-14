1) HelpDesk Pro – Software Engineering Project (CSC455)

Holy Spirit University of Kaslik (USEK), Department of Computer Science and IT.
CSC455 Software Engineering, Fall 2026. Instructor: Dr. Elie Chicha.

2) About the project

HelpDesk Pro is an IT support ticketing and asset tracking web application for small businesses. Employees report IT problems as tickets. Each ticket gets a priority, is assigned automatically to a technician and has a target time (SLA) for a response and a resolution. Overdue tickets are escalated to the IT Manager. The system also keeps an inventory of devices and licences, a small knowledge base and reports for management. Users log in with their Microsoft 365 account.

This repository contains the analysis and design of the system, not its implementation.

3) Group members

- Karl Achkar (202302746): Product Owner and Development Team
- Norman Saadeh (202303688): Scrum Master and Development Team

4) Contents

- README.txt: this file.
- HelpDesk_Pro_SRDD.docx: the Software Requirements and Design Document (SRDD). The PDF export is added for the final submission.
- interview_questions.txt: the questions we asked Mario Tannous (IT staff, USEK) and a summary of his answers.
- diagrams: the draw.io source files of all the UML and design diagrams in the SRDD.

5) The diagrams

Each file in the diagrams folder matches one figure of the SRDD:

- use_case_diagram.drawio: use case diagram (Figure 1)
- activity_handle_ticket.drawio: activity diagram for handling a ticket, with swimlanes and fork/join (Figure 2)
- activity_escalate_overdue.drawio: activity diagram for checking SLA deadlines and escalating overdue tickets (Figure 3)
- sequence_submit_ticket.drawio: sequence diagram for UC-02 Submit Ticket (Figure 4)
- sequence_escalate_overdue.drawio: sequence diagram for UC-12 Escalate Overdue Ticket (Figure 5)
- state_machine_ticket.drawio: state machine of a ticket (Figure 6)
- module_decomposition.drawio: module decomposition (Figure 7)
- pattern_observer.drawio: Observer pattern (Figure 8)
- pattern_strategy.drawio: Strategy pattern (Figure 9)
- pattern_adapter.drawio: Adapter pattern (Figure 10)
- architecture.drawio: layered client–server architecture (Figure 11)

To open a diagram, go to https://app.diagrams.net and choose File, then Open from, then Device. You can also use the draw.io desktop app or the Draw.io Integration extension for VS Code.

6) How we work

We use two branches. One member commits his parts on main and the other on master. When both parts are uploaded, master is merged into main through a pull request that the other member reviews, so main holds the final version.

Commit messages are short and say what changed, for example "Add sequence diagram for UC-12".
