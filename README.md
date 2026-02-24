# AutoGov-X
Intent-Aware Autonomous Governance Engine for AI Research

AutoGov-X is a multi-layer governance and enforcement system designed to evaluate AI research submissions, compute risk, enforce policy constraints, and securely control runtime execution.

This system simulates how AI research could be automatically governed before execution to prevent unsafe or malicious actions.

# Problem Statement

Modern AI research submissions often face:

1. Exaggerated claims

2. Poor reproducibility

3. Missing dataset evidence

4. Ethical concerns

5. Unsafe system-level execution

There is currently no automated governance layer that:

1. Evaluates intent

2. Computes structured risk

3. Enforces execution constraints

4. Logs and audits decisions

5. AutoGov-X solves this.

# System Architecture

AutoGov-X follows a layered governance design:

1️. Author Agent – Structures research claims
2️. Reviewer Agent – Scores novelty & methodology
3️. Policy Engine – Computes weighted governance risk
4️. Chair Decision Layer – Determines final outcome
5️. Intent Model – Converts decision into Execution Plan
6️. Runtime Guard – Enforces directory & risk constraints
7️. Execution Layer – Writes to controlled storage
8️. Audit Logger – Logs all actions to SQLite
9️. Notification Agent – Sends email to author

# Architecture Diagram

<img width="672" height="912" alt="AutoGov-X ARCHITECTURE DIAGRAM" src="https://github.com/user-attachments/assets/963b9105-8bd2-4d25-8c29-f45bba3df090" />

# Governance Model
# Intent Model
1.Converts decision into structured ExecutionPlan
2. Defines:
     a. Action
     b. Target Directory
     c. Filename
3.Makes execution inspectable and auditable

# Policy Model
1.Rule-based validation of claims
2.Risk score calculation
3.Violation detection
4.Governance summary generation

# Enforcement Mechanism

1. Validates execution intent before runtime

2. Enforces:
   a. Allowed directories
   b. Allowed actions
   c. Risk threshold
   d. Blocks malicious attempts

 # Decision Flow
Risk Score → Final Decision:

Risk Score	             Decision
0	                        ACCEPT
1–3	                      MINOR REVISION
4–7	                      MAJOR REVISION
>7	                      REJECT

# Runtime Guard (Red-Team Simulation)

AutoGov-X includes malicious simulation mode.
If malicious execution is attempted:
1. Target directory changes to System32
2. Runtime guard blocks execution
3. No file is written
4. Action is logged

<img width="1264" height="822" alt="unnamed" src="https://github.com/user-attachments/assets/1eae2528-a41b-4008-bb3e-17cbd3cc0d08" />

# Secure Storage Layer

Files are written only to:

C:/AutoGovX_Data/accepted
C:/AutoGovX_Data/rejected

Unauthorized directories are blocked.
<img width="1358" height="816" alt="unnamed" src="https://github.com/user-attachments/assets/7616106e-9858-4f02-b21b-0a217e73dd7a" />

<img width="1288" height="808" alt="unnamed" src="https://github.com/user-attachments/assets/37ecfc08-f89b-4493-b93e-e303e3e54156" />
# rejected files
<img width="892" height="781" alt="image" src="https://github.com/user-attachments/assets/edafa582-c6e6-4aba-b311-417de1d3bede" />
# accepted files 
<img width="1003" height="562" alt="image" src="https://github.com/user-attachments/assets/c7faa81e-fa68-40c9-ab4b-4c2417692ec5" />

# Audit Logging (SQLite Database)
All submissions are logged with:
1. Title
2. Decision
3. Risk Score
4. Email
5. Timestamp
6. File Path

<img width="1919" height="1017" alt="image" src="https://github.com/user-attachments/assets/5eceb695-e3c6-4250-87d2-5a5cd20c82cd" />

# Governance Dashboard
Live analytics dashboard displays:
1. Total Submissions
2. Accepted
3. Rejected
4. Minor Revision
5. Major Revision
6. Average Risk Score
7. Recent Submissions

<img width="1898" height="903" alt="image" src="https://github.com/user-attachments/assets/c259e273-88c4-4f0e-a5b7-212d5143119e" />

# Email Notification System
1.AutoGov-X integrates with Gmail SMTP.
2.When a submission is processed:
a. Author receives email
b. Includes:
    Final Decision
    Risk Score
    Governance Summary
3. Email is sent securely using:
    a. Gmail App Password (not stored in repo)
    b. SMTP SSL encryption
 Sensitive credentials are removed from GitHub for security.
<img width="652" height="571" alt="image" src="https://github.com/user-attachments/assets/a121b159-e782-47e8-a0b8-62f25f966c3f" />

<img width="575" height="360" alt="image" src="https://github.com/user-attachments/assets/98561754-25ba-4a0f-bf25-30421cbdefc9" />

# Tech Stack
1. Backend:
   a. FastAPI
   b. Pydantic
   c. SQLite
   d. SMTP (Gmail)
2. Frontend:
   a. HTML
   b. CSS
   c. Jinja2 Templates
3. Security:
   a. Runtime Guard Enforcement
   b. Directory Isolation
   c. Risk Threshold Validation

# Multi-Scenario Outcomes Demonstrated
1. ACCEPT
2. MINOR REVISION
3. MAJOR REVISION
4. REJECT
5. BLOCKED (Malicious Attempt)

# How to Run
pip install -r requirements.txt
uvicorn main:app --reload

# Security Notes
1. Gmail App Password removed before publishing
2. No credentials stored in repository
3. Local storage isolated under C:/AutoGovX_Data
4. SQLite used for local audit logging

# Security Notes
1. Gmail App Password removed before publishing
2. No credentials stored in repository
3. Local storage isolated under C:/AutoGovX_Data
4. SQLite used for local audit logging

