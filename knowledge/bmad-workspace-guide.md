# Using BMad in the Bean Group workspace

Open the `bean-group/` repository root in VS Code so GitHub Copilot can discover the shared skills in `.agents/skills/` and load `.github/copilot-instructions.md`. In Copilot Chat, select `/bmad` from the slash-command menu. Use `$bmad` in Codex.

Run BMad commands with `bmad/` as the working directory and BMad project root, and resolve skill paths from the repository root under `.agents/skills/`. The shared configuration is `bmad/_bmad/config.toml`, and planning artifacts go under `bmad/output/`.

Name the target project, goal, and permitted scope. From `bmad/`, use paths such as `../projects/game-topup` and `../knowledge`. Run application build and test commands from the app's own directory.

Follow the [delivery gates](../bmad/core/delivery.md) for application development, use the [shared engineering knowledge index](README.md), and keep feature evidence in the owning app. Use [Top War knowledge](../projects/topwar/knowledge/) for gameplay and advice.
