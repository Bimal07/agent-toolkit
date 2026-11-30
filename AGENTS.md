# Repository conventions

- Put each skill in `skills/<name>/SKILL.md`. Use a lowercase kebab-case directory name that matches the frontmatter `name`, and include a `description` that explains when the skill applies.
- Keep the skill's entry point and supporting files together. Reference supporting files with paths relative to the skill.
- Document required tools and accounts. Ask the user for personal inputs at run time. Keep credentials, resumes, profile pointers, and private exports out of tracked files.
- For plugins and MCP servers, follow the target client's or protocol's manifest and configuration conventions. Include installation and verification steps with each entry.
- Add new entries to the root README and check that its relative links resolve.
