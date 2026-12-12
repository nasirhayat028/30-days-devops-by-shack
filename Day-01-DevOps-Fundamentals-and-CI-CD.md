# Day 01 — DevOps Fundamentals & CI/CD

## 1. What is DevOps?

DevOps is a combination of **Development (Dev)** and **Operations (Ops)** practices that helps teams build, test, release, deploy, and maintain software faster, more reliably, and more securely.

DevOps is not just a tool or a job title. It is a combination of:

- Culture and collaboration
- Automation
- Continuous Integration and Continuous Delivery/Deployment (CI/CD)
- Infrastructure Management
- Monitoring and Observability
- Security and Reliability
- Continuous Improvement

### Understanding Development and Operations

**Development (Dev)**

Development teams are responsible for creating and modifying application code.

Typical activities include:

- Writing application code.
- Developing new features.
- Fixing bugs.
- Managing source code.
- Reviewing code changes.
- Maintaining application logic.

**Operations (Ops)**

Operations teams are responsible for running and maintaining applications and their infrastructure.

Typical activities include:

- Building and packaging applications.
- Managing servers and infrastructure.
- Testing application behavior.
- Deploying applications.
- Managing configurations.
- Monitoring application health.
- Troubleshooting production incidents.
- Maintaining security, availability, and reliability.

### How DevOps connects both teams

Traditionally, development and operations teams often worked separately.

Developers focused on writing code, while operations teams focused on deploying and maintaining it.

This separation could create problems:

- Developers might write code that works on their machines but fails in production.
- Operations teams might receive applications without proper deployment instructions.
- Manual deployment could introduce human errors.
- Communication gaps could delay releases.
- Troubleshooting could become difficult because teams had different responsibilities.

DevOps improves this process through shared responsibility, automation, continuous feedback, and collaboration.

### The DevOps Lifecycle

The general DevOps workflow looks like this:

Plan → Code → Build → Test → Release → Deploy → Operate → Monitor → Feedback

1. **Plan:** Define requirements and plan development work.
2. **Code:** Developers write and maintain application code.
3. **Build:** Convert source code into executable or deployable artifacts.
4. **Test:** Validate functionality, performance, and security.
5. **Release:** Prepare a validated version for release.
6. **Deploy:** Deliver the application to the target environment.
7. **Operate:** Run and maintain the application.
8. **Monitor:** Observe application health, performance, and errors.
9. **Feedback:** Use operational information to improve future development.

The lifecycle is continuous. Monitoring and feedback influence the next planning and development cycle.

### The Main Goal of DevOps

The main objective is to move software from development to production efficiently while maintaining quality, security, and reliability.

**Code → Build → Test → Secure → Release → Deploy → Monitor**

This is the overall idea behind DevOps: delivering software reliably from code to production.

---

## 2. What is CI/CD?

CI/CD stands for:

- CI = Continuous Integration
- CD = Continuous Delivery or Continuous Deployment

CI/CD is a software engineering practice that automates the process of integrating code changes, validating them, preparing releases, and deploying applications.

It reduces repetitive manual work and helps teams deliver software consistently.

### Why do we need CI/CD?

Imagine a team of five developers working on the same application.

Each developer works on different features:

- Developer A works on authentication.
- Developer B works on the dashboard.
- Developer C works on the database.
- Developer D fixes bugs.
- Developer E improves application security.

Without CI/CD, integrating everyone's changes manually can create problems:

- Merge conflicts.
- Broken application builds.
- Undetected bugs.
- Inconsistent testing.
- Manual deployment errors.
- Delayed releases.

CI/CD addresses these problems through automation and continuous validation.

---

## 3. Continuous Integration (CI)

### Definition

Continuous Integration is a software development practice in which developers frequently integrate their code changes into a shared repository.

Whenever new changes are committed or pushed, an automated pipeline can:

1. Retrieve the latest source code.
2. Install dependencies.
3. Build the application.
4. Run automated tests.
5. Perform code quality checks.
6. Perform security checks.
7. Report the results.

The purpose is to detect integration problems as early as possible.

### Understanding CI with an example

Suppose three developers are working on the same project.

Developer A changes the login functionality.

Developer B updates the dashboard.

Developer C fixes a database-related bug.

Each developer creates a branch and pushes their changes to the shared Git repository.

A CI pipeline automatically validates the changes.

If the build succeeds and all required tests pass, the changes can proceed through the review and integration process.

If a test fails, the pipeline reports the failure so developers can investigate it.

### CI Workflow

Developer → Code Changes → Commit → Push → Build → Test → Quality/Security Checks → Report Result

### Important CI Activities

**1. Commit**

A developer saves a logical set of code changes in Git.

Example:

```bash
git add .
git commit -m "Add login functionality"
```

**2. Push**

The developer sends committed changes to the remote repository.

```bash
git push origin main
```

**3. Build**

The CI system retrieves the source code and creates the required build artifact.

Examples:

- Compiling Java applications.
- Building Docker images.
- Installing application dependencies.
- Packaging software.

**4. Automated Testing**

The pipeline executes automated tests to validate application behavior.

Examples:

- Unit testing.
- Integration testing.
- Code quality checks.
- Static analysis.
- Security scanning.

**5. Reporting**

The CI system reports whether the pipeline succeeded or failed.

A successful pipeline means the configured checks passed.

A failed pipeline means at least one required step encountered an error.

### Important CI Concept

CI does not mean that every commit is automatically deployed to production.

Its primary responsibility is to validate code changes and identify problems early.

A successful CI pipeline provides confidence that the changes satisfy the configured validation checks.

---

## 4. Continuous Delivery vs Continuous Deployment

Both practices extend Continuous Integration, but they differ in how software reaches production.

### A. Continuous Delivery

Continuous Delivery means that every validated change is automatically prepared and kept in a deployable state.

The application passes through automated build, testing, and release preparation stages.

However, deploying to production requires a manual approval or decision.

**Example:**

1. Developer pushes code.
2. CI pipeline starts.
3. Application is built.
4. Automated tests execute.
5. Security and quality checks run.
6. Deployment artifact is prepared.
7. The pipeline waits for manual production approval.
8. An authorized person approves the deployment.
9. Application is deployed to production.

In simple words:

**Continuous Delivery = Automated preparation + Manual production approval.**

### B. Continuous Deployment

Continuous Deployment takes automation one step further.

Every change that successfully passes all required pipeline checks is automatically deployed to production without requiring a manual production deployment approval.

**Example:**

1. Developer pushes code.
2. CI pipeline starts.
3. Application is built.
4. Automated tests execute.
5. Security and quality checks run.
6. Application is automatically deployed to production.
7. Monitoring checks application health.

In simple words:

**Continuous Deployment = Automated preparation + Automated production deployment.**

### Difference Between Continuous Delivery and Continuous Deployment

| Feature | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Code integration | Automated | Automated |
| Build | Automated | Automated |
| Testing | Automated | Automated |
| Release preparation | Automated | Automated |
| Production approval | Manual | No manual approval required |
| Production deployment | After approval | Automatic |
| Automation level | High | Higher |

### Real-world example

Imagine an online shopping application.

A developer fixes a small bug in the shopping cart.

**Continuous Delivery:**

The pipeline builds and tests the fix. The release is ready, but an authorized person must approve production deployment.

**Continuous Deployment:**

The pipeline builds and tests the fix. If all required checks pass, the system automatically deploys the change to production.

### Important clarification

Continuous Deployment does not mean deploying untested code.

A properly designed deployment pipeline must enforce appropriate quality gates, security checks, and deployment safeguards.

Similarly, Continuous Delivery does not mean that every production release must always be manually approved. The defining difference is whether production deployment is automatic or requires a human decision.

---

## 5. Understanding the Deployment Pipeline

A deployment pipeline is an automated sequence of stages that takes software from source code to a deployable or deployed application.

It defines how changes are built, validated, released, and deployed.

### Typical Deployment Pipeline

```text
Developer
    |
    v
Git Repository
    |
    v
Continuous Integration
    |
    v
Build Application
    |
    v
Automated Testing
    |
    v
Code Quality & Security Scanning
    |
    v
Build Artifact / Docker Image
    |
    v
Release Preparation
    |
    v
Deployment Approval (if required)
    |
    v
Deploy to Staging / Production
    |
    v
Health Checks & Monitoring
    |
    v
Feedback / Rollback if necessary
```

### Main Components of a Deployment Pipeline

**1. Automated Build**

The pipeline automatically builds the application whenever configured repository events occur.

Example:

- Maven builds a Java application.
- npm builds a JavaScript application.
- Docker builds a container image.

**2. Automated Testing**

Automated tests validate the application before deployment.

Examples:

- Unit tests.
- Integration tests.
- End-to-end tests.
- API tests.

**3. Security and Quality Checks**

Security and code quality tools identify potential problems.

Examples:

- SonarQube: Code quality and static analysis.
- Trivy: Vulnerability scanning.
- Gitleaks: Secret detection.
- Dependency auditing: Identifying vulnerable dependencies.

**4. Automated Deployment**

The pipeline deploys the validated application to the target environment.

Possible environments:

- Development.
- Testing.
- Staging.
- Production.

**5. Release Management**

Release management controls how a software version becomes available.

It may include:

- Version management.
- Release approval.
- Deployment strategies.
- Release notes.
- Rollback planning.

**6. Rollback**

Rollback means returning an application to a previously working version when a new deployment causes problems.

Example:

Version 1.0 is running correctly.

A new deployment introduces a critical bug.

The team rolls back to version 1.0 to restore service.

Rollback strategies depend on the application and infrastructure. Database changes and persistent data may require separate recovery plans.

**7. Monitoring**

After deployment, monitoring helps determine whether the application is operating correctly.

Examples:

- CPU usage.
- Memory usage.
- Application errors.
- HTTP response times.
- Request failure rates.
- Service availability.

Common tools include:

- Prometheus.
- Grafana.
- CloudWatch.
- ELK Stack.

Monitoring provides feedback that helps engineers detect problems and improve system reliability.

---

## 6. CI/CD Tools — Introduction

Different tools perform different responsibilities in the CI/CD ecosystem.

| Tool | Primary Purpose |
|---|---|
| Git | Version control |
| GitHub | Source code hosting and collaboration |
| GitHub Actions | CI/CD automation |
| Jenkins | Automation server and CI/CD |
| Docker | Application containerization |
| Kubernetes | Container orchestration |
| SonarQube | Code quality and static analysis |
| Trivy | Vulnerability scanning |
| Prometheus | Metrics monitoring |
| Grafana | Metrics visualization and dashboards |
| Argo CD | Kubernetes GitOps continuous delivery |

Important: These tools are not interchangeable. Each solves a different part of the software delivery lifecycle.

For example, Git stores and tracks code changes, Jenkins automates pipeline execution, Docker packages applications into containers, and Kubernetes manages containerized workloads.

---

## 7. Hands-on Lab 01 — Understanding Git-Based CI

### Objective

Understand how developers commit and push code changes to a shared repository and how a CI pipeline can validate those changes automatically.

### Prerequisites

- Ubuntu Linux.
- Git installed.
- GitHub account.
- Basic terminal knowledge.

### Step 1: Verify Git Installation

```bash
git --version
```

Expected output (version may differ):

```text
git version 2.x.x
```

### Step 2: Configure Git Identity

```bash
git config --global user.name "Your Name"

git config --global user.email "your-email@example.com"
```

Verify:

```bash
git config --global --list
```

### Step 3: Create a Practice Project

```bash
mkdir day01-cicd-lab

cd day01-cicd-lab
```

Create a simple application:

```bash
mkdir app

cat > app/hello.py <<'EOF'
def greet():
    return "Hello, DevOps!"

if __name__ == "__main__":
    print(greet())
EOF
```

Run it:

```bash
python3 app/hello.py
```

Expected output:

```text
Hello, DevOps!
```

### Step 4: Initialize Git

```bash
git init

git add .

git commit -m "Initial application commit"
```

Check repository status:

```bash
git status
```

Expected output:

```text
nothing to commit, working tree clean
```

### Step 5: Make Another Change

Modify the application:

```bash
cat > app/hello.py <<'EOF'
def greet():
    return "Day 01 - Learning DevOps and CI/CD!"

if __name__ == "__main__":
    print(greet())
EOF
```

Check changes:

```bash
git diff
```

Commit the modification:

```bash
git add .

git commit -m "Update application message"
```

### Step 6: Understand the CI Trigger

Create a GitHub repository and connect your local repository using its actual remote URL:

```bash
git remote add origin YOUR_GITHUB_REPOSITORY_URL

git branch -M main

git push -u origin main
```

Now your local code is available in the remote repository.

### Step 7: Create a Basic GitHub Actions Pipeline

Create the following directory structure:

```text
day01-cicd-lab/
├── app/
│   └── hello.py
└── .github/
    └── workflows/
        └── ci.yml
```

Create the workflow:

```yaml
name: Day 01 - Basic CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.x"

      - name: Validate application
        run: python3 app/hello.py
```

Commit and push:

```bash
git add .

git commit -m "Add basic CI workflow"

git push
```

Open your GitHub repository and navigate to:

Actions → Day 01 - Basic CI

You should see the workflow execute.

Expected result:

- Source code checkout: Success.
- Python setup: Success.
- Application execution: Success.
- Overall workflow: Passed.

Note: This is an introductory CI workflow, not a production-ready pipeline. It demonstrates automated validation after repository changes. In a production project, add proper unit tests, dependency management, security scanning, and controlled deployment stages. Also review third-party actions and pin trusted actions to immutable commit SHAs for stronger supply-chain security.

---

## 8. Troubleshooting Guide

| Problem | Possible Cause | Solution |
|---|---|---|
| `git: command not found` | Git is not installed | Install Git using your package manager |
| `Permission denied` | SSH or repository authentication issue | Verify repository access and authentication |
| `remote origin already exists` | Remote is already configured | Check using `git remote -v` |
| Workflow does not start | Incorrect workflow location or trigger | Verify `.github/workflows/` and YAML syntax |
| Workflow fails at checkout | Repository or action access problem | Review repository permissions |
| Python file not found | Incorrect path | Verify file structure and working directory |
| Workflow fails after code changes | Application execution or validation error | Inspect the failing step's logs |

Useful debugging commands:

```bash
git status

git log --oneline

git remote -v

git branch

git diff

git diff --cached
```

---

## 9. Real-World Engineering Scenario

### Scenario: Broken Code Reaches Production

Imagine a company running an e-commerce application.

Three developers are working on the same application.

One developer changes the payment functionality but accidentally introduces a bug.

Without automated validation, the change could reach production and break customer payments.

### Your Task

Design a CI/CD process that prevents unvalidated code from reaching production.

Your pipeline should include:

1. Git-based source code management.
2. Automated build.
3. Unit testing.
4. Integration testing.
5. Security scanning.
6. Code quality analysis.
7. Controlled deployment.
8. Post-deployment health checks.
9. Rollback strategy.

### Questions to Solve

- At which stage should the pipeline stop if a test fails?
- Should an application with critical security vulnerabilities be deployed?
- What is the difference between a failed build and a failed deployment?
- How can the team restore the previous application version?
- How can monitoring detect a problem after deployment?
- Which stages should be automated and which might require approval?

---

## 10. Knowledge Check — Active Recall

Try answering these questions without looking at the notes.

### Conceptual Questions

1. What is DevOps?
2. What is the difference between Development and Operations?
3. Why was DevOps introduced?
4. What does CI/CD stand for?
5. What is Continuous Integration?
6. What happens after a developer pushes code?
7. Does CI automatically deploy applications to production?
8. What is Continuous Delivery?
9. What is Continuous Deployment?
10. What is the main difference between Continuous Delivery and Continuous Deployment?
11. What is a deployment pipeline?
12. Why is automated testing important?
13. What is rollback?
14. Why is monitoring important after deployment?
15. How does CI/CD improve software reliability?

### Practical Thinking Questions

1. If three developers push code simultaneously, how can CI help?
2. If a build succeeds but unit tests fail, should the pipeline continue?
3. If all tests pass but a critical vulnerability is discovered, should deployment proceed?
4. If a new production release breaks the application, what should happen?
5. What would happen if a team deployed code manually without testing?

---

## 11. Day 01 Practical Challenge

**Mission: Build Your First CI Pipeline**

Your task is to create a GitHub repository named:

`day01-devops-cicd`

Requirements:

- Create a simple application.
- Initialize a Git repository.
- Make at least two commits.
- Push the repository to GitHub.
- Create a GitHub Actions workflow.
- Trigger the workflow through a push.
- Verify the workflow execution.
- Introduce a deliberate application error and observe the pipeline failure.
- Fix the error and verify that the pipeline passes again.

### Definition of Done

- [ ] Git repository created.
- [ ] Application committed and pushed.
- [ ] GitHub Actions workflow configured.
- [ ] CI pipeline successfully executed.
- [ ] Failed execution observed and understood.
- [ ] Application fixed.
- [ ] CI pipeline passes again.

---

## 12. Day 01 Quick Revision

| Concept | Remember |
|---|---|
| DevOps | Development + Operations collaboration and practices |
| CI | Frequently integrate and automatically validate code |
| CD | Continuous Delivery or Continuous Deployment |
| Continuous Delivery | Application is always ready for production; deployment requires approval or a decision |
| Continuous Deployment | Successfully validated changes automatically reach production |
| Build | Convert source code into a deployable artifact |
| Testing | Validate application functionality and quality |
| Deployment | Release an application into a target environment |
| Rollback | Restore a previous working application version |
| Monitoring | Observe application health and performance |
| Pipeline | Automated sequence of software delivery stages |

### The Most Important Concept to Remember

```text
                 DEVOPS
                    |
          ---------------------
          |                   |
     DEVELOPMENT          OPERATIONS
          |                   |
       Write Code         Run Software
          |                   |
          -------- CI/CD ------
                    |
                  BUILD
                    |
                  TEST
                    |
                 SECURITY
                    |
                  RELEASE
                    |
                 DEPLOY
                    |
                 MONITOR
                    |
                 FEEDBACK
                    |
               IMPROVEMENT
```

**Final takeaway:**

DevOps focuses on bringing development and operations together.

CI continuously integrates and validates code changes.

Continuous Delivery keeps validated software ready for release.

Continuous Deployment automatically releases validated changes to production.

Together, these practices help organizations deliver software faster, more securely, and more reliably.

---

**Day 01 Complete — DevOps Fundamentals & CI/CD**

Next learning direction: Day 02 — Linux Fundamentals for DevOps Engineers.