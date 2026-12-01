---
name: jira-project-guard
description: Guardrail for all Jira ticket creation across repositories in C:\Users\zohai\Documents\GitHub. Use before creating or adding any Jira ticket to verify that a matching Jira project already exists, and block ticket creation when no project exists in Jira.
---

# Jira Project Guard

This skill applies to **all projects and repositories under `C:\Users\zohai\Documents\GitHub`**.

## Mandatory Pre-Check Before Creating Any Jira Ticket

1. **List existing Jira projects (spaces) first:**
   - Run `twg jira space list` (with `TWG_AGENT_DEFAULTS=1`) to retrieve the current Jira projects on the configured site.
2. **Match the repository to a Jira project:**
   - Verify that a Jira project explicitly exists for the target repository/project in `C:\Users\zohai\Documents\GitHub` (e.g., `RES` for `respondly`, `RS` for `Respondium`, `MAP` for `MaxiPulse`, `MSO` for `MaxiStudio`, `IN` for `InstaGene`, `TUB` for `Tubely`).
3. **Hard Stop when no Jira project exists:**
   - **NEVER** create or add a Jira ticket for any repository/project that does **not** have a matching project in Jira.
   - **NEVER** file tickets into an unrelated Jira project as a fallback.
   - **NEVER** guess/invent a project key or auto-create a new Jira project unless the user explicitly asks to create that project.
4. **What to do when blocked:**
   - Stop before any `jira workitem create` call.
   - Report to the user that no Jira project exists for `<repo-name>` in Jira, list the existing Jira projects, and ask whether they want to create a new Jira project first.
