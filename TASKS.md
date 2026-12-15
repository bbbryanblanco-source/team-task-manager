## Timeline
- Tue Dec 15: first drafts pushed (Name 2, Name 3), SDD/SRS revisions (Bryan)
- Wed Dec 16: Jira, TestRail and diagram done (Name 4). Bryan merges everything and checks that all files compile.
- Thu Dec 17: record clips, send to Bryan
- Fri Dec 18: submit.

## Bryan: SRS and SDD, merging, final check
Files: group5_SRS.tex, group5_SDD.tex.
- Technology Stack added to the SDD.
- SDD and SRS revisions for Snapshots 2-4 and the version tables.
- Wed Dec 16: merge everyone's branches, check that all .tex files compile in Overleaf.
- Thu Dec 17: collect clips, join them, upload to YouTube (unlisted).
- Before submitting: add the professor to Jira, test the Jira and YouTube links in an incognito window.

## Felix: Snapshot Objectives + README
Job: finish two short documents (about 1 page each) that describe what each snapshot was for and how a user would use the project. Both files already have a starting version to work on and fill out
Files: SnapshotObjectives.tex, README.tex. Try to get done by Tue Dec 15.

Start here:
1. Do the Setup steps above (clone, git pull, make your branch).
2. Open group5_SDD.tex and read Section 1 and the Overview. This tells you what the system does.
3. Open SnapshotObjectives.tex. Snapshot 2 is already filled in as an example. Copy its style for Snapshots 1, 3, 4 by replacing each "..." with 2-3 sentences.
   - Goal = what that snapshot was meant to achieve.
   - What got done = the documents, Jira tasks and test cases finished for it (nothing was really built, so this is fine).
   - Snapshot 1: first SRS and SDD written. Snapshot 3: task assignment and due dates. Snapshot 4: reminders and shared team boards.
   - Future Work: write 2-3 ideas, like a mobile app or calendar integration.
4. Open README.tex. It is mostly written. Reword "Why It Is Needed" in your own words, and check that the steps under "How to Download and Access" make sense to you.
5. Paste each file into a new Overleaf project and click Recompile. A PDF with no red errors means it works.
6. git add SnapshotObjectives.tex README.tex, git commit -m "Finish snapshot objectives and README", git push -u origin yourname-work
7. Message the group chat.
Done when: no "..." is left in either file, both compile, and both are pushed.

## NAME 3: Design Spec + Docker
Job: describe the system's pages, parts, and tools in one document, and write short Docker files for the three containers. Nothing needs to run.
Files: DesignSpec.tex, docker-compose.yml, .env.example, docker/frontend/Dockerfile, docker/backend/Dockerfile, docker/db/Dockerfile. Due Tue Dec 15.

Start here:
1. Do the Setup steps above (clone, git pull, make your branch).
2. Open group5_SDD.tex and read Section 2 (System Architecture), Section 3 (User Interface), and the Technology Stack. This is your source. Do not invent anything new.
3. Open DesignSpec.tex. Write one short paragraph (2-3 sentences) for each of these:
   - Pages: Login, Task List, Create Task, Assign Task, Team Board
   - Parts: frontend, backend, database
   - Tools: GitHub, Jira, TestRail, Docker, LaTeX
   - Packages and libraries: copy the list from the SDD Technology Stack (Nginx, Java 17, Spring Boot, Spring Data JPA, PostgreSQL 15, Bootstrap 5, Docker Compose).
4. Write the Dockerfiles. Each is about 5 lines. Example for the backend:
   FROM eclipse-temurin:17
   WORKDIR /app
   COPY target/app.jar app.jar
   CMD ["java", "-jar", "app.jar"]
   Frontend: FROM nginx and copy the HTML files. Database: FROM postgres:15.
5. Write docker-compose.yml with three services: frontend (port 80), backend, db. 
6. In .env.example, put fake values like DB_NAME=taskmanager and DB_PASSWORD=changeme.
7. Paste DesignSpec.tex into Overleaf and recompile to check it.
8. git add the files you changed, git commit -m "Add design spec and Docker files", git push -u origin yourname-work
9. Message the group chat.
Done when: DesignSpec.tex compiles and the three Dockerfiles, docker-compose.yml, and .env.example are pushed.

## NAME 4: Jira + TestRail + Workflow diagram
Your job: set up the Jira board, record test results in TestRail, and draw one diagram. These are done in websites, so the files you push are only the exported reports and the diagram.
Files: testrail/ (reports), workflow/ (diagram). Due Wed Dec 16.

Start here:
1. Log in to Jira with the invite (link at the top of this file). Open the project and click Backlog.
2. Create 4 sprints (Create sprint button), named Snapshot 1, Snapshot 2, Snapshot 3, Snapshot 4.
3. Create 3-5 tasks in each sprint (Create button). Examples: "Write login page spec", "Write database section of SDD", "Run Snapshot 2 tests". Assign each task to a teammate.
4. Create 2-3 bug tickets for weak areas, for example "Reminders may arrive late" or "Password reset not planned". Set the issue type to Bug.
5. Start the first sprints and drag finished tasks to Done so the board shows progress.
6. TestRail: log in at group5rocketdevs.testrail.io (ask in groupchat for invite access). Create about 8 test cases: login with valid user, login with wrong password, create task, assign task, mark task complete, set due date, reminder shows up, team board shows tasks.
7. Make a test run for Snapshots 2, 3 and 4. Mark most as Passed and 1-2 as Failed, so there is something to explain in the video. Export each run report as PDF into the testrail/ folder. Export one more summary report as the fourth document.
8. Draw the workflow diagram at diagrams.net (draw.io): User, browser (frontend container), backend API container, database container. Under each box write what it can access. Export as PNG into workflow/.
9. git add testrail workflow, git commit -m "Add test reports and diagram", git push -u origin yourname-work
10. Message the group chat.
Done when: the Jira board has 4 sprints with assigned tasks and bugs, 4 reports are in testrail/, and the diagram is in workflow/.

## Video (Thu Dec 17)
Total length: 10-15 minutes. Everyone must speak, about 3 minutes each. A member who does not speak gets 0 for the whole presentation.

How to record:
- Mac: press Cmd + Shift + 5, choose Record Entire Screen or Record Selected Portion, and make sure the microphone is on.
- Screen share the real file or tool you are talking about while you speak.
- Start with: "Hi, I'm [name], and I worked on [your part]."
- Read from the notes below. It does not need to be perfect. Grading is relaxed.
- Name your file 01_bryan, 02_name3, 03_name2, 04_name4.
- Try to send your clip to Bryan by Thu Dec 17.

## Script guide (about 3 min each)

### 1. Bryan: Pitch, SDD and SRS
- Intro: "Hi, we're Group 5, the Rocket Developers, and this is Team Task Manager."
- Problem: teams lose track of who is doing what and when it is due.
- Who it's for: student groups and small teams.
- Why it matters: one place for tasks, owners and deadlines means nothing gets forgotten.
- SRS (show the file): what the system must do, such as login, create, assign and complete tasks, due dates, reminders, team boards.
- SDD (show the file): the architecture (frontend, backend, database), the user interface, and the database tables.
- Version tables: "Each document has a version table. Version 1.0 was Snapshot 1, and each later snapshot added something new, ending with version 4.0."

### 2. NAME 3: Design Spec and Docker
- Intro: "Hi, I'm [name], and I worked on the Design Spec and the Docker setup."
- Design Spec (show the file): the pages (Login, Task List, Create Task, Assign Task, Team Board), the three parts, and the tools we used.
- Packages and libraries: Nginx, Java 17, Spring Boot, Spring Data JPA, PostgreSQL 15, Bootstrap 5, Docker Compose.
- docker-compose.yml (show the file): "It starts three containers, frontend, backend and database, so the whole system runs with one command."
- One sentence on each Dockerfile: what base image it uses.

### 3. NAME 2: Snapshot Objectives and README
- Intro: "Hi, I'm [name], and I worked on the Snapshot Objectives and the README."
- Snapshot Objectives (show the file): for each snapshot say the goal and what got done.
  Snapshot 1: requirements and design documents. Snapshot 2: login, tasks and database. Snapshot 3: assigning tasks and due dates. Snapshot 4: reminders and team boards.
- Future work: read your 2-3 ideas.
- README (show the file): what it contains, and how a user would get the project (download from GitHub, run docker-compose up, open it in the browser). Point out the Jira link.

### 4. NAME 4: Jira, TestRail, workflow diagram
- Intro: "Hi, I'm [name], and I worked on Jira, TestRail and the workflow diagram."
- Jira (show the board): the four sprints, a few tasks, who each was assigned to, and the bug tickets we planned for.
- TestRail (show the reports): the test cases, and the run reports for Snapshots 2, 3 and 4. Say what passed and what failed, and why.
- Workflow diagram (show the image): "A user opens the site in a browser. The frontend sends requests to the backend API, and the backend reads and writes the database. Only the backend can access the database."
- Close: "Thanks for watching."


