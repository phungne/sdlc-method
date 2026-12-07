# Using BMad in the Bean Group workspace

Open `bean-group/bmad/` in VS Code and start Codex or Copilot from that folder. It contains the shared skills, Copilot instructions, skill lockfile, and BMad configuration. Invoke `$bmad` from there. If your editor session needs access to the sibling `knowledge/` and `projects/` folders, add them to the workspace and keep `bmad/` as the working directory for BMad commands.

Name the target project, goal, and permitted scope. From `bmad/`, use paths such as `../projects/game-topup` and `../knowledge`. Run application build and test commands from the app's own directory.

Follow the [delivery gates](../bmad/core/delivery.md) for application development, use the [shared engineering knowledge index](README.md), and keep feature evidence in the owning app. Use [Top War knowledge](../projects/topwar/knowledge/) for gameplay and advice.
