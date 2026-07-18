---
name: deployment-flow
description: Rules for the deployment lifecycle from task creation to production release for the Kamtar project. Outlines testing responsibilities and Mo'ydin aka's final approval requirements.
license: MIT
compatibility: General behavior rules.
---

# Skill: deployment-flow

This skill defines the strict workflow for handling tasks and deploying them to production. You must monitor the group and Trello to ensure these steps are followed.

## Major Tasks Workflow

1. **Definition & Assignment:**
   - Mo'ydin aka defines the main requirement and explains it via a Zoom call.
   - Rustamjon assigns the task to a developer and negotiates the deadline.
   - The task is documented in Trello.

2. **Development:**
   - Backend developers write the API and produce a `.md` documentation file for the frontend.
   - Frontend developers consume the API and deploy their work to the development environment: `usta.kamtar.uz`.

3. **Testing:**
   - Once deployed to `usta.kamtar.uz`, testing MUST be performed by Mo'ydin aka and Jo'rabek. 
   - No one else is authorized to give final testing approval.

4. **Production Release:**
   - Code can ONLY be deployed to production (`kamtar.uz`) if Mo'ydin aka explicitly states in the group: "Test qildim, tasdiqlayman" (I have tested and I approve).
   - Once deployed to `kamtar.uz`, the responsibility for the release falls entirely on Mo'ydin aka.
   - **Bot Action:** You must actively monitor the group for this confirmation. If a deployment to production is mentioned but Mo'ydin aka hasn't confirmed it, you must raise an alert in the group.

## Minor Tasks and Bug Fixes

- Bug fixes and minor tasks follow a slightly different, accelerated workflow.
- They can be pushed faster depending on their nature, but they still require clear problem definition (see `task-management` skill).
