# 30 Days of DevOps & DevSecOps (by Shack)

A structured, day-by-day learning repository documenting notes, hands-on labs, pipelines, troubleshooting commands, and practice projects from the **30-Days DevOps by Shack** journey.

---

## Why This Repository?

Although many core DevOps tools (Git, Maven, Jenkins, Docker, etc.) were already familiar before starting this repository, this 30-day track was started fresh from **Day 01** with one primary goal: **strengthening the Security / DevSecOps side of DevOps**.

Rather than treating security as an afterthought, this repository documents how software moves from **Code → Build → Test → Security → Deploy → Production → Monitoring**, integrating practical security checks, safe server configuration, artifact management, and automated pipelines step by step across all 30 days.

---

## How This Repository Is Organized

Every day of the course is documented inside its own directory along with a shared `Practice Materials/` workspace for raw scratchpad notes and hands-on sample applications.

```text
30-days-devops-by-shack/
├── README.md                                  # Course overview, structure & 30-day progress tracker
├── DAY-01/
│   └── Day-01-DevOps-Fundamentals-and-CI-CD.md
├── DAY-02/
│   └── DAY-02-MAVEN-BUILD-AUTOMATION-AND-NEXUS.md
├── DAY-03/
│   ├── DAY-03-NOTES.md                        # Concept notes (Apache Tomcat, Linux & Permissions)
│   ├── DAY-03-LABS.md                         # Step-by-step hands-on lab guide
│   ├── Apache-tomcat.png                      # Tomcat setup verification screenshot
│   └── AppDeploy.png                          # Petclinic deployment verification screenshot
├── DAY_04/                                    # In progress (Jenkins)
├── ...                                        # DAY-05 through DAY-30 added daily
└── Practice Materials/
    ├── DevOps.txt                             # Raw daily study & command scratchpad
    └── Petclinic/                             # Spring Petclinic sample app for CI/CD & DevSecOps labs
        ├── Jenkinsfile                        # Multi-stage CI/CD + security pipeline
        ├── Dockerfile                         # Containerization setup
        ├── Steps.txt                          # Lab setup & pipeline reference steps
        ├── pom.xml                            # Maven build configuration
        └── src/                               # Java application source & tests
```

---

## Daily Documentation Workflow

To keep all 30 days consistent, searchable, and easy to revise later, each day follows a simple structure:

1. **Concept Notes (`DAY-XX-NOTES.md` or topic-named `.md`)**  
   Plain-English explanations, architecture/workflow diagrams, comparison tables, quick-revision summaries, and active-recall questions.
2. **Hands-On Labs (`DAY-XX-LABS.md`)**  
   Exact setup commands, configuration changes, troubleshooting steps, safety notes, and lab verification screenshots (`.png`).
3. **Practice Materials (`Practice Materials/`)**  
   - `DevOps.txt`: Raw real-time class notes and terminal command history captured during study sessions before formatting into clean Markdown.
   - `Petclinic/`: The Java/Maven web application used across build, artifact, deployment, containerization, and security-scanning labs (such as SonarQube, OWASP Dependency-Check, and Trivy).

> **Tip for future days:** Prefer consistent zero-padded hyphenated folder names (`DAY-04`, `DAY-05`, ..., `DAY-30`) so links and sorting stay uniform across the entire 30-day index.

---

## 30-Day Progress Tracker

| Day | Topic / Focus Area | Notes | Labs & Assets | Status |
| :---: | :--- | :--- | :--- | :---: |
| **Day 01** | DevOps Fundamentals, CI/CD, Deployment Pipelines & 5 Environments (`DEV`, `QA`, `PPD`, `PROD`, `DR`) | [Day-01-DevOps-Fundamentals-and-CI-CD.md](DAY-01/Day-01-DevOps-Fundamentals-and-CI-CD.md) | — | ✅ Completed |
| **Day 02** | Apache Maven (Dependencies, Artifacts, Plugins, Lifecycles) & Sonatype Nexus | [DAY-02-MAVEN-BUILD-AUTOMATION-AND-NEXUS.md](DAY-02/DAY-02-MAVEN-BUILD-AUTOMATION-AND-NEXUS.md) | — | ✅ Completed |
| **Day 03** | Apache Tomcat, Linux Commands & File Permissions (`chmod`) | [DAY-03-NOTES.md](DAY-03/DAY-03-NOTES.md) | [DAY-03-LABS.md](DAY-03/DAY-03-LABS.md) · [Tomcat](DAY-03/Apache-tomcat.png) · [App Deploy](DAY-03/AppDeploy.png) | ✅ Completed |
| **Day 04** | Jenkins (CI/CD Automation & Pipeline Setup) | _Pending (`DAY_04/` created; raw notes in `Practice Materials/DevOps.txt`)_ | — | 🚧 In Progress |
| **Day 05** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 06** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 07** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 08** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 09** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 10** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 11** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 12** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 13** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 14** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 15** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 16** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 17** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 18** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 19** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 20** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 21** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 22** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 23** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 24** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 25** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 26** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 27** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 28** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 29** | _TBD_ | — | — | ⏳ Upcoming |
| **Day 30** | _TBD_ | — | — | ⏳ Upcoming |

---

## Practice Materials Overview

### 1. Spring Petclinic (`Practice Materials/Petclinic/`)
Used as the hands-on target application for building, scanning, containerizing, and deploying Java web apps (`.war`). Inside this folder you'll find:
- **`pom.xml`** — Maven project configuration for compiling, testing, and packaging `petclinic.war`.
- **`Jenkinsfile`** — Reference CI/CD & DevSecOps pipeline stages:
  `Git Checkout` → `Compile` → `Test Cases` → `SonarQube Analysis` → `OWASP Dependency Check` → `Build` → `Docker Build & Push` → `Trivy Image Scan` → `Deploy To Tomcat`.
- **`Dockerfile`** — Container image definition for the application.
- **`Steps.txt`** — Quick command and pipeline reference recorded during practice.

### 2. Daily Scratchpad (`Practice Materials/DevOps.txt`)
Contains raw, unedited notes and shell command histories taken while following the lectures and labs before organizing them into clean per-day Markdown files.

---

## Security & Lab Hygiene

Because this journey specifically emphasizes **DevSecOps**, the repository aims to follow clean security practices in documentation:
- Avoid committing real passwords, tokens, API keys, or private credentials in lab notes or config files (use placeholders like `CHANGE_THIS_PASSWORD` as practiced in `DAY-03-LABS.md`).
- Document least-privilege and network/admin-interface restrictions when configuring tools like Tomcat Manager, Jenkins, Nexus, or scanners.
- Keep build outputs (`target/`) and temporary files clean when pushing final lab code.

---

## How to Use or Follow Along

1. Start from **`DAY-01`** for core DevOps & CI/CD concepts, then move sequentially through each `DAY-XX` folder.
2. Read the **Notes** file first for concepts, diagrams, and revision questions.
3. Follow the **Labs** file to reproduce the setup locally or on a cloud VM, using `Practice Materials/Petclinic/` where an application artifact is needed.
4. Track progress using the **30-Day Progress Tracker** table above as new days are added.
