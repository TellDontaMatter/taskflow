# TaskFlow

Lightweight workflow builder. Create a project, set a goal, and get a structured path from concept to completion.

## Live

Once GitHub Pages is enabled:  
**https://telldontamatter.github.io/taskflow/**

## What it does

- Create projects with a clear goal
- Auto-generate a 6-phase workflow (Clarify → Research → Design → Build → Validate → Finish)
- Light keyword adaptation for apps, content, or business goals
- Check off steps with progress tracking
- Link any project directly to its GitHub repo (`owner/repo`)
- Everything persists in the browser (localStorage)

## Use

1. Open `index.html` (or the Pages URL)
2. Click **+ New Project**
3. Enter name, goal, and optional GitHub repo
4. Work the generated steps
5. Export JSON and drop it into `projects/` to keep the repo as source of truth

## Automation

- **GitHub Action** (`.github/workflows/validate-projects.yml`) runs on every push/PR that touches project JSON and validates syntax + required fields (`name`, `goal`, `phases`).
- **Local pre-commit hook** lives in `.githooks/`. To enable it after cloning:
  ```bash
  git config core.hooksPath .githooks
  chmod +x .githooks/pre-commit
  ```

## Stack

Single-file HTML + CSS + vanilla JS. No build step. No dependencies.

## License

MIT