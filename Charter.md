# CS4488 Spring 23 ARM Team Charter
Autumn Clark, Sushan Manandhar, Show Pratoomratana, Braydon Spaulding <br>
<b>Project Repository and Wiki:</b>    https://github.com/BraydonS/CS4488-ARM360

## Introduction
The goal of the ARM team is to transpile the ARM360 emulator from Java to C++. This will include (tentatively):
- Transpiling the various modules to C++. Referencing the code, this includes
- Transpiling the executor
- Transpiling the library of tools for manipulating hex values
- Transpiling the system orchestrator
- Transpiling the translator
- Creating a new UI in Qt, and linking it to the new C++ code. This includes
- Designing a new UI using the Qt designer tools
- Implementing the UI in place of the previous JavaFX UI

Throughout the project we will work with the users to address any concerns about the present design of the system and add additional features.
## Team Roles, Rules, and Procedures

### Assigned Roles
<b>Autumn Clark:</b> Director and Engineer <br>
<b>Sushan Manandhar:</b> Engineer <br>
<b>Show Pratoomratana:</b> Engineer <br>
<b>Braydon Spaulding:</b> Producer and Engineer <br>

### Director
The technical lead. The Director will be in charge of code layout and conventions and for ensuring adequate tests are written for all code.

An effort to keep team decisions democratic, when feasible, will be made, but the Director ultimately has the final say.

Every two weeks, the Director will submit a tested, documented, compiled, and working snapshot of the project for review to the professor. The snapshot will be a compressed folder.

### Producer
Design lead. The Producer will advise and assist the Director in technical development, and will be the lead for design components, such as UI development.

Every two weeks, the Producer will submit a team status report to the professor. The report must include the team’s progress for the completed sprint. This includes what tasks were planned to be completed and by whom, as well as what was actually completed and by whom. Additionally, it must include what tasks are planned to be completed during the next sprint and by whom. These reports must be specific and be complete.

### Engineers
Engineers are responsible for writing, testing, documenting, and publishing working code, which completes tasks assigned and meets the users’ needs.

## Attendance Rules
Attendance is expected. Meetings can be missed, provided the individual communicates their absence beforehand. Further, excessive absences will be discussed with the professor.

Attendance will be taken and agreed on by those who attend the meeting, and published on GitHub wiki. A leeway of 5 minutes will be allowed for late arrivals, due to technical difficulties. The Director will be responsible for recording attendance to the appropriate project table, published on the wiki. In the event that the Director is not present at a meeting, the Producer shall record attendance instead.
Decisions
Important decisions, such as who will be working on what, will be made in the “Scrum” style, with everyone in agreement about a particular decision. However, the Director has the final say and can overrule decisions. The Director will not abuse this ability and will always consider the team’s input first.

Our decision process will evolve as we have more team meetings and refine our workflow.

## Firing Procedures
In the event that a team member shows severe signs of underperforming, is not contributing, is refusing to communicate, or is otherwise being a detriment to the project/team, the member can be fired from the team. This will not be done erroneously and will be a democratic decision. If any member believes that another should be fired, said member will notify the team and will provide evidence/examples of the alleged behavior. The team will meet (including the team member being accused) and will discuss whether or not the evidence constitutes removal. If so, the accused member will be given the opportunity to defend themselves. A vote will then be held (excluding the alleged member) and the team shall follow majority rule.

Additionally, if a team member is determined to be ineffective in an assigned role (i.e. Director), but is still a generally effective member, that member can be demoted from just that role. In such an event, the same process as firing from the team will be followed. If the member was demoted from their role, the now empty role shall be filled by way of nominations and voting, with majority rule. The demoted member will be assigned a new role by the same process.

## Github and Project Structure
The Github will contain a copy of the charter, the organization structure document, and a table containing attendance history. These will be present on the repository’s wiki page.

A Github Project board will be used to keep track of tasks that are backlogged, in progress, in review, and complete. The tasks will take the form of epics and stories, as a typical agile team would use.

All team members will work on code locally, on their own machines, but are expected to frequently push their changes to the repository and to pull any new changes down, before submitting. Team members will build all code before pushing to the repository to ensure that it is free of compile errors. No broken code will be pushed to the repository. All team members shall work on code in small, distinct chunks, so that new work can always be tested, then pushed to the repository, before the end of the day.

The GitHub repository will be structured using both Gitflow and Semantic Versioning (as described here: https://semver.org/).

In summary, releases will take the form of MAJOR.MINOR.PATCH, where major releases are NOT backward compatible, minor releases are backward compatible, and patches are bug fixes. All ready-to-use releases will be on the main branch. A development branch will be created for the integration of feature branches, and other changes made between releases. Feature branches should ideally represent an atomic feature that is going to be added to the system. Hotfix branches will be used to correct bugs in the release/main branch.

## Meetings

### Team Meetings

The team will meet virtually, through Discord, every Monday, Wednesday, and Friday from 8:00 am to 8:50 am. If additional time is needed, overflow meetings are scheduled for 11:00 am to 12:00 pm on the same days.

Team meetings will be used to communicate with each other and ensure that everyone is on task. Completed tasks will be reported and additional tasks will be assigned during these meetings.

Team members are expected to work on tasks outside of these meetings, according to their own schedules, but deadlines will be adhered to. If a team member needs help with an assigned task, they may ask for assistance through Discord at any time, but may also ask for assistance during meetings, provided time allows.

### Client Meetings

The initial client meeting is tentatively scheduled for January 23rd at 8:00 am, virtually, through Zoom.

The team will attempt to meet with the client every two weeks to discuss progress and any additional features that we think may be worthwhile.
