# Listing Writ in Cursor's marketplace and OpenAI's plugin directory

> Date: 2026-12-05. For roadmap bet 3, one-step install on every target.

## Question

What does each directory need before Writ can be listed, what can be prepared in this repository, and what only the maintainer can do with their own accounts?

## Answer

Both directories take Writ as it is: a folder of skills with no server. Each needs a logo and a few listing fields, which are now in the plugin folder. Submission itself, and every later update, goes through a form tied to the maintainer's account, and both are reviewed by hand with no published timeline.

Codex CLI does not need a listing to install in one step. It already installs Writ from this repository with `codex plugin marketplace add sellke/writ`, checked at 1.0, so the README now says so.

## Cursor (renamed Grok Build on 2026-11-30)

Cursor's docs now redirect to docs.grok.com and call the product Grok Build. The paths, the `.cursor-plugin/` folder, and cursor.com/marketplace keep the old name.

- **What it reads:** `.cursor-plugin/plugin.json` in the plugin folder and `.cursor-plugin/marketplace.json` at the repository root. Both already exist. `name` is the only required field. `logo` is optional; a committed file named by a relative path is preferred. Added: `"logo": "assets/logo.svg"`.
- **Checklist** (Plugins reference): valid manifest, unique kebab-case name, a clear description, valid frontmatter on every component, logo committed with a relative path, a README, relative paths only, tested locally, a marketplace file for repositories that hold several plugins. Writ meets each item.
- **Rules:** plugins must be open source. Every plugin and every update is reviewed by hand. A listing is pinned to one commit and does not follow pushes; an update means asking the team to re-sync (one forum thread, October 2026, staff answer).
- **Submit:** the repository URL at https://cursor.com/marketplace/publish. There is no status page; the team answers by email. Forum threads from August to October 2026 report submissions waiting weeks with no reply.
- **Faster, unofficial path:** cursor.directory, a community directory the maintainer manages directly. Staff recommend it for most plugins. A listing there shows only on cursor.directory, not inside the editor's marketplace.
- **No individual install from a git URL:** only a team admin can import a repository as a team marketplace. So for individuals, `install.sh` stays the Cursor path until the listing is live.

## ChatGPT and Codex (one shared directory)

- **What it reads:** a ZIP with one top-level folder. The root `plugin.json` (the Agent Plugins format Writ already uses) with listing fields under `extensions.com.openai.interface`. That block is now in `plugins/writ/plugin.json`: display name, a short description of 30 characters or fewer, a long description, developer name, category `Productivity`, capabilities, website and support links, three starter prompts, brand color, `composerIcon` and `logo`.
- **Skills-only plugins** skip the demo video, the test cases, and the privacy and terms links that a plugin with a server needs. Each `SKILL.md` needs `name` and `description` (1,024 characters or fewer), and `plugin:skill` must be 64 characters or fewer. Writ passes.
- **Icons:** square PNG, JPEG, WebP, or SVG, at least 48 pixels, under 5 MiB, path starting `./`. `assets/logo.svg` is a 512 square with a viewBox.
- **Build the ZIP:** `git archive --format=zip --prefix=writ/ -o /tmp/writ-openai.zip HEAD:plugins/writ` (also in AGENTS.md). It holds one folder, `writ/`.
- **Rules:** every plugin passes OpenAI review. Each package update (skills, metadata, assets) is a new ZIP and a new review. Only one review at a time. After approval the maintainer chooses when to publish.
- **Submit:** https://platform.openai.com/plugins → Create plugin → Skills only → upload the ZIP, fix any scan findings, fill in review details, attest, submit.

## Steps only the maintainer can do

1. Look at `plugins/writ/assets/logo.svg` and replace it if it is not the mark they want. Both directories show it.
2. OpenAI: in the organization that will own the listing, be an owner or have Apps Management write access, and complete individual or business identity verification. The directory shows the verified name.
3. OpenAI: upload the ZIP at platform.openai.com/plugins, resolve findings, submit, and press Publish after approval.
4. Cursor: submit `https://github.com/sellke/writ` at cursor.com/marketplace/publish, and decide whether to also list on cursor.directory while waiting.
5. After each release, ask both for an update: a new ZIP to OpenAI, and a re-sync request to Cursor.

## When bet 3 is done

When both listings are live and an install from each has been tried in a clean project, the README points Cursor and ChatGPT users at the listing and `install.sh` drops those targets.

## Sources

- OpenAI, Submit plugins: https://developers.openai.com/plugins/deploy/submission
- OpenAI, Submit your Claude Code plugin: https://developers.openai.com/plugins/guides/submit-claude-plugin
- OpenAI, Package your plugin: https://developers.openai.com/plugins/build/plugins
- OpenAI, Submission errors: https://developers.openai.com/plugins/deploy/submission-errors
- Codex, Submit plugins: https://developers.openai.com/codex/submit-plugins
- Grok Build (Cursor), Plugins and Plugins reference: https://docs.grok.com/build/agents-window/plugins, https://docs.grok.com/build/agents-window/reference/plugins.md
- Grok Build, Marketplace security: https://docs.grok.com/build/agents-window/help/security-and-privacy/marketplace-security.md
- Cursor forum, Marketplace submission: https://forum.cursor.com/t/cursor-marketplace-submission/170458
- Cursor forum, Publishing a plugin update: https://forum.cursor.com/t/how-do-we-publish-a-plugin-update/176372
- Cursor renamed Grok Build: https://neurohive.io/?p=28089
