---
description: Create a new Kinotic application end to end
---

Before anything else, run the plugin update check in the `create-app` skill's `references/plugin-version.md`. A new application's project has no upgrades to apply.

Create a new Kinotic application by following the workflow in the kinotic `create-app`
skill exactly: help the user sign up for Kinotic OS (or sign in) and connect its MCP
server (`kinotic-os`, or `kinotic-local` for a local Kinotic), create the Application, ask
the user how people sign in to it and set up the sign-in providers they pick (the skill's
**Sign-in providers** section), create its first Project, handle repository provisioning (and GitHub linking on Kinotic Cloud),
clone the repository with a Kinotic token, verify the scaffold, then build the app in
stages as the skill's **Building the app in stages** section says: entities first, services
next (only if the app needs them), the UI last. Show the user the plan before writing code,
and end every stage with a commit and a push, confirming with `Project Service Find
Deployment` that the deployment's `state.observed` reached `RUNNING` at the pushed commit
before starting the next stage. Never build the whole app before the first commit, and tell
the user what each stage added and what comes next. The scaffold has no microservice;
when the project has one, check it with `Microservice Deployment Service Find All For
Project` and report any failureMessage. On Kinotic Cloud, tell the user before
planning that it is the free beta and what its limits are, as the skill's Step 1 says. If a
step or a deployment fails with a message about the Kinotic beta cloud, explain the beta
limits as the skill's **Beta limits** section says.
A running VM is not proof the service answers: verify an application operation through
its public interface when one exists. Follow the deploying skill's superseded-push handling.

Use `$ARGUMENTS` as the application name if provided; otherwise ask the user for a name
and a one-line description before starting.
