# DAY 01 — DevOps Fundamentals & CI/CD

## 1. What is DevOps?

DevOps is a combination of two words:

- **Dev = Development**
- **Ops = Operations**

DevOps brings Development and Operations teams together so they can build, test, release, and manage software more easily and quickly.

### Development (Dev)

Development means writing and creating application code.

Developers are responsible for:
- Writing code.
- Creating new features.
- Fixing bugs.
- Updating applications.

### Operations (Ops)

Operations means managing the application and making sure it works properly.

Operations activities include:
- Building applications.
- Testing applications.
- Checking security.
- Analyzing code and application performance.
- Deploying applications.
- Managing servers and infrastructure.
- Monitoring applications.

### What is the main purpose of DevOps?

The main purpose of DevOps is to take application code from development and deliver it to the production environment.

In simple words:

**DevOps = Taking Code to Production.**

The complete process looks like this:

```text
Write Code
    |
    v
   Build
    |
    v
   Test
    |
    v
 Security
    |
    v
  Deploy
    |
    v
Production
    |
    v
 Monitoring
```

---

## 2. What is CI/CD?

CI/CD stands for:

- **CI = Continuous Integration**
- **CD = Continuous Delivery / Continuous Deployment**

CI/CD is a way to automate the process of checking, building, testing, and delivering application code.

It helps developers release new changes faster and reduces manual work.

### Why do we need CI/CD?

Imagine five developers are working on the same application.

Each developer makes different changes to the code.

Without CI/CD, checking and combining all these changes manually can take a lot of time and may create problems.

CI/CD helps by automatically checking new code changes and preparing the application for release.

---

## 3. Continuous Integration (CI)

### What is CI?

Continuous Integration means that multiple developers regularly add their code changes to one shared Git repository.

Whenever a developer pushes new code, an automated system checks whether the code is working correctly.

### What happens in CI?

CI mainly performs these activities:

**1. Commit**

A developer saves code changes in Git.

**2. Build**

The system builds the application and checks whether it can be built successfully.

**3. Automated Testing**

The system automatically runs tests to find errors or bugs.

**4. Report Results**

The system reports whether the build and tests passed or failed.

### CI Workflow

```text
Developer
    |
    v
Write Code
    |
    v
Commit Changes
    |
    v
Push to Shared Repository
    |
    v
Automated Build
    |
    v
Automated Testing
    |
    v
Report Result
```

### Simple Example

Suppose three developers are working on one project.

- Developer A works on Login.
- Developer B works on Dashboard.
- Developer C works on Registration.

All three push their changes to a shared Git repository.

The CI system automatically builds and tests the code.

If something is wrong, it reports the error so developers can fix it before the changes move forward.

**Remember:** CI helps find problems early. It does not mean that code is automatically deployed to production.

---

## 4. Continuous Delivery vs Continuous Deployment

CD has two meanings:

1. Continuous Delivery
2. Continuous Deployment

Both help automate the software release process, but there is one important difference.

### A. Continuous Delivery

Continuous Delivery means that the application is automatically built, tested, and prepared for release.

However, a person must approve the production deployment.

For example:

1. Developer pushes code.
2. Application is built automatically.
3. Automated tests run.
4. Tests pass successfully.
5. Application becomes ready for release.
6. An authorized person clicks the deployment button.
7. Application is deployed to production.

**In simple words:**

Continuous Delivery = Everything is prepared automatically, but production deployment needs manual approval.

### B. Continuous Deployment

Continuous Deployment means that the entire deployment process is automated.

If the code passes all required tests and checks, the system automatically deploys it to production.

No manual deployment approval is required.

For example:

1. Developer pushes code.
2. Application is built automatically.
3. Automated tests run.
4. Security checks are performed.
5. All checks pass.
6. Application is automatically deployed to production.

**In simple words:**

Continuous Deployment = Code is automatically tested and deployed to production when all required checks pass.

### Difference Between Continuous Delivery and Continuous Deployment

| Continuous Delivery | Continuous Deployment |
|---|---|
| Application is automatically prepared for release. | Application is automatically deployed to production. |
| Manual approval is required before production deployment. | No manual production approval is required. |
| Deployment happens after approval. | Deployment happens automatically. |
| Automation is high. | Automation is more complete. |

**Easy way to remember:**

- Delivery = Ready to deploy.
- Deployment = Automatically deployed.

---

## 5. What is a Deployment Pipeline?

A Deployment Pipeline is a series of steps that an application follows from code changes to deployment.

It helps automate the complete process of building, testing, releasing, and deploying applications.

### Main Parts of a Deployment Pipeline

**1. Automated Build**

The application is built automatically whenever new code changes are pushed.

**2. Testing**

The application is tested to find bugs and errors before deployment.

**3. Automated Deployment**

The application is automatically deployed to the required environment.

**4. Release**

A new version of the application is prepared and made available for deployment.

**5. Rollback**

Rollback means going back to the previous working version if a new deployment creates problems.

**6. Monitoring**

Monitoring means continuously checking whether the application is working properly.

For example:
- Is the application running?
- Is the server working?
- Is CPU usage normal?
- Are users getting errors?
- Is the application responding correctly?

### Deployment Pipeline Flow

```text
Code Changes
     |
     v
   Build
     |
     v
   Testing
     |
     v
 Security Checks
     |
     v
  Deployment
     |
     v
  Monitoring
     |
     v
  Application Working?
     |
  -------------
  |           |
 Yes          No
  |           |
Continue    Rollback
```

---

## 6. Five Different Environments in DevOps

An environment is a separate place where an application is developed, tested, prepared, or run.

In software development, we use different environments to avoid testing unfinished code directly in the live application.

The five environments covered in this lecture are:

1. DEV
2. QA
3. PPD
4. PROD
5. DR

### 1. DEV — Development Environment

DEV stands for Development Environment.

This is where developers write code, make changes, add new features, and fix bugs.

Example:

A developer is creating a login page. They first write and test the code in the DEV environment.

**Purpose:** Develop and make changes to the application.

### 2. QA — Quality Assurance Environment

QA stands for Quality Assurance.

This environment is used to test the application and find bugs before releasing it.

Testers check whether the application is working correctly.

Example:

After the login page is developed, the QA team tests:

- Is the login working?
- Are incorrect passwords rejected?
- Are error messages displayed correctly?
- Is the application working as expected?

**Purpose:** Find bugs and check application quality.

### 3. PPD — Pre-Production Environment

PPD stands for Pre-Production.

It is an environment used before production deployment.

It is usually configured to be as close to the production environment as practical.

The team performs final checks before releasing the application to real users.

Example:

Before releasing a new application version, the team deploys it to PPD to verify that everything works correctly.

**Purpose:** Perform final checks before production release.

### 4. PROD — Production Environment

PROD stands for Production Environment.

This is the live environment where the actual application runs and real users access it.

Example:

When you open a shopping website and purchase something, you are using its production environment.

**Purpose:** Run the live application for real users.

### 5. DR — Disaster Recovery Environment

DR stands for Disaster Recovery.

It is used to help restore application services when a serious problem affects the main production environment.

For example:

If the production server becomes unavailable because of a major failure, the organization can use its disaster recovery setup to restore services.

DR may include:
- Backup systems.
- Data backups.
- Recovery infrastructure.
- Replicated databases.
- Recovery procedures.

**Purpose:** Recover application services after a major failure or disaster.

### Complete Environment Flow

```text
DEV
 |
 | Development
 v
QA
 |
 | Testing
 v
PPD
 |
 | Final Checks
 v
PROD
 |
 | Live Application
 v
DR
 |
 | Disaster Recovery
```

**Important:** DR is not normally the next stage after PROD. It is a separate recovery environment or setup that supports production when needed. Also, not every company uses exactly these five environments.

### Quick Comparison

| Environment | Main Purpose |
|---|---|
| DEV | Write and develop code |
| QA | Test application and find bugs |
| PPD | Perform final checks |
| PROD | Run application for real users |
| DR | Recover services after disasters |

---

## 7. Benefits of DevOps

DevOps provides many benefits to software development teams and organizations.

### 1. Time Saved

Automation reduces repetitive manual work.

Tasks such as building, testing, and deployment can be performed automatically.

This saves time and allows engineers to focus on more important work.

### 2. Early Bug Detection

Automated testing helps find bugs and errors early in the development process.

Fixing problems early is usually easier and less expensive than fixing them after production deployment.

### 3. Increased Collaboration

DevOps brings development and operations teams together.

Both teams share information, solve problems, and work toward the same goals.

This improves communication and teamwork.

### 4. Improved Quality

Automated testing, code reviews, and security checks help improve application quality.

They reduce the chances of releasing applications with errors.

### 5. Agility and Flexibility

DevOps helps teams respond quickly to new requirements and changes.

Developers can release updates more frequently and improve applications based on user feedback.

### Summary of Benefits

| Benefit | Meaning |
|---|---|
| Time Saved | Less manual work and faster delivery |
| Early Bug Detection | Find problems before production |
| Increased Collaboration | Better teamwork between Dev and Ops |
| Improved Quality | More reliable applications |
| Agility & Flexibility | Respond quickly to changes |

---

## 8. Quick Revision — Day 01

| Topic | Simple Definition |
|---|---|
| DevOps | Bringing Development and Operations together |
| Development | Writing and updating application code |
| Operations | Building, testing, deploying, and managing applications |
| CI | Regularly integrating and automatically checking code changes |
| Continuous Delivery | Preparing software for release with manual production approval |
| Continuous Deployment | Automatically deploying validated changes to production |
| Deployment Pipeline | A series of automated software delivery steps |
| Rollback | Returning to a previous working version |
| Monitoring | Checking application health and performance |
| DEV | Development environment |
| QA | Testing environment |
| PPD | Environment for final checks before production |
| PROD | Live application environment |
| DR | Disaster recovery environment |

---

## 9. Active Recall — Test Your Understanding

Try answering these questions without looking at the notes.

1. What is DevOps?
2. What is the difference between Development and Operations?
3. What does CI/CD stand for?
4. What is Continuous Integration?
5. What happens when a developer pushes code to a shared repository?
6. What is the difference between Continuous Delivery and Continuous Deployment?
7. What is a Deployment Pipeline?
8. What is Rollback?
9. What is Monitoring?
10. What is the purpose of the DEV environment?
11. Why do we need a QA environment?
12. What is the difference between PPD and PROD?
13. What is the purpose of DR?
14. How does DevOps save time?
15. Why is early bug detection important?

---

## Day 01 — Final Takeaway

Remember these five important things:

1. **DevOps:** Takes code from development to production through collaboration and automation.
2. **CI:** Automatically checks code changes when developers integrate their work.
3. **CD:** Prepares software for release or automatically deploys it to production.
4. **Environments:** DEV, QA, PPD, PROD, and DR serve different purposes.
5. **Benefits:** DevOps saves time, finds bugs early, improves teamwork, and increases software quality.

**DAY 01 COMPLETED — DEVOPS FUNDAMENTALS & CI/CD**