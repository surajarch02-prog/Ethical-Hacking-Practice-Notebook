# 05. Rules, Documentation & Progress Tracking

Document: Ethical Hacking — Learning & Practice Journal\
Purpose: Establish the authorization, safety, evidence, documentation, progress and completion standards that govern all learning and practical activities in this journal.

---

## 1. Core Operating Principles

All learning and practical activities must follow these principles:

1. Authorization First: No security testing without valid permission and a clearly defined scope.
2. Safety Before Execution: Protect systems, networks, data, accounts and services from unnecessary risk.
3. Evidence Before Conclusions: Technical claims must be supported by observable and reproducible evidence.
4. Understand Before Executing: Tools, commands, parameters and expected effects must be understood before use.
5. Document as You Work: Record relevant actions, results, errors and decisions throughout the activity.
6. Verify Before Marking Complete: A task is not complete merely because a command ran or a tool produced output.
7. Continuous Improvement: Review mistakes, improve technical understanding and measure practical capability.

**Controlling Principle:** No authorization, no testing. No evidence, no verified claim. No verification, no completion.

---

## 2. Authorization & Scope Rules

### 2.1 Authorized Testing Environments

Practical security activities may be conducted only in the following environments:

- Personally owned systems, devices and networks under my control.
- Intentionally vulnerable training platforms and authorized learning laboratories.
- Virtual machines, containers and isolated test environments created for practice.
- Systems for which explicit permission has been provided by the owner or authorized representative.
- Bug bounty or vulnerability disclosure program targets, strictly within their published scope and rules.

### 2.2 Authorization Requirements

Before testing a real system or network, establish and document:

- Identity of the system or asset owner.
- Evidence of authorization or applicable published testing policy.
- Exact in-scope IP addresses, domains, applications, APIs or devices.
- Out-of-scope assets and third-party dependencies.
- Permitted testing techniques and prohibited activities.
- Testing period, applicable rate limits and operational restrictions.
- Data handling, reporting and disclosure requirements.
- Emergency contact or stop procedure, where applicable.

Authorization must cover the actual asset and activity being tested. Permission to test one domain, device or application does not automatically authorize testing related infrastructure, third-party services or other systems.

### 2.3 Prohibited Activities Without Explicit Authorization

The following activities are prohibited against systems outside an authorized scope:

- Unauthorized scanning, enumeration or vulnerability testing.
- Exploitation or attempts to obtain unauthorized access.
- Password attacks, credential testing or account manipulation.
- Denial-of-service or resource-exhaustion testing.
- Social engineering, phishing or impersonation.
- Accessing, modifying, downloading or disclosing other people's data.
- Persistence, lateral movement or destructive actions.

A public-facing service is not automatically an authorized testing target. A vulnerability disclosure policy or bug bounty program must be read and followed in full.

### 2.4 Scope Change and Stop Conditions

Testing must stop when:

- Authorization is missing, unclear, expired or revoked.
- An asset is found to be outside the approved scope.
- Unexpected access to sensitive or personal information occurs.
- Testing causes unexpected service degradation or disruption.
- The activity behaves differently from the approved test plan.
- A safety, privacy or operational concern is identified.

Do not expand the scope independently. Obtain fresh authorization before continuing.

---

## 3. Lab Safety & Environment Management

### 3.1 Laboratory Preparation

Before practical execution:

- Identify the purpose and expected outcome of the exercise.
- Confirm that the environment is isolated or appropriately authorized.
- Record the operating system, relevant software and tool versions.
- Check network configuration and connectivity boundaries.
- Identify possible operational and data-loss risks.
- Create a backup or snapshot when appropriate.
- Confirm a recovery procedure before performing potentially disruptive operations.

### 3.2 Isolation and Safety Controls

Where applicable:

- Use dedicated virtual machines, containers or test networks.
- Avoid unnecessary connections between laboratory and personal environments.
- Do not expose intentionally vulnerable services to public networks.
- Use test accounts and synthetic data instead of real credentials or personal information.
- Apply least-privilege access.
- Restrict network access to the required laboratory targets.
- Avoid running untrusted tools or scripts on important systems.

### 3.3 Change and Recovery Rules

Any operation that can modify configurations, files, databases, permissions, services or network settings must be assessed before execution.

Destructive, irreversible, production-impacting or high-risk operations require explicit approval and a suitable recovery plan.

Do not use a destructive command merely to save time. Preserve the original environment and evidence whenever practical.

### 3.4 Stop and Recovery Procedure

If unexpected behavior occurs:

1. Stop the activity safely.
2. Avoid further changes that could increase the impact.
3. Record the observed condition and relevant output.
4. Preserve available logs and evidence.
5. Assess whether restoration is required.
6. Resume only after the cause and safety conditions are understood.

---

## 4. Evidence Management

### 4.1 Evidence Collection Standards

Evidence must be collected from actual execution, observation or a clearly identified source.

Acceptable evidence may include:

- Terminal output and command results.
- Screenshots of relevant application or tool activity.
- Application, operating system and network logs.
- Configuration files and test data.
- HTTP requests and responses from authorized testing.
- Packet captures from an authorized laboratory.
- Tool-generated reports and exported results.
- Relevant source files, scripts and configuration versions.

AI-generated explanations, suggested commands and hypothetical outputs are not execution evidence.

### 4.2 Evidence Identification

Each practical activity should have a unique activity or lab identifier.

Evidence records should include, where applicable:

- Evidence ID.
- Activity or assignment ID.
- Collection date and time, including timezone.
- Source system or laboratory environment.
- Tool and version used.
- Command, action or collection method.
- Original file name and format.
- Description of what the evidence demonstrates.
- Relevant limitations or missing information.

### 4.3 Evidence Integrity

For important files and exported evidence:

- Preserve the original evidence where practical.
- Use SHA-256 hashes to verify file integrity.
- Record the hash at collection time.
- Recalculate and compare the hash after copying or transferring evidence.
- Store hash records separately from the evidence when practical.
- Document any conversion, editing, redaction or other modification.
- Never present an edited screenshot or altered output as an untouched original.

A matching hash supports file-integrity verification; it does not independently prove that the original evidence is authentic or that its interpretation is correct.

### 4.4 Evidence Confidentiality

Evidence must not expose:

- Passwords, API keys, authentication tokens or session cookies.
- Private keys or other credentials.
- Personal information belonging to other people.
- Confidential business information.
- Sensitive internal network or infrastructure details that should not be public.

Sensitive evidence must be securely stored and access restricted.

### 4.5 Evidence Publication

Before publishing evidence to a public GitHub repository:

1. Review every file for private and sensitive information.
2. Remove or redact secrets and personal data.
3. Verify that screenshots and logs do not reveal unintended information.
4. Confirm that the evidence is permitted to be shared.
5. Keep private originals separate from sanitized public copies.
6. Record when evidence has been sanitized.

Public documentation must never be treated as permission to disclose confidential evidence.

**Evidence Rule:** Preserve what happened, identify where it came from, protect its integrity and disclose only what is authorized.

---

## 5. Documentation Standards

### 5.1 Standard Activity Record

Every substantial learning topic, practical exercise or assignment should document the following:

| Field | Required Information |
|---|---|
| Activity ID | Unique identifier |
| Topic | Subject or technical area |
| Objective | What the activity is intended to achieve |
| Authorization | Applicable permission and scope |
| Environment | System, OS, network and lab details |
| Research | References and technical background |
| Tools | Tool names and versions |
| Procedure | Actions and commands performed |
| Expected Result | Expected technical behavior |
| Actual Result | What actually happened |
| Evidence | Screenshots, logs, outputs and files |
| Analysis | Technical explanation of the result |
| Verification | How the result was checked |
| Limitations | Errors, assumptions or unresolved issues |
| Lessons Learned | Knowledge and skills gained |
| Final Status | Verified status of the activity |

Not every field will apply to every theoretical exercise. Inapplicable fields should be identified rather than filled with invented information.

### 5.2 Command Documentation

For important commands, record:

- Complete command.
- Purpose of the command.
- Explanation of important options and parameters.
- Target or input.
- Expected behavior.
- Actual output.
- Potential risks or side effects.
- Verification method.

Commands copied from AI, documentation or online sources must be reviewed before execution.

### 5.3 Research Source Standards

Prefer publicly available, technically authoritative sources:

1. Official standards and government publications.
2. Official vendor documentation.
3. Recognized security frameworks and project documentation.
4. Reputable technical research and security advisories.
5. Peer-reviewed publications and established educational resources.
6. Community discussions as supplementary material.

For important technical claims, record the source title, organization or author, URL, publication or update date where available, and the date accessed.

Distinguish between confirmed facts, personal observations, hypotheses and unverified assumptions.

### 5.4 AI-Assisted Work Documentation

AI may assist with:

- Research and concept explanations.
- Learning plans and technical preparation.
- Tool and command suggestions.
- Troubleshooting and error analysis.
- Reviewing findings and documentation.
- Explaining alternative approaches.

However:

- AI output must be independently checked.
- Commands must be understood before execution.
- AI-generated output must not be presented as actual terminal output.
- Important AI-assisted decisions should be identified in the activity record.
- The learner remains responsible for authorization, execution, safety and verification.

---

## 6. Progress Tracking

Progress will be measured through demonstrated knowledge and practical capability, not merely the number of completed topics or commands.

### 6.1 Progress Categories

Track the following dimensions:

1. Knowledge: Understanding of concepts, terminology and technical principles.
2. Practical Skill: Ability to perform the relevant task correctly.
3. Technical Analysis: Ability to interpret output, identify errors and explain results.
4. Verification: Ability to confirm results using appropriate evidence.
5. Independence: Ability to plan and perform tasks without depending entirely on AI or step-by-step instructions.
6. Documentation: Ability to produce accurate, clear and reproducible records.
7. Efficiency: Ability to complete work with appropriate time and resource usage without sacrificing accuracy or safety.

### 6.2 Skill Independence Levels

| Level | Description |
|---|---|
| Level 1 — AI-Assisted | Uses AI for explanations, research, preparation and guided execution. |
| Level 2 — AI-Guided | Can understand, review and adapt suggestions, commands and technical decisions. |
| Level 3 — Independent | Can research, plan, execute, troubleshoot, analyze and verify the task independently. |

These levels describe demonstrated capability, not personal labels. A learner may operate at different levels in different technical domains.

### 6.3 Activity Status Definitions

Use only the following status values:

- NOT STARTED: Activity has not begun.
- IN PROGRESS: Work is currently underway.
- PASS: Defined objectives were achieved and supported by sufficient verification evidence.
- PARTIAL: Some objectives were achieved, but others remain incomplete.
- FAIL: The defined objective was not achieved or a test failed.
- BLOCKED: Work cannot safely or legitimately continue because of a dependency, authorization issue or technical restriction.
- NOT VERIFIED: An outcome was observed or claimed, but sufficient verification evidence is unavailable.

A tool reporting success does not automatically qualify an activity for PASS.

### 6.4 Progress Review

At suitable intervals, review:

- Topics completed and topics pending.
- Practical exercises completed.
- Knowledge gaps and recurring errors.
- Tasks that still require step-by-step assistance.
- Tasks successfully performed independently.
- Evidence and documentation quality.
- Research and execution time.
- Improvements in troubleshooting and technical understanding.

Efficiency must be evaluated alongside accuracy, safety and verification quality.

---

## 7. Completion Criteria

### 7.1 Topic Completion

A topic may be marked complete only when:

- Its learning objectives have been addressed.
- Core concepts can be explained in the learner's own words.
- Relevant technical terminology is understood.
- Important tools and commands can be explained.
- Practical work has been completed where applicable.
- Actual results have been analyzed.
- Important claims have been verified.
- Required evidence and documentation are available.
- Remaining limitations or knowledge gaps are recorded.

### 7.2 Practical Assignment Completion

A practical assignment requires:

1. A clearly defined objective.
2. Valid authorization and scope, where testing is involved.
3. A suitable and safe environment.
4. A documented execution procedure.
5. Actual execution results.
6. Relevant evidence.
7. Technical analysis.
8. Verification against the expected outcome.
9. A final status and lessons learned.

### 7.3 Independent Capability Completion

For a task designated as an independent-skill assessment, the learner must demonstrate the ability to:

- Understand the problem.
- Research relevant technical information.
- Identify an appropriate method and tools.
- Prepare and execute the task safely.
- Interpret actual results.
- Troubleshoot reasonable obstacles.
- Verify the outcome.
- Document the complete process.

AI may be used as a reference when permitted by the exercise, but the learner must demonstrate their own understanding and decision-making.

### 7.4 Overall Learning Progress

Completion of a learning phase does not automatically mean mastery of every topic in that phase.

A phase review must identify:

- Objectives achieved.
- Skills demonstrated.
- Practical exercises completed.
- Independent capabilities demonstrated.
- Remaining weaknesses.
- Topics requiring revision or further practice.

Unresolved gaps must remain visible in the progress record.

---

## 8. Main Learning Start Gate

Before beginning the main learning program, the following five-page foundation must be reviewed:

- [ ] Page 01 — Notebook Identity / Introduction
- [ ] Page 02 — Vision & Learning Objectives
- [ ] Page 03 — Master Learning Roadmap
- [ ] Page 04 — Learning Methodology
- [ ] Page 05 — Rules, Documentation & Progress Tracking

The main learning program may begin when:

- The five foundation pages have been reviewed and approved.
- The authorization and safety rules are understood.
- The documentation and evidence process is established.
- The progress-tracking method is ready to use.
- The initial learning environment is suitable for the planned activity.

This start gate confirms readiness to begin. It does not mean that every future laboratory, target or practical activity is automatically authorized.

---

## 9. Governing Rules

The following rules apply throughout this journal:

1. Authorization must precede security testing.
2. Scope must be respected at all times.
3. Laboratory safety must not be compromised for speed.
4. Evidence must represent actual observations.
5. Sensitive information must be protected.
6. Documentation must be accurate and reproducible.
7. AI-generated information must be verified.
8. Technical failures and incomplete results must be recorded honestly.
9. PASS must be supported by evidence.
10. No destructive or production-impacting operation without explicit approval.
11. Progress must reflect demonstrated capability.
12. Learning standards may be improved through review, without silently changing the approved learning framework.

---

## 10. Final Standard

Authorization defines what may be tested.\
Safety defines how it may be tested.\
Evidence establishes what actually happened.\
Documentation preserves what was learned.\
Verification establishes whether the result is trustworthy.\
Progress tracking measures what the learner can demonstrate.

### Final Principle

Learn Responsibly. Test Safely. Record Accurately. Verify Independently. Improve Continuously.

---

## Research References & Public Resources

1. NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment\
   https://csrc.nist.gov/pubs/sp/800/115/final

2. NIST SP 800-86 — Guide to Integrating Forensic Techniques into Incident Response\
   https://csrc.nist.gov/pubs/sp/800/86/final

3. NIST IR 8387 — Digital Evidence Preservation: Considerations for Evidence Handlers\
   https://csrc.nist.gov/pubs/ir/8387/final

4. NIST NICE Framework — Workforce Framework for Cybersecurity\
   https://www.nist.gov/itl/applied-cybersecurity/nice/nice-framework-resource-center

5. OWASP Web Security Testing Guide (WSTG)\
   https://owasp.org/www-project-web-security-testing-guide/

6. OWASP WSTG — Reporting Structure\
   https://wstg.owasp.org/latest/18-Reporting/01-Reporting_Structure/

7. CISA — Vulnerability Disclosure Policy Template\
   https://www.cisa.gov/vulnerability-disclosure-policy-template

8. FIRST — Common Vulnerability Scoring System (CVSS) v4.0\
   https://www.first.org/cvss/v4-0/

9. PortSwigger — Web Security Academy\
   https://portswigger.net/web-security

10. PortSwigger — Web Security Academy Learning Paths\
    https://portswigger.net/web-security/learning-paths

**Reference Note:** These resources provide technical guidance and learning frameworks. They do not replace applicable law, written authorization, contractual requirements or the rules of a specific testing program. NIST SP 800-115 and SP 800-86 are foundational publications; consult current policies and applicable guidance alongside them.
