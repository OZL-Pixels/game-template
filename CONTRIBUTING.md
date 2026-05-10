# Contributing Guidelines

Thank you for contributing to the Tower Defense project.  
This document outlines the workflow and expectations for all collaborators.

---

## 🔀 Branching Workflow

### main
- Stable, production-ready.
- Do not commit directly.

### develop
- Integration branch.
- All features merge here first.

### feature/*
- Create from develop.
- One branch per task.
- Naming: feature/<task-name>

Example:
feature/player-movement

---

## 🧩 Unity Workflow

### Before committing:
- Save scene
- Save project
- Ensure no console errors
- Ensure no missing references

### Files to commit:
- Assets/
- Packages/
- ProjectSettings/
- UserSettings/
- docs/

### Files NOT to commit:
- Library/
- Temp/
- Logs/
- obj/
- Builds/

---

## 📝 Commit Messages
Use clear, descriptive messages:

- "Add enemy pathfinding"
- "Fix projectile collision"
- "Refactor tower placement logic"

---

## 🔁 Pull Requests
All PRs must:
- Target develop
- Pass play-test
- Have no console errors
- Be reviewed by at least one team member

---

## 🧹 After Merge
Delete your feature branch:
git branch -d feature/<name>
git push origin --delete feature/<name>

---

## 🛠 Tools
- Unity 2022.3.x LTS
- Git + Git LFS
- GitHub (OZL-Pixels org)

---

## 🙌 Thank You
Your contributions help keep the project clean, stable, and professional.
