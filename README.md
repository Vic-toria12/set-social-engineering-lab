# Explore the Social Engineer Toolkit (SET) Lab

## Project overview
This repository organizes the **Explore the Social Engineer Toolkit Lab** activity into a repeatable, evidence-based workflow.

The lab explores SET's menus and demonstrates, in an isolated and explicitly authorized Kali/DVWA virtual environment, why cloned login pages and social-engineering techniques create credential-exposure risks.

> **Safety boundary:** Run this activity only in the course-provided virtual lab with written authorization. Use only the designated DVWA target and synthetic test credentials. Do not clone public websites, send phishing links to real people, collect real credentials, or expose the lab service to the internet.

## Objectives
- Launch SET and review its menu structure.
- Identify the relevant social-engineering attack-vector categories.
- Observe the credential-harvesting risk in the controlled DVWA exercise.
- Record what information a login form can expose.
- Explain how an ethical tester documents the risk and recommends controls.

## Lab requirements
- Course-provided Kali Linux VM.
- Course-provided DVWA VM reachable only on the isolated lab network.
- Permission to perform the exercise.
- Screenshot utility and a text editor.
- No real user accounts or passwords.

## Repository structure
```text
.
├── README.md
├── commands/
│   └── command-reference.md
├── docs/
│   ├── activity-workflow.md
│   ├── questions-and-answers.md
│   └── remediation-guidance.md
├── evidence/
│   ├── README.md
│   ├── findings-template.md
│   └── evidence-log.csv
├── notes/
│   └── lab-notes.md
├── reports/
│   └── report-template.md
├── screenshots/
│   ├── README.md
│   └── .gitkeep
└── .gitignore
```

## Workflow
1. Read `docs/activity-workflow.md` and confirm the lab is isolated.
2. Start the course VMs and verify that the DVWA host is reachable.
3. Explore SET menus only; record observations in the worksheet.
4. Complete the controlled DVWA demonstration using synthetic values only, following instructor-approved lab instructions.
5. Capture screenshots with sensitive values masked.
6. Complete `docs/questions-and-answers.md`.
7. Document the risk and mitigations in `evidence/findings-template.md`.
8. Review `docs/remediation-guidance.md`.
9. Commit the completed report and sanitized evidence to GitHub.

## Evidence naming
Use names such as:
- `01-kali-and-lab-network.png`
- `02-set-main-menu.png`
- `03-set-social-engineering-menu.png`
- `04-set-website-attack-vectors.png`
- `05-dvwa-login-page.png`
- `06-lab-result-redacted.png`

Never commit passwords, tokens, session cookies, personal data, or unredacted credential-harvester output.

## GitHub quick start
From the project directory:

```bash
git init
git add .
git commit -m "Add SET lab workflow and evidence templates"
git branch -M main
git remote add origin https://github.com/<your-username>/<repository-name>.git
git push -u origin main
```

Replace the placeholders with your own GitHub username and repository name.

## Completion checklist
- [ ] Lab authorization and isolation confirmed.
- [ ] SET menus explored and observations recorded.
- [ ] Worksheet questions answered.
- [ ] Screenshots captured and redacted.
- [ ] Findings and remediation documented.
- [ ] No real credentials or secrets included.
- [ ] README and evidence reviewed before publishing.
