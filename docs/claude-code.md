# Claude Code Documentation

> Fetched from [code.claude.com](https://code.claude.com/docs) on 2026-03-19 via Context7 and direct page fetches.

---

## 1. Overview

Claude Code is an agentic coding tool that reads your codebase, edits files, runs commands, and integrates with your development tools. Available in your terminal, IDE, desktop app, and browser.

Claude Code is an AI-powered coding assistant that helps you build features, fix bugs, and automate development tasks. It understands your entire codebase and can work across multiple files and tools to get things done.

### Get Started

Choose your environment to get started. Most surfaces require a Claude subscription or Anthropic Console account. The Terminal CLI and VS Code also support third-party providers.

#### Terminal

The full-featured CLI for working with Claude Code directly in your terminal. Edit files, run commands, and manage your entire project from the command line.

##### Native Install (Recommended)

**macOS, Linux, WSL:**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows PowerShell:**

```powershell
irm https://claude.ai/install.ps1 | iex
```

**Windows CMD:**

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

**Windows requires [Git for Windows](https://git-scm.com/downloads/win).** Install it first if you don't have it.

> **Note:** Native installations automatically update in the background to keep you on the latest version.

##### Homebrew

```bash
brew install --cask claude-code
```

> **Note:** Homebrew installations do not auto-update. Run `brew upgrade claude-code` periodically to get the latest features and security fixes.

##### WinGet

```powershell
winget install Anthropic.ClaudeCode
```

> **Note:** WinGet installations do not auto-update. Run `winget upgrade Anthropic.ClaudeCode` periodically to get the latest features and security fixes.

Then start Claude Code in any project:

```bash
cd your-project
claude
```

You'll be prompted to log in on first use. That's it!

> **Tip:** See advanced setup for installation options, manual updates, or uninstallation instructions. Visit troubleshooting if you hit issues.

#### VS Code

The VS Code extension provides inline diffs, @-mentions, plan review, and conversation history directly in your editor.

- Install for VS Code via the Extensions view (`Cmd+Shift+X` on Mac, `Ctrl+Shift+X` on Windows/Linux). Search for "Claude Code".

#### Desktop App

A standalone app for running Claude Code outside your IDE or terminal. Review diffs visually, run multiple sessions side by side, schedule recurring tasks, and kick off cloud sessions.

- [macOS](https://claude.ai/api/desktop/darwin/universal/dmg/latest/redirect) (Intel and Apple Silicon)
- [Windows](https://claude.ai/api/desktop/win32/x64/exe/latest/redirect) (x64)
- [Windows ARM64](https://claude.ai/api/desktop/win32/arm64/exe/latest/redirect) (remote sessions only)

#### Web

Run Claude Code in your browser with no local setup. Start coding at [claude.ai/code](https://claude.ai/code).

#### JetBrains

A plugin for IntelliJ IDEA, PyCharm, WebStorm, and other JetBrains IDEs with interactive diff viewing and selection context sharing. Install the Claude Code plugin from the JetBrains Marketplace.

### What You Can Do

**Automate the work you keep putting off.** Claude Code handles the tedious tasks that eat up your day: writing tests for untested code, fixing lint errors across a project, resolving merge conflicts, updating dependencies, and writing release notes.

```bash
claude "write tests for the auth module, run them, and fix any failures"
```

**Build features and fix bugs.** Describe what you want in plain language. Claude Code plans the approach, writes the code across multiple files, and verifies it works. For bugs, paste an error message or describe the symptom. Claude Code traces the issue through your codebase, identifies the root cause, and implements a fix.

**Create commits and pull requests.** Claude Code works directly with git. It stages changes, writes commit messages, creates branches, and opens pull requests.

```bash
claude "commit my changes with a descriptive message"
```

In CI, you can automate code review and issue triage with GitHub Actions or GitLab CI/CD.

**Connect your tools with MCP.** The Model Context Protocol (MCP) is an open standard for connecting AI tools to external data sources. With MCP, Claude Code can read your design docs in Google Drive, update tickets in Jira, pull data from Slack, or use your own custom tooling.

**Customize with instructions, skills, and hooks.** `CLAUDE.md` is a markdown file you add to your project root that Claude Code reads at the start of every session. Use it to set coding standards, architecture decisions, preferred libraries, and review checklists. Claude also builds auto memory as it works, saving learnings like build commands and debugging insights across sessions without you writing anything. Create custom commands to package repeatable workflows your team can share. Hooks let you run shell commands before or after Claude Code actions.

**Run agent teams and build custom agents.** Spawn multiple Claude Code agents that work on different parts of a task simultaneously. A lead agent coordinates the work, assigns subtasks, and merges results. For fully custom workflows, the Agent SDK lets you build your own agents powered by Claude Code's tools and capabilities.

**Pipe, script, and automate with the CLI.** Claude Code is composable and follows the Unix philosophy. Pipe logs into it, run it in CI, or chain it with other tools:

```bash
# Analyze recent log output
tail -200 app.log | claude -p "Slack me if you see any anomalies"

# Automate translations in CI
claude -p "translate new strings into French and raise a PR for review"

# Bulk operations across files
git diff main --name-only | claude -p "review these changed files for security issues"
```

**Work from anywhere.** Sessions aren't tied to a single surface. Move work between environments as your context changes:

- Step away from your desk and keep working from your phone or any browser with Remote Control
- Kick off a long-running task on the web or iOS app, then pull it into your terminal with `/teleport`
- Hand off a terminal session to the Desktop app with `/desktop` for visual diff review
- Route tasks from team chat: mention `@Claude` in Slack with a bug report and get a pull request back

### Use Claude Code Everywhere

Each surface connects to the same underlying Claude Code engine, so your CLAUDE.md files, settings, and MCP servers work across all of them.

| I want to... | Best option |
|---|---|
| Continue a local session from my phone or another device | Remote Control |
| Push events from Telegram, Discord, or my own webhooks into a session | Channels |
| Start a task locally, continue on mobile | Web or Claude iOS app |
| Automate PR reviews and issue triage | GitHub Actions or GitLab CI/CD |
| Get automatic code review on every PR | GitHub Code Review |
| Route bug reports from Slack to pull requests | Slack |
| Debug live web applications | Chrome |
| Build custom agents for your own workflows | Agent SDK |

---

## 2. Advanced Setup

### System Requirements

Claude Code runs on the following platforms and configurations:

- **Operating system:**
  - macOS 13.0+
  - Windows 10 1809+ or Windows Server 2019+
  - Ubuntu 20.04+
  - Debian 10+
  - Alpine Linux 3.19+
- **Hardware:** 4 GB+ RAM
- **Network:** internet connection required
- **Shell:** Bash, Zsh, PowerShell, or CMD. On Windows, Git for Windows is required.
- **Additional dependencies:** ripgrep (usually included with Claude Code)

### Set Up on Windows

Claude Code on Windows requires Git for Windows or WSL. You can launch `claude` from PowerShell, CMD, or Git Bash. Claude Code uses Git Bash internally to run commands. You do not need to run PowerShell as Administrator.

**Option 1: Native Windows with Git Bash**

Install Git for Windows, then run the install command from PowerShell or CMD.

If Claude Code can't find your Git Bash installation, set the path in your settings.json file:

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

**Option 2: WSL**

Both WSL 1 and WSL 2 are supported. WSL 2 supports sandboxing for enhanced security. WSL 1 does not support sandboxing.

### Alpine Linux and musl-based Distributions

The native installer on Alpine and other musl/uClibc-based distributions requires `libgcc`, `libstdc++`, and `ripgrep`. Install these using your distribution's package manager, then set `USE_BUILTIN_RIPGREP=0`.

```bash
apk add libgcc libstdc++ ripgrep
```

Then set `USE_BUILTIN_RIPGREP` to `0` in your settings.json file:

```json
{
  "env": {
    "USE_BUILTIN_RIPGREP": "0"
  }
}
```

### Verify Your Installation

```bash
claude --version
```

For a more detailed check:

```bash
claude doctor
```

### Authenticate

Claude Code requires a Pro, Max, Teams, Enterprise, or Console account. The free Claude.ai plan does not include Claude Code access. You can also use Claude Code with a third-party API provider like Amazon Bedrock, Google Vertex AI, or Microsoft Foundry.

After installing, log in by running `claude` and following the browser prompts.

### Update Claude Code

Native installations automatically update in the background. You can configure the release channel to control whether you receive updates immediately or on a delayed stable schedule, or disable auto-updates entirely. Homebrew and WinGet installations require manual updates.

#### Auto-updates

Claude Code checks for updates on startup and periodically while running. Updates download and install in the background, then take effect the next time you start Claude Code.

> **Note:** Homebrew and WinGet installations do not auto-update. Use `brew upgrade claude-code` or `winget upgrade Anthropic.ClaudeCode` to update manually. Homebrew keeps old versions on disk after upgrades. Run `brew cleanup claude-code` periodically to reclaim disk space.

#### Configure Release Channel

Control which release channel Claude Code follows for auto-updates and `claude update` with the `autoUpdatesChannel` setting:

- `"latest"` (default): receive new features as soon as they're released
- `"stable"`: use a version that is typically about one week old, skipping releases with major regressions

```json
{
  "autoUpdatesChannel": "stable"
}
```

#### Disable Auto-updates

Set `DISABLE_AUTOUPDATER` to `"1"` in the `env` key of your settings.json file:

```json
{
  "env": {
    "DISABLE_AUTOUPDATER": "1"
  }
}
```

#### Update Manually

```bash
claude update
```

### Install a Specific Version

The native installer accepts either a specific version number or a release channel (`latest` or `stable`).

**macOS, Linux, WSL:**

```bash
# Latest (default)
curl -fsSL https://claude.ai/install.sh | bash

# Stable
curl -fsSL https://claude.ai/install.sh | bash -s stable

# Specific version
curl -fsSL https://claude.ai/install.sh | bash -s 1.0.58
```

**Windows PowerShell:**

```powershell
# Latest (default)
irm https://claude.ai/install.ps1 | iex

# Stable
& ([scriptblock]::Create((irm https://claude.ai/install.ps1))) stable

# Specific version
& ([scriptblock]::Create((irm https://claude.ai/install.ps1))) 1.0.58
```

**Windows CMD:**

```batch
# Latest (default)
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd

# Stable
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd stable && del install.cmd

# Specific version
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd 1.0.58 && del install.cmd
```

### Deprecated npm Installation

npm installation is deprecated. The native installer is faster, requires no dependencies, and auto-updates in the background.

#### Migrate from npm to Native

```bash
# Install the native binary
curl -fsSL https://claude.ai/install.sh | bash

# Remove the old npm installation
npm uninstall -g @anthropic-ai/claude-code
```

### Binary Integrity and Code Signing

- SHA256 checksums for all platforms are published in the release manifests at `https://storage.googleapis.com/claude-code-dist-86c565f3-f756-42ad-8dfa-d59b1c096819/claude-code-releases/{VERSION}/manifest.json`.
- **macOS**: signed by "Anthropic PBC" and notarized by Apple
- **Windows**: signed by "Anthropic, PBC"

### Uninstall Claude Code

#### Native Installation

**macOS, Linux, WSL:**

```bash
rm -f ~/.local/bin/claude
rm -rf ~/.local/share/claude
```

**Windows PowerShell:**

```powershell
Remove-Item -Path "$env:USERPROFILE\.local\bin\claude.exe" -Force
Remove-Item -Path "$env:USERPROFILE\.local\share\claude" -Recurse -Force
```

#### Homebrew Installation

```bash
brew uninstall --cask claude-code
```

#### WinGet Installation

```powershell
winget uninstall Anthropic.ClaudeCode
```

#### npm

```bash
npm uninstall -g @anthropic-ai/claude-code
```

#### Remove Configuration Files

> **Warning:** Removing configuration files will delete all your settings, allowed tools, MCP server configurations, and session history.

**macOS, Linux, WSL:**

```bash
# Remove user settings and state
rm -rf ~/.claude
rm ~/.claude.json

# Remove project-specific settings (run from your project directory)
rm -rf .claude
rm -f .mcp.json
```

**Windows PowerShell:**

```powershell
Remove-Item -Path "$env:USERPROFILE\.claude" -Recurse -Force
Remove-Item -Path "$env:USERPROFILE\.claude.json" -Force
Remove-Item -Path ".claude" -Recurse -Force
Remove-Item -Path ".mcp.json" -Force
```

---

## 3. Settings

Claude Code offers a variety of settings to configure its behavior to meet your needs. You can configure Claude Code by running the `/config` command when using the interactive REPL.

### Configuration Scopes

| Scope | Location | Who it affects | Shared with team? |
|:------|:---------|:---------------|:-------------------|
| **Managed** | Server-managed settings, plist / registry, or system-level `managed-settings.json` | All users on the machine | Yes (deployed by IT) |
| **User** | `~/.claude/` directory | You, across all projects | No |
| **Project** | `.claude/` in repository | All collaborators on this repository | Yes (committed to git) |
| **Local** | `.claude/settings.local.json` | You, in this repository only | No (gitignored) |

**When to use each scope:**

- **Managed scope**: Security policies that must be enforced organization-wide, compliance requirements that can't be overridden, standardized configurations deployed by IT/DevOps
- **User scope**: Personal preferences you want everywhere, tools and plugins you use across all projects, API keys and authentication
- **Project scope**: Team-shared settings (permissions, hooks, MCP servers), plugins the whole team should have
- **Local scope**: Personal overrides for a specific project, testing configurations before sharing with the team, machine-specific settings

**How scopes interact (precedence, highest to lowest):**

1. **Managed** (highest) - can't be overridden by anything
2. **Command line arguments** - temporary session overrides
3. **Local** - overrides project and user settings
4. **Project** - overrides user settings
5. **User** (lowest) - applies when nothing else specifies the setting

### Settings Files

- **User settings**: `~/.claude/settings.json` - apply to all projects
- **Project settings**: `.claude/settings.json` (committed) and `.claude/settings.local.json` (gitignored)
- **Managed settings**: Delivered via server-managed settings, MDM/OS-level policies (macOS: `com.anthropic.claudecode` managed preferences domain; Windows: `HKLM\SOFTWARE\Policies\ClaudeCode` registry key), or file-based (`managed-settings.json` deployed to system directories):
  - macOS: `/Library/Application Support/ClaudeCode/`
  - Linux and WSL: `/etc/claude-code/`
  - Windows: `C:\Program Files\ClaudeCode\`
- **Other configuration**: `~/.claude.json` contains preferences (theme, notification settings, editor mode), OAuth session, MCP server configurations for user and local scopes, per-project state, and various caches. Project-scoped MCP servers are stored separately in `.mcp.json`.

Example settings.json:

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(npm run lint)",
      "Bash(npm run test *)",
      "Read(~/.zshrc)"
    ],
    "deny": [
      "Bash(curl *)",
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)"
    ]
  },
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_METRICS_EXPORTER": "otlp"
  }
}
```

### Available Settings

| Key | Description | Example |
|:----|:-----------|:--------|
| `apiKeyHelper` | Custom script to generate an auth value. Sent as `X-Api-Key` and `Authorization: Bearer` headers | `/bin/generate_temp_api_key.sh` |
| `autoMemoryDirectory` | Custom directory for auto memory storage. Accepts `~/`-expanded paths. Not accepted from project settings | `"~/my-memory-dir"` |
| `cleanupPeriodDays` | Sessions inactive for longer than this period are deleted at startup (default: 30 days). Setting to `0` deletes all existing transcripts and disables session persistence | `20` |
| `companyAnnouncements` | Announcements displayed to users at startup. Multiple announcements cycled randomly | `["Welcome to Acme Corp!"]` |
| `env` | Environment variables applied to every session | `{"FOO": "bar"}` |
| `attribution` | Customize attribution for git commits and pull requests | `{"commit": "Generated with AI", "pr": ""}` |
| `includeCoAuthoredBy` | **Deprecated**: Use `attribution` instead. Whether to include co-authored-by byline in git commits (default: `true`) | `false` |
| `includeGitInstructions` | Include built-in commit and PR workflow instructions in system prompt (default: `true`) | `false` |
| `permissions` | Permission settings structure (see below) | |
| `hooks` | Configure custom commands to run at lifecycle events | See hooks documentation |
| `disableAllHooks` | Disable all hooks and any custom status line | `true` |
| `allowManagedHooksOnly` | (Managed only) Prevent loading of user, project, and plugin hooks | `true` |
| `allowedHttpHookUrls` | Allowlist of URL patterns that HTTP hooks may target. Supports `*` as wildcard | `["https://hooks.example.com/*"]` |
| `httpHookAllowedEnvVars` | Allowlist of env var names HTTP hooks may interpolate into headers | `["MY_TOKEN", "HOOK_SECRET"]` |
| `allowManagedPermissionRulesOnly` | (Managed only) Prevent user/project settings from defining permission rules | `true` |
| `allowManagedMcpServersOnly` | (Managed only) Only `allowedMcpServers` from managed settings are respected | `true` |
| `model` | Override the default model | `"claude-sonnet-4-6"` |
| `availableModels` | Restrict which models users can select via `/model`, `--model`, Config tool, or `ANTHROPIC_MODEL` | `["sonnet", "haiku"]` |
| `modelOverrides` | Map Anthropic model IDs to provider-specific model IDs | `{"claude-opus-4-6": "arn:aws:bedrock:..."}` |
| `effortLevel` | Persist the effort level across sessions. Accepts `"low"`, `"medium"`, or `"high"` | `"medium"` |
| `otelHeadersHelper` | Script to generate dynamic OpenTelemetry headers | `/bin/generate_otel_headers.sh` |
| `statusLine` | Configure a custom status line to display context | `{"type": "command", "command": "~/.claude/statusline.sh"}` |
| `fileSuggestion` | Configure a custom script for `@` file autocomplete | `{"type": "command", "command": "~/.claude/file-suggestion.sh"}` |
| `respectGitignore` | Control whether `@` file picker respects `.gitignore` patterns (default: `true`) | `false` |
| `outputStyle` | Configure an output style to adjust the system prompt | `"Explanatory"` |
| `agent` | Run the main thread as a named subagent | `"code-reviewer"` |
| `forceLoginMethod` | `claudeai` for Claude.ai accounts, `console` for Console accounts | `"claudeai"` |
| `forceLoginOrgUUID` | UUID of an organization to automatically select during login | `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"` |
| `enableAllProjectMcpServers` | Automatically approve all MCP servers defined in project `.mcp.json` files | `true` |
| `enabledMcpjsonServers` | List of specific MCP servers from `.mcp.json` files to approve | `["memory", "github"]` |
| `disabledMcpjsonServers` | List of specific MCP servers from `.mcp.json` files to reject | `["filesystem"]` |
| `channelsEnabled` | (Managed only) Allow channels for Team and Enterprise users | `true` |
| `allowedMcpServers` | Allowlist of MCP servers users can configure. Undefined = no restrictions, empty array = lockdown | `[{ "serverName": "github" }]` |
| `deniedMcpServers` | Denylist of MCP servers that are explicitly blocked | `[{ "serverName": "filesystem" }]` |
| `strictKnownMarketplaces` | (Managed only) Allowlist of plugin marketplaces users can add | `[{ "source": "github", "repo": "acme-corp/plugins" }]` |
| `blockedMarketplaces` | (Managed only) Blocklist of marketplace sources | `[{ "source": "github", "repo": "untrusted/plugins" }]` |
| `pluginTrustMessage` | (Managed only) Custom message appended to plugin trust warning | `"All plugins from our marketplace are approved by IT"` |
| `awsAuthRefresh` | Custom script that modifies the `.aws` directory | `aws sso login --profile myprofile` |
| `awsCredentialExport` | Custom script that outputs JSON with AWS credentials | `/bin/generate_aws_grant.sh` |
| `alwaysThinkingEnabled` | Enable extended thinking by default for all sessions | `true` |
| `plansDirectory` | Customize where plan files are stored. Default: `~/.claude/plans` | `"./plans"` |
| `spinnerVerbs` | Customize action verbs shown in spinner. Mode: `"replace"` or `"append"` | `{"mode": "append", "verbs": ["Pondering"]}` |
| `language` | Configure Claude's preferred response language | `"japanese"` |
| `voiceEnabled` | Enable push-to-talk voice dictation | `true` |
| `autoUpdatesChannel` | Release channel: `"stable"` or `"latest"` (default) | `"stable"` |
| `spinnerTipsEnabled` | Show tips in spinner while Claude is working (default: `true`) | `false` |
| `spinnerTipsOverride` | Override spinner tips with custom strings | `{ "excludeDefault": true, "tips": ["Use tool X"] }` |
| `prefersReducedMotion` | Reduce or disable UI animations for accessibility | `true` |
| `fastModePerSessionOptIn` | When `true`, each session starts with fast mode off, requiring `/fast` to enable | `true` |
| `teammateMode` | How agent team teammates display: `auto`, `in-process`, or `tmux` | `"in-process"` |
| `feedbackSurveyRate` | Probability (0-1) that session quality survey appears. Set to `0` to suppress | `0.05` |

### Permission Settings

| Key | Description | Example |
|:----|:-----------|:--------|
| `allow` | Array of permission rules to allow tool use | `[ "Bash(git diff *)" ]` |
| `ask` | Array of permission rules to ask for confirmation | `[ "Bash(git push *)" ]` |
| `deny` | Array of permission rules to deny tool use | `[ "WebFetch", "Bash(curl *)", "Read(./.env)" ]` |
| `additionalDirectories` | Additional working directories Claude has access to | `[ "../docs/" ]` |
| `defaultMode` | Default permission mode when opening Claude Code | `"acceptEdits"` |
| `disableBypassPermissionsMode` | Set to `"disable"` to prevent `bypassPermissions` mode | `"disable"` |

#### Permission Rule Syntax

Rules follow the format `Tool` or `Tool(specifier)`. Rules are evaluated: deny first, then ask, then allow. First match wins.

| Rule | Effect |
|:-----|:-------|
| `Bash` | Matches all Bash commands |
| `Bash(npm run *)` | Matches commands starting with `npm run` |
| `Read(./.env)` | Matches reading the `.env` file |
| `WebFetch(domain:example.com)` | Matches fetch requests to example.com |

### Sandbox Settings

| Key | Description | Example |
|:----|:-----------|:--------|
| `enabled` | Enable bash sandboxing (macOS, Linux, WSL2). Default: false | `true` |
| `autoAllowBashIfSandboxed` | Auto-approve bash commands when sandboxed. Default: true | `true` |
| `excludedCommands` | Commands that should run outside sandbox | `["git", "docker"]` |
| `allowUnsandboxedCommands` | Allow commands to run outside sandbox via `dangerouslyDisableSandbox`. Default: true | `false` |
| `filesystem.allowWrite` | Additional paths where sandboxed commands can write | `["/tmp/build", "~/.kube"]` |
| `filesystem.denyWrite` | Paths where sandboxed commands cannot write | `["/etc", "/usr/local/bin"]` |
| `filesystem.denyRead` | Paths where sandboxed commands cannot read | `["~/.aws/credentials"]` |
| `filesystem.allowRead` | Paths to re-allow reading within `denyRead` regions | `["."]` |
| `filesystem.allowManagedReadPathsOnly` | (Managed only) Only `allowRead` paths from managed settings are respected | `true` |
| `network.allowUnixSockets` | Unix socket paths accessible in sandbox | `["~/.ssh/agent-socket"]` |
| `network.allowAllUnixSockets` | Allow all Unix socket connections. Default: false | `true` |
| `network.allowLocalBinding` | Allow binding to localhost ports (macOS only). Default: false | `true` |
| `network.allowedDomains` | Domains to allow for outbound network traffic. Supports wildcards | `["github.com", "*.npmjs.org"]` |
| `network.allowManagedDomainsOnly` | (Managed only) Only `allowedDomains` from managed settings are respected | `true` |
| `network.httpProxyPort` | HTTP proxy port if bringing your own proxy | `8080` |
| `network.socksProxyPort` | SOCKS5 proxy port if bringing your own proxy | `8081` |
| `enableWeakerNestedSandbox` | Enable weaker sandbox for unprivileged Docker (Linux/WSL2 only). **Reduces security** | `true` |
| `enableWeakerNetworkIsolation` | (macOS only) Allow access to system TLS trust service. **Reduces security** | `true` |

Sandbox path prefixes:

| Prefix | Meaning | Example |
|:-------|:--------|:--------|
| `/` | Absolute path from filesystem root | `/tmp/build` |
| `~/` | Relative to home directory | `~/.kube` becomes `$HOME/.kube` |
| `./` or no prefix | Relative to project root (project settings) or `~/.claude` (user settings) | `./output` |

### Attribution Settings

| Key | Description |
|:----|:-----------|
| `commit` | Attribution for git commits, including any trailers. Empty string hides commit attribution |
| `pr` | Attribution for pull request descriptions. Empty string hides pull request attribution |

Default commit attribution:
```
Generated with Claude Code

   Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```

### Settings Precedence

1. **Managed settings** (highest) - cannot be overridden
2. **Command line arguments**
3. **Local project settings** (`.claude/settings.local.json`)
4. **Shared project settings** (`.claude/settings.json`)
5. **User settings** (`~/.claude/settings.json`)

> **Note:** Array settings merge across scopes. When the same array-valued setting appears in multiple scopes, the arrays are concatenated and deduplicated, not replaced.

---

## 4. Memory (CLAUDE.md)

Each Claude Code session begins with a fresh context window. Two mechanisms carry knowledge across sessions:

- **CLAUDE.md files**: instructions you write to give Claude persistent context
- **Auto memory**: notes Claude writes itself based on your corrections and preferences

| | CLAUDE.md files | Auto memory |
|:---|:----------------|:------------|
| **Who writes it** | You | Claude |
| **What it contains** | Instructions and rules | Learnings and patterns |
| **Scope** | Project, user, or org | Per working tree |
| **Loaded into** | Every session | Every session (first 200 lines) |
| **Use for** | Coding standards, workflows, project architecture | Build commands, debugging insights, preferences Claude discovers |

### CLAUDE.md Files

CLAUDE.md files are markdown files that give Claude persistent instructions for a project, your personal workflow, or your entire organization.

#### Where to Put CLAUDE.md Files

| Scope | Location | Purpose | Shared with |
|:------|:---------|:--------|:------------|
| **Managed policy** | macOS: `/Library/Application Support/ClaudeCode/CLAUDE.md`, Linux/WSL: `/etc/claude-code/CLAUDE.md`, Windows: `C:\Program Files\ClaudeCode\CLAUDE.md` | Organization-wide instructions | All users in organization |
| **Project instructions** | `./CLAUDE.md` or `./.claude/CLAUDE.md` | Team-shared instructions | Team members via source control |
| **User instructions** | `~/.claude/CLAUDE.md` | Personal preferences for all projects | Just you (all projects) |

CLAUDE.md files in the directory hierarchy above the working directory are loaded in full at launch. CLAUDE.md files in subdirectories load on demand when Claude reads files in those directories.

Run `/init` to generate a starting CLAUDE.md automatically. Claude analyzes your codebase and creates a file with build commands, test instructions, and project conventions it discovers.

#### Writing Effective Instructions

- **Size**: Target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence.
- **Structure**: Use markdown headers and bullets to group related instructions.
- **Specificity**: Write instructions that are concrete enough to verify. "Use 2-space indentation" instead of "Format code properly".
- **Consistency**: If two rules contradict each other, Claude may pick one arbitrarily.

#### Import Additional Files

CLAUDE.md files can import additional files using `@path/to/import` syntax. Relative paths resolve relative to the file containing the import. Max depth of five hops.

```text
See @README for project overview and @package.json for available npm commands.

# Additional Instructions
- git workflow @docs/git-instructions.md
```

For personal preferences:
```text
# Individual Preferences
- @~/.claude/my-project-instructions.md
```

#### How CLAUDE.md Files Load

Claude Code reads CLAUDE.md files by walking up the directory tree from your current working directory. CLAUDE.md files in subdirectories are included when Claude reads files in those subdirectories.

### Organize Rules with .claude/rules/

Place markdown files in your project's `.claude/rules/` directory. Each file should cover one topic, with a descriptive filename like `testing.md` or `api-design.md`.

```
your-project/
├── .claude/
│   ├── CLAUDE.md
│   └── rules/
│       ├── code-style.md
│       ├── testing.md
│       └── security.md
```

#### Path-specific Rules

Rules can be scoped to specific files using YAML frontmatter with the `paths` field:

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# API Development Rules

- All API endpoints must include input validation
- Use the standard error response format
```

Glob patterns:

| Pattern | Matches |
|:--------|:--------|
| `**/*.ts` | All TypeScript files in any directory |
| `src/**/*` | All files under `src/` directory |
| `*.md` | Markdown files in the project root |
| `src/components/*.tsx` | React components in a specific directory |

#### Share Rules Across Projects with Symlinks

```bash
ln -s ~/shared-claude-rules .claude/rules/shared
ln -s ~/company-standards/security.md .claude/rules/security.md
```

#### User-level Rules

Personal rules in `~/.claude/rules/` apply to every project on your machine.

#### claudeMdExcludes

In large monorepos, use the `claudeMdExcludes` setting to skip specific CLAUDE.md files by path or glob pattern:

```json
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

### Auto Memory

Auto memory lets Claude accumulate knowledge across sessions without you writing anything. Claude saves notes for itself as it works: build commands, debugging insights, architecture notes.

Auto memory is on by default. Toggle with `/memory` or set `autoMemoryEnabled` in project settings:

```json
{
  "autoMemoryEnabled": false
}
```

To disable via environment variable: `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`.

#### Storage Location

Each project gets its own memory directory at `~/.claude/projects/<project>/memory/`.

```
~/.claude/projects/<project>/memory/
├── MEMORY.md          # Concise index, loaded into every session
├── debugging.md       # Detailed notes on debugging patterns
├── api-conventions.md # API design decisions
└── ...
```

The first 200 lines of `MEMORY.md` are loaded at the start of every conversation. Topic files are read on demand.

#### /memory Command

The `/memory` command lists all CLAUDE.md and rules files loaded in your current session, lets you toggle auto memory on or off, and provides a link to open the auto memory folder.

---

## 5. Hooks

Hooks are user-defined shell commands, HTTP endpoints, or LLM prompts that execute automatically at specific points in Claude Code's lifecycle. They enable workflow automation, permission management, validation, and audit logging.

### Hook Events

| Event | When it fires |
|:------|:-------------|
| `SessionStart` | When a session begins or resumes |
| `UserPromptSubmit` | When you submit a prompt, before Claude processes it |
| `PreToolUse` | Before a tool call executes. Can block it |
| `PermissionRequest` | When a permission dialog appears |
| `PostToolUse` | After a tool call succeeds |
| `PostToolUseFailure` | After a tool call fails |
| `Notification` | When Claude Code sends a notification |
| `SubagentStart` | When a subagent is spawned |
| `SubagentStop` | When a subagent finishes |
| `Stop` | When Claude finishes responding |
| `StopFailure` | When the turn ends due to an API error |
| `TeammateIdle` | When an agent team teammate is about to go idle |
| `TaskCompleted` | When a task is being marked as completed |
| `InstructionsLoaded` | When a CLAUDE.md or `.claude/rules/*.md` file is loaded |
| `ConfigChange` | When a configuration file changes during a session |
| `WorktreeCreate` | When a worktree is being created via `--worktree` |
| `WorktreeRemove` | When a worktree is being removed |
| `PreCompact` | Before context compaction |
| `PostCompact` | After context compaction completes |
| `Elicitation` | When an MCP server requests user input during a tool call |
| `ElicitationResult` | After a user responds to an MCP elicitation |
| `SessionEnd` | When a session terminates |

### Configuration

Three levels of nesting:

1. Choose a hook event (e.g., `PreToolUse`, `Stop`)
2. Add a matcher group to filter when it fires (e.g., "only for Bash tool")
3. Define one or more hook handlers to run when matched

#### Hook Locations and Scope

| Location | Scope | Shareable |
|:---------|:------|:----------|
| `~/.claude/settings.json` | All your projects | No, local to machine |
| `.claude/settings.json` | Single project | Yes, can commit to repo |
| `.claude/settings.local.json` | Single project | No, gitignored |
| Managed policy settings | Organization-wide | Yes, admin-controlled |
| Plugin `hooks/hooks.json` | When plugin is enabled | Yes, bundled with plugin |
| Skill/agent frontmatter | While component is active | Yes, defined in component |

#### Matcher Patterns

The `matcher` field is a regex string that filters when hooks fire. Use `"*"`, `""`, or omit entirely to match all.

| Event | Matches on | Example values |
|:------|:----------|:--------------|
| `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionRequest` | tool name | `Bash`, `Edit\|Write`, `mcp__.*` |
| `SessionStart` | how session started | `startup`, `resume`, `clear`, `compact` |
| `SessionEnd` | why session ended | `clear`, `logout`, `prompt_input_exit`, `bypass_permissions_disabled`, `other` |
| `Notification` | notification type | `permission_prompt`, `idle_prompt`, `auth_success`, `elicitation_dialog` |
| `SubagentStart`, `SubagentStop` | agent type | `Bash`, `Explore`, `Plan`, or custom agent names |
| `PreCompact`, `PostCompact` | what triggered compaction | `manual`, `auto` |
| `ConfigChange` | configuration source | `user_settings`, `project_settings`, `local_settings`, `policy_settings`, `skills` |
| `StopFailure` | error type | `rate_limit`, `authentication_failed`, `billing_error`, `invalid_request`, `server_error`, `max_output_tokens`, `unknown` |
| `InstructionsLoaded` | load reason | `session_start`, `nested_traversal`, `path_glob_match`, `include`, `compact` |
| `Elicitation`, `ElicitationResult` | MCP server name | your configured MCP server names |
| `UserPromptSubmit`, `Stop`, `TeammateIdle`, `TaskCompleted`, `WorktreeCreate`, `WorktreeRemove` | no matcher support | always fires on every occurrence |

### Hook Handler Types

Four types:

- **`command`**: Run a shell command. Receives JSON on stdin, communicates via exit codes and stdout.
- **`http`**: Send JSON input as HTTP POST request. Endpoint responds with JSON.
- **`prompt`**: Send prompt to Claude model for single-turn evaluation. Returns yes/no decision as JSON.
- **`agent`**: Spawn subagent that can use tools to verify conditions before returning decision.

#### Common Fields (All Hook Types)

| Field | Required | Description |
|:------|:---------|:-----------|
| `type` | yes | `"command"`, `"http"`, `"prompt"`, or `"agent"` |
| `timeout` | no | Seconds before canceling. Defaults: 600 for command, 30 for prompt, 60 for agent |
| `statusMessage` | no | Custom spinner message displayed while hook runs |
| `once` | no | If `true`, runs only once per session then removed. Skills only |

#### Command Hook Fields

| Field | Required | Description |
|:------|:---------|:-----------|
| `command` | yes | Shell command to execute |
| `async` | no | If `true`, runs in background without blocking |

#### HTTP Hook Fields

| Field | Required | Description |
|:------|:---------|:-----------|
| `url` | yes | URL to send POST request to |
| `headers` | no | Additional HTTP headers. Values support env var interpolation using `$VAR_NAME` or `${VAR_NAME}` |
| `allowedEnvVars` | no | List of env var names that may be interpolated. Required for any env var interpolation |

#### Prompt and Agent Hook Fields

| Field | Required | Description |
|:------|:---------|:-----------|
| `prompt` | yes | Prompt text. Use `$ARGUMENTS` as placeholder for hook input JSON |
| `model` | no | Model to use. Defaults to fast model |

### Exit Code Output

- **Exit 0**: Success. Claude Code parses stdout for JSON output fields.
- **Exit 2**: Blocking error. stderr fed back to Claude as error message. Effect depends on event.
- **Any other exit code**: Non-blocking error. stderr shown in verbose mode, execution continues.

#### Exit Code 2 Behavior Per Event

| Hook event | Can block? | What happens on exit 2 |
|:-----------|:----------|:----------------------|
| `PreToolUse` | Yes | Blocks the tool call |
| `PermissionRequest` | Yes | Denies the permission |
| `UserPromptSubmit` | Yes | Blocks prompt processing and erases the prompt |
| `Stop` | Yes | Prevents Claude from stopping, continues conversation |
| `SubagentStop` | Yes | Prevents subagent from stopping |
| `TeammateIdle` | Yes | Prevents teammate from going idle |
| `TaskCompleted` | Yes | Prevents task from being marked as completed |
| `ConfigChange` | Yes | Blocks configuration change (except `policy_settings`) |
| `Elicitation` | Yes | Denies the elicitation |
| `ElicitationResult` | Yes | Blocks the response (action becomes decline) |
| `WorktreeCreate` | Yes | Any non-zero exit code causes worktree creation to fail |
| `StopFailure` | No | Output and exit code ignored |
| `PostToolUse` | No | Shows stderr to Claude (tool already ran) |
| `PostToolUseFailure` | No | Shows stderr to Claude |
| `Notification` | No | Shows stderr to user only |
| `SubagentStart` | No | Shows stderr to user only |
| `SessionStart` | No | Shows stderr to user only |
| `SessionEnd` | No | Shows stderr to user only |
| `PreCompact` | No | Shows stderr to user only |
| `PostCompact` | No | Shows stderr to user only |
| `WorktreeRemove` | No | Failures logged in debug mode only |
| `InstructionsLoaded` | No | Exit code ignored |

### JSON Output

JSON output gives finer-grained control than exit codes alone. On exit 0, print JSON object to stdout.

#### Universal JSON Output Fields

| Field | Default | Description |
|:------|:--------|:-----------|
| `continue` | `true` | If `false`, Claude stops processing. Takes precedence over event-specific decision fields |
| `stopReason` | none | Message shown to user when `continue` is `false` |
| `suppressOutput` | `false` | If `true`, hides stdout from verbose mode output |
| `systemMessage` | none | Warning message shown to user |

#### Decision Control by Event

| Events | Decision pattern | Key fields |
|:-------|:----------------|:----------|
| UserPromptSubmit, PostToolUse, PostToolUseFailure, Stop, SubagentStop, ConfigChange | Top-level `decision` | `decision: "block"`, `reason` |
| TeammateIdle, TaskCompleted | Exit code or `continue: false` | Exit code 2 blocks with stderr |
| PreToolUse | `hookSpecificOutput` | `permissionDecision` (allow/deny/ask), `permissionDecisionReason` |
| PermissionRequest | `hookSpecificOutput` | `decision.behavior` (allow/deny) |
| WorktreeCreate | stdout path | Hook prints absolute path to created worktree |
| Elicitation | `hookSpecificOutput` | `action` (accept/decline/cancel), `content` |
| ElicitationResult | `hookSpecificOutput` | `action` (accept/decline/cancel), `content` |
| WorktreeRemove, Notification, SessionEnd, PreCompact, PostCompact, InstructionsLoaded, StopFailure | None | No decision control |

#### PreToolUse hookSpecificOutput

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Database writes are not allowed",
    "updatedInput": { "field_to_modify": "new value" },
    "additionalContext": "Current environment: production."
  }
}
```

#### PermissionRequest hookSpecificOutput

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": {
      "behavior": "allow",
      "updatedInput": { "command": "npm run lint" },
      "updatedPermissions": [],
      "message": "Reason for deny",
      "interrupt": false
    }
  }
}
```

#### SessionStart: CLAUDE_ENV_FILE

SessionStart hooks have access to `CLAUDE_ENV_FILE` environment variable for persisting environment variables:

```bash
#!/bin/bash
if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export NODE_ENV=production' >> "$CLAUDE_ENV_FILE"
  echo 'export DEBUG_LOG=true' >> "$CLAUDE_ENV_FILE"
fi
exit 0
```

---

## 6. MCP (Model Context Protocol)

Claude Code can connect to hundreds of external tools and data sources through the Model Context Protocol (MCP), an open source standard for AI-tool integrations. MCP servers give Claude Code access to your tools, databases, and APIs.

### Installing MCP Servers

#### Option 1: Add a Remote HTTP Server (Recommended)

```bash
claude mcp add --transport http <name> <url>

# Example: Connect to Notion
claude mcp add --transport http notion https://mcp.notion.com/mcp

# Example with Bearer token
claude mcp add --transport http secure-api https://api.example.com/mcp \
  --header "Authorization: Bearer your-token"
```

#### Option 2: Add a Remote SSE Server (Deprecated)

```bash
claude mcp add --transport sse <name> <url>

# Example
claude mcp add --transport sse asana https://mcp.asana.com/sse
```

#### Option 3: Add a Local stdio Server

```bash
claude mcp add [options] <name> -- <command> [args...]

# Example
claude mcp add --transport stdio --env AIRTABLE_API_KEY=YOUR_KEY airtable \
  -- npx -y airtable-mcp-server
```

> **Important:** All options (`--transport`, `--env`, `--scope`, `--header`) must come **before** the server name. The `--` separates the server name from the command and arguments.

#### Managing Your Servers

```bash
claude mcp list          # List all configured servers
claude mcp get github    # Get details for a specific server
claude mcp remove github # Remove a server
/mcp                     # (within Claude Code) Check server status
```

### MCP Installation Scopes

| Scope | Storage | Purpose |
|:------|:--------|:--------|
| **Local** (default) | `~/.claude.json` under project path | Personal servers, private to you, current project only |
| **Project** | `.mcp.json` in project root (committed) | Team-shared servers, collaboration |
| **User** | `~/.claude.json` | Personal utilities across all projects |

```bash
# Add a local-scoped server (default)
claude mcp add --transport http stripe https://mcp.stripe.com

# Add a project-scoped server
claude mcp add --transport http paypal --scope project https://mcp.paypal.com/mcp

# Add a user server
claude mcp add --transport http hubspot --scope user https://mcp.hubspot.com/anthropic
```

### OAuth Authentication

Many cloud-based MCP servers require authentication. Claude Code supports OAuth 2.0.

1. Add the server: `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp`
2. Authenticate in Claude Code: `/mcp` then follow browser prompts

Pre-configured OAuth credentials with `--client-id`, `--client-secret`, `--callback-port`:

```bash
claude mcp add --transport http \
  --client-id your-client-id --client-secret --callback-port 8080 \
  my-server https://mcp.example.com/mcp
```

### Import from Claude Desktop

```bash
claude mcp add-from-claude-desktop
```

### Use Claude Code as MCP Server

```bash
claude mcp serve
```

### Environment Variable Expansion in .mcp.json

- `${VAR}` - Expands to the value of environment variable `VAR`
- `${VAR:-default}` - Expands to `VAR` if set, otherwise uses `default`

```json
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_KEY}"
      }
    }
  }
}
```

### MCP Output Limits

Claude Code displays a warning when MCP tool output exceeds 10,000 tokens. To increase: `MAX_MCP_OUTPUT_TOKENS=50000`.

### MCP Resources

Reference via `@server:protocol://resource/path`.

### Managed MCP Configuration

For enterprises, managed MCP servers can be configured in `managed-mcp.json` deployed to system directories:

- macOS: `/Library/Application Support/ClaudeCode/managed-mcp.json`
- Linux and WSL: `/etc/claude-code/managed-mcp.json`
- Windows: `C:\Program Files\ClaudeCode\managed-mcp.json`

---

## 7. Permissions

Claude Code uses a tiered permission system to balance power and safety.

### Permission System

| Tool type | Example | Approval required | "Yes, don't ask again" behavior |
|:----------|:--------|:-----------------|:-------------------------------|
| Read-only | File reads, Grep | No | N/A |
| Bash commands | Shell execution | Yes | Permanently per project directory and command |
| File modification | Edit/write files | Yes | Until session end |

### Permission Modes

| Mode | Description |
|:-----|:-----------|
| `default` | Standard behavior: prompts for permission on first use |
| `acceptEdits` | Automatically accepts file edit permissions for the session |
| `plan` | Plan Mode: Claude can analyze but not modify files or execute commands |
| `dontAsk` | Auto-denies tools unless pre-approved via `/permissions` or `permissions.allow` rules |
| `bypassPermissions` | Skips permission prompts except for writes to protected directories |

> **Warning:** `bypassPermissions` mode skips permission prompts. Writes to `.git`, `.claude`, `.vscode`, and `.idea` directories still prompt for confirmation. Only use this mode in isolated environments like containers or VMs.

### Permission Rule Syntax

Rules follow the format `Tool` or `Tool(specifier)`. Evaluation order: **deny -> ask -> allow**. First matching rule wins.

| Rule | Effect |
|:-----|:-------|
| `Bash` | Matches all Bash commands |
| `Bash(npm run build)` | Matches exact command |
| `Bash(npm run *)` | Matches commands starting with `npm run` |
| `Read(./.env)` | Matches reading the `.env` file |
| `WebFetch(domain:example.com)` | Matches fetch requests to example.com |

### Tool-specific Permission Rules

#### Bash

Wildcard matching with `*`. Space before `*` enforces word boundary: `Bash(ls *)` matches `ls -la` but not `lsof`. Claude Code is aware of shell operators (`&&`) so prefix match rules won't permit chained commands.

> **Warning:** Bash permission patterns that try to constrain command arguments are fragile. Consider using PreToolUse hooks for URL validation, or use WebFetch with domain rules.

#### Read and Edit

Both follow gitignore specification with four pattern types:

| Pattern | Meaning | Example |
|:--------|:--------|:--------|
| `//path` | **Absolute** path from filesystem root | `Read(//Users/alice/secrets/**)` |
| `~/path` | Path from **home** directory | `Read(~/Documents/*.pdf)` |
| `/path` | Path **relative to project root** | `Edit(/src/**/*.ts)` |
| `path` or `./path` | Path **relative to current directory** | `Read(*.env)` |

> **Warning:** Read and Edit deny rules apply to Claude's built-in file tools, not to Bash subprocesses. Enable the sandbox for OS-level enforcement.

#### WebFetch

`WebFetch(domain:example.com)` matches fetch requests to example.com.

#### MCP

- `mcp__puppeteer` matches any tool from the `puppeteer` server
- `mcp__puppeteer__puppeteer_navigate` matches a specific tool

#### Agent (Subagents)

`Agent(AgentName)` rules control which subagents Claude can use:

```json
{
  "permissions": {
    "deny": ["Agent(Explore)"]
  }
}
```

### Working Directories

- **During startup**: `--add-dir <path>`
- **During session**: `/add-dir`
- **Persistent**: `additionalDirectories` in settings

### Managed Settings

| Setting | Description |
|:--------|:-----------|
| `disableBypassPermissionsMode` | Set to `"disable"` to prevent `bypassPermissions` mode |
| `allowManagedPermissionRulesOnly` | Prevents user/project settings from defining permission rules |
| `allowManagedHooksOnly` | Prevents loading of user, project, and plugin hooks |
| `allowManagedMcpServersOnly` | Only `allowedMcpServers` from managed settings are respected |
| `blockedMarketplaces` | Blocklist of marketplace sources |
| `sandbox.network.allowManagedDomainsOnly` | Only `allowedDomains` from managed settings are respected |
| `sandbox.filesystem.allowManagedReadPathsOnly` | Only `allowRead` paths from managed settings are respected |
| `strictKnownMarketplaces` | Controls which plugin marketplaces users can add |
| `allow_remote_sessions` | When `true`, allows Remote Control and web sessions |

---

## 8. Subagents

Subagents are specialized AI assistants that handle specific types of tasks. Each subagent runs in its own context window with a custom system prompt, specific tool access, and independent permissions.

### Built-in Subagents

**Explore**
- Model: Haiku (fast, low-latency)
- Tools: Read-only tools (denied Write and Edit)
- Purpose: File discovery, code search, codebase exploration

**Plan**
- Model: Inherits from main conversation
- Tools: Read-only tools
- Purpose: Codebase research for planning

**General-purpose**
- Model: Inherits from main conversation
- Tools: All tools
- Purpose: Complex research, multi-step operations, code modifications

**Other built-in:**

| Agent | Model | When Claude uses it |
|:------|:------|:-------------------|
| Bash | Inherits | Running terminal commands in a separate context |
| statusline-setup | Sonnet | When you run `/statusline` |
| Claude Code Guide | Haiku | When you ask questions about Claude Code features |

### Create Custom Subagents

Use the `/agents` command or create files in `.claude/agents/` (project) and `~/.claude/agents/` (user). Also `--agents` CLI flag for session-only.

Subagent files use YAML frontmatter for configuration, followed by the system prompt in Markdown:

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices
tools: Read, Glob, Grep
model: sonnet
---

You are a code reviewer. When invoked, analyze the code and provide
specific, actionable feedback on quality, security, and best practices.
```

### Supported Frontmatter Fields

| Field | Required | Description |
|:------|:---------|:-----------|
| `name` | Yes | Unique identifier using lowercase letters and hyphens |
| `description` | Yes | When Claude should delegate to this subagent |
| `tools` | No | Tools the subagent can use. Inherits all if omitted |
| `disallowedTools` | No | Tools to deny, removed from inherited or specified list |
| `model` | No | `sonnet`, `opus`, `haiku`, full model ID, or `inherit` (default) |
| `permissionMode` | No | `default`, `acceptEdits`, `dontAsk`, `bypassPermissions`, or `plan` |
| `maxTurns` | No | Maximum number of agentic turns |
| `skills` | No | Skills to load into context at startup |
| `mcpServers` | No | MCP servers available to this subagent |
| `hooks` | No | Lifecycle hooks scoped to this subagent |
| `memory` | No | Persistent memory scope: `user`, `project`, or `local` |
| `background` | No | Set to `true` to always run as background task |
| `isolation` | No | Set to `worktree` for isolated git worktree |

### Model Choices

- **Model alias**: `sonnet`, `opus`, or `haiku`
- **Full model ID**: e.g., `claude-opus-4-6` or `claude-sonnet-4-6`
- **inherit**: Use same model as main conversation (default)

### Tool Control

Use `tools` field (allowlist) or `disallowedTools` (denylist). Use `Agent(type)` to restrict spawnable subagents.

### MCP Servers Scoped to Subagents

```yaml
---
name: browser-tester
description: Tests features using Playwright
mcpServers:
  - playwright:
      type: stdio
      command: npx
      args: ["-y", "@playwright/mcp@latest"]
  - github
---
```

### Persistent Memory

| Scope | Location | Use when |
|:------|:---------|:---------|
| `user` | `~/.claude/agent-memory/<name>/` | Learnings across all projects |
| `project` | `.claude/agent-memory/<name>/` | Project-specific, shareable via version control |
| `local` | `.claude/agent-memory-local/<name>/` | Project-specific, not checked into version control |

### Hooks in Subagent Frontmatter

All hook events supported. `Stop` hooks automatically converted to `SubagentStop`.

### Invocation

- **Natural language**: name the subagent in your prompt
- **@-mention**: `@"code-reviewer (agent)" look at the auth changes`
- **Session-wide**: `claude --agent code-reviewer` or `agent` setting in `.claude/settings.json`

### Foreground vs Background Execution

- **Foreground**: blocks the main conversation until complete
- **Background**: runs concurrently. Press **Ctrl+B** to background a running task

### Common Patterns

- **Isolate high-volume operations**: delegate tests, docs, logs to subagents to keep main context clean
- **Parallel research**: spawn multiple subagents for independent investigations
- **Chain subagents**: use subagents in sequence for multi-step workflows

### Resume Subagents

Each subagent creates a new instance. Claude uses `SendMessage` tool with the agent's ID to resume existing subagents.

### Auto-compaction

Subagents support automatic compaction at approximately 95% capacity. Configure `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` for earlier compaction.

---

## 9. Common Workflows

### Understand New Codebases

1. Navigate to the project root: `cd /path/to/project`
2. Start Claude Code: `claude`
3. Ask for overview: `give me an overview of this codebase`
4. Dive deeper: `explain the main architecture patterns used here`

### Fix Bugs

1. Share the error: `I'm seeing an error when I run npm test`
2. Ask for recommendations: `suggest a few ways to fix the @ts-ignore in user.ts`
3. Apply the fix: `update user.ts to add the null check you suggested`

### Refactor Code

1. Identify legacy code: `find deprecated API usage in our codebase`
2. Get recommendations: `suggest how to refactor utils.js to use modern JavaScript features`
3. Apply safely: `refactor utils.js to use ES2024 features while maintaining the same behavior`
4. Verify: `run tests for the refactored code`

### Use Plan Mode

Plan Mode instructs Claude to create a plan by analyzing the codebase with read-only operations.

- **Toggle during session**: Shift+Tab to cycle through permission modes
- **Start in Plan Mode**: `claude --permission-mode plan`
- **Headless Plan Mode**: `claude --permission-mode plan -p "Analyze the authentication system"`
- **Edit plan**: Press `Ctrl+G` to open plan in your text editor

### Work with Tests

1. Identify untested code: `find functions in NotificationsService.swift that are not covered by tests`
2. Generate scaffolding: `add tests for the notification service`
3. Add edge cases: `add test cases for edge conditions in the notification service`
4. Run and verify: `run the new tests and fix any failures`

### Create Pull Requests

1. Summarize changes: `summarize the changes I've made to the authentication module`
2. Generate PR: `create a pr`
3. Review and refine: `enhance the PR description with more context`

### Handle Documentation

1. Find undocumented code: `find functions without proper JSDoc comments in the auth module`
2. Generate docs: `add JSDoc comments to the undocumented functions in auth.js`
3. Review: `improve the generated documentation with more context and examples`

### Work with Images

- Drag and drop into the Claude Code window
- Copy and paste with ctrl+v
- Provide path: `Analyze this image: /path/to/your/image.png`

### Reference Files with @

- `@src/utils/auth.js` - reference a single file
- `@src/components` - reference a directory
- `@github:repos/owner/repo/issues` - reference MCP resources

### Extended Thinking

Extended thinking is enabled by default for complex reasoning.

| Scope | How to configure |
|:------|:----------------|
| **Effort level** | `/effort`, `/model`, or `CLAUDE_CODE_EFFORT_LEVEL` env var |
| **`ultrathink` keyword** | Include "ultrathink" in your prompt for high effort on that turn |
| **Toggle shortcut** | Alt+T (Windows/Linux) or Option+T (macOS) |
| **Global default** | `/config` to toggle. Saved as `alwaysThinkingEnabled` |
| **Limit token budget** | `MAX_THINKING_TOKENS` environment variable |

### Resume Conversations

- `claude --continue` continues the most recent conversation
- `claude --resume` opens a conversation picker
- `claude --from-pr 123` resumes sessions linked to a PR
- `/resume` switches to a different conversation during a session
- `/rename` gives sessions descriptive names

### Git Worktrees

```bash
claude --worktree feature-auth    # Named worktree
claude --worktree                 # Auto-generated name
```

Worktrees created at `<repo>/.claude/worktrees/<name>`. Subagents can use `isolation: worktree`.

### Notifications

Use the `Notification` hook event for desktop alerts. Configure in `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

### Unix-style Utility

```bash
# Non-interactive query
claude -p "explain this function"

# Pipe data through Claude
cat build-error.txt | claude -p 'explain the root cause' > output.txt

# Output formats
claude -p "query" --output-format text    # Plain text (default)
claude -p "query" --output-format json    # JSON array with metadata
claude -p "query" --output-format stream-json  # Streaming JSON
```

### Fan Out Across Files

```bash
for file in $(cat files.txt); do
  claude -p "Migrate $file from React to Vue. Return OK or FAIL." \
    --allowedTools "Edit,Bash(git commit *)"
done
```

---

## 10. CLI Reference

### CLI Commands

| Command | Description | Example |
|:--------|:-----------|:--------|
| `claude` | Start interactive session | `claude` |
| `claude "query"` | Start with initial prompt | `claude "explain this project"` |
| `claude -p "query"` | Query via SDK, then exit | `claude -p "explain this function"` |
| `cat file \| claude -p "query"` | Process piped content | `cat logs.txt \| claude -p "explain"` |
| `claude -c` | Continue most recent conversation | `claude -c` |
| `claude -c -p "query"` | Continue via SDK | `claude -c -p "Check for type errors"` |
| `claude -r "<session>" "query"` | Resume session by ID or name | `claude -r "auth-refactor" "Finish this PR"` |
| `claude update` | Update to latest version | `claude update` |
| `claude auth login` | Sign in. Use `--email`, `--sso`, `--console` flags | `claude auth login --console` |
| `claude auth logout` | Log out | `claude auth logout` |
| `claude auth status` | Show auth status as JSON. `--text` for readable output | `claude auth status` |
| `claude agents` | List all configured subagents | `claude agents` |
| `claude mcp` | Configure MCP servers | See MCP documentation |
| `claude remote-control` | Start Remote Control server | `claude remote-control --name "My Project"` |

### CLI Flags

| Flag | Description | Example |
|:-----|:-----------|:--------|
| `--add-dir` | Add additional working directories | `claude --add-dir ../apps ../lib` |
| `--agent` | Specify an agent for the session | `claude --agent my-custom-agent` |
| `--agents` | Define custom subagents via JSON | `claude --agents '{"reviewer":{...}}'` |
| `--allow-dangerously-skip-permissions` | Enable permission bypassing as option | `claude --permission-mode plan --allow-dangerously-skip-permissions` |
| `--allowedTools` | Tools that execute without prompting | `"Bash(git log *)" "Read"` |
| `--append-system-prompt` | Append custom text to default system prompt | `claude --append-system-prompt "Always use TypeScript"` |
| `--append-system-prompt-file` | Load and append system prompt from file | `claude --append-system-prompt-file ./extra-rules.txt` |
| `--betas` | Beta headers for API requests (API key only) | `claude --betas interleaved-thinking` |
| `--channels` | Enable named channel servers | `claude --channels plugin:fakechat@claude-plugins-official` |
| `--chrome` | Enable Chrome browser integration | `claude --chrome` |
| `--continue`, `-c` | Load most recent conversation | `claude --continue` |
| `--dangerously-load-development-channels` | Enable non-allowlisted channels | `claude --dangerously-load-development-channels server:webhook` |
| `--dangerously-skip-permissions` | Skip permission prompts (use with caution) | `claude --dangerously-skip-permissions` |
| `--debug` | Enable debug mode with optional category filtering | `claude --debug "api,mcp"` |
| `--disable-slash-commands` | Disable all skills and commands | `claude --disable-slash-commands` |
| `--disallowedTools` | Tools removed from model context | `"Bash(git log *)" "Edit"` |
| `--effort` | Set effort level: `low`, `medium`, `high`, `max` | `claude --effort high` |
| `--fallback-model` | Fallback model when default is overloaded (print mode) | `claude -p --fallback-model sonnet "query"` |
| `--fork-session` | Create new session ID when resuming | `claude --resume abc123 --fork-session` |
| `--from-pr` | Resume sessions linked to a GitHub PR | `claude --from-pr 123` |
| `--ide` | Auto-connect to IDE on startup | `claude --ide` |
| `--init` | Run initialization hooks and start interactive mode | `claude --init` |
| `--init-only` | Run initialization hooks and exit | `claude --init-only` |
| `--include-partial-messages` | Include partial streaming events | `claude -p --output-format stream-json --include-partial-messages "query"` |
| `--input-format` | Input format for print mode: `text`, `stream-json` | `claude -p --input-format stream-json` |
| `--json-schema` | Get validated JSON output matching a schema (print mode) | `claude -p --json-schema '{"type":"object",...}' "query"` |
| `--maintenance` | Run maintenance hooks and exit | `claude --maintenance` |
| `--max-budget-usd` | Maximum dollar amount for API calls (print mode) | `claude -p --max-budget-usd 5.00 "query"` |
| `--max-turns` | Limit agentic turns (print mode) | `claude -p --max-turns 3 "query"` |
| `--mcp-config` | Load MCP servers from JSON files | `claude --mcp-config ./mcp.json` |
| `--model` | Set model for the session | `claude --model claude-sonnet-4-6` |
| `--name`, `-n` | Set display name for session | `claude -n "my-feature-work"` |
| `--no-chrome` | Disable Chrome browser integration | `claude --no-chrome` |
| `--no-session-persistence` | Disable session persistence (print mode) | `claude -p --no-session-persistence "query"` |
| `--output-format` | Output format: `text`, `json`, `stream-json` | `claude -p "query" --output-format json` |
| `--permission-mode` | Begin in specified permission mode | `claude --permission-mode plan` |
| `--permission-prompt-tool` | MCP tool to handle permission prompts (non-interactive) | `claude -p --permission-prompt-tool mcp_auth_tool "query"` |
| `--plugin-dir` | Load plugins from a directory (session only) | `claude --plugin-dir ./my-plugins` |
| `--print`, `-p` | Print response without interactive mode | `claude -p "query"` |
| `--remote` | Create a new web session on claude.ai | `claude --remote "Fix the login bug"` |
| `--remote-control`, `--rc` | Start with Remote Control enabled | `claude --remote-control "My Project"` |
| `--resume`, `-r` | Resume session by ID or name | `claude --resume auth-refactor` |
| `--session-id` | Use a specific session ID (must be valid UUID) | `claude --session-id "550e8400-..."` |
| `--setting-sources` | Comma-separated list of setting sources | `claude --setting-sources user,project` |
| `--settings` | Path to additional settings JSON file | `claude --settings ./settings.json` |
| `--strict-mcp-config` | Only use MCP servers from `--mcp-config` | `claude --strict-mcp-config --mcp-config ./mcp.json` |
| `--system-prompt` | Replace entire system prompt | `claude --system-prompt "You are a Python expert"` |
| `--system-prompt-file` | Load system prompt from file | `claude --system-prompt-file ./custom-prompt.txt` |
| `--teleport` | Resume a web session locally | `claude --teleport` |
| `--teammate-mode` | Agent team display: `auto`, `in-process`, `tmux` | `claude --teammate-mode in-process` |
| `--tools` | Restrict available built-in tools | `claude --tools "Bash,Edit,Read"` |
| `--verbose` | Enable verbose logging | `claude --verbose` |
| `--version`, `-v` | Output version number | `claude -v` |
| `--worktree`, `-w` | Start in isolated git worktree | `claude -w feature-auth` |

### System Prompt Flags

| Flag | Behavior | Example |
|:-----|:---------|:--------|
| `--system-prompt` | Replaces the entire default prompt | `claude --system-prompt "You are a Python expert"` |
| `--system-prompt-file` | Replaces with file contents | `claude --system-prompt-file ./prompts/review.txt` |
| `--append-system-prompt` | Appends to the default prompt | `claude --append-system-prompt "Always use TypeScript"` |
| `--append-system-prompt-file` | Appends file contents to default prompt | `claude --append-system-prompt-file ./style-rules.txt` |

`--system-prompt` and `--system-prompt-file` are mutually exclusive. The append flags can be combined with either.

---

## 11. Best Practices

### Key Principle

Claude's context window fills up fast, and performance degrades as it fills. The context window holds your entire conversation, every file Claude reads, and every command output. Track context usage continuously.

### Give Claude a Way to Verify Its Work

Claude performs dramatically better when it can verify its own work: run tests, compare screenshots, and validate outputs.

| Strategy | Before | After |
|:---------|:-------|:------|
| **Provide verification criteria** | "implement a function that validates email addresses" | "write a validateEmail function. example test cases: user@example.com is true, invalid is false. run the tests after implementing" |
| **Verify UI changes visually** | "make the dashboard look better" | "[paste screenshot] implement this design. take a screenshot and compare it" |
| **Address root causes** | "the build is failing" | "the build fails with this error: [paste]. fix it and verify the build succeeds" |

### Explore First, Then Plan, Then Code

Use Plan Mode to separate exploration from execution:

1. **Explore**: Enter Plan Mode. Claude reads files and answers questions without making changes.
2. **Plan**: Ask Claude to create a detailed implementation plan. Press Ctrl+G to edit in your editor.
3. **Implement**: Switch to Normal Mode. Let Claude code, verifying against its plan.
4. **Commit**: Ask Claude to commit and create a PR.

> Planning is most useful when uncertain about approach, when changes modify multiple files, or when unfamiliar with code. If you could describe the diff in one sentence, skip the plan.

### Provide Specific Context

| Strategy | Before | After |
|:---------|:-------|:------|
| **Scope the task** | "add tests for foo.py" | "write a test for foo.py covering the edge case where user is logged out. avoid mocks." |
| **Point to sources** | "why does ExecutionFactory have a weird api?" | "look through ExecutionFactory's git history and summarize how its api came to be" |
| **Reference patterns** | "add a calendar widget" | "look at how existing widgets are implemented. HotDogWidget.php is a good example. follow the pattern." |
| **Describe symptoms** | "fix the login bug" | "users report login fails after session timeout. check auth flow in src/auth/, especially token refresh." |

### Provide Rich Content

- Reference files with `@` instead of describing where code lives
- Paste images directly (copy/paste or drag and drop)
- Give URLs for documentation and API references
- Pipe in data: `cat error.log | claude`
- Let Claude fetch what it needs using Bash, MCP, or file reads

### Configure Your Environment

#### Write an Effective CLAUDE.md

Run `/init` to generate a starter file, then refine over time. Keep it concise.

| Include | Exclude |
|:--------|:--------|
| Bash commands Claude can't guess | Anything Claude can figure out by reading code |
| Code style rules that differ from defaults | Standard language conventions Claude already knows |
| Testing instructions and preferred test runners | Detailed API documentation (link instead) |
| Repository etiquette (branch naming, PR conventions) | Information that changes frequently |
| Architectural decisions specific to your project | Long explanations or tutorials |
| Developer environment quirks | File-by-file descriptions of the codebase |
| Common gotchas or non-obvious behaviors | Self-evident practices |

#### Configure Permissions

Use `/permissions` to allowlist safe commands or `/sandbox` for OS-level isolation.

#### Use CLI Tools

Tell Claude to use tools like `gh`, `aws`, `gcloud`, `sentry-cli`. These are the most context-efficient way to interact with external services.

#### Connect MCP Servers

`claude mcp add` to connect external tools like Notion, Figma, or your database.

#### Set Up Hooks

Use hooks for actions that must happen every time with zero exceptions. Claude can write hooks for you.

#### Create Skills

Create `SKILL.md` files in `.claude/skills/` to give Claude domain knowledge and reusable workflows.

#### Create Custom Subagents

Define specialized assistants in `.claude/agents/` that Claude can delegate to.

#### Install Plugins

Run `/plugin` to browse the marketplace.

### Communicate Effectively

- Ask codebase questions you'd ask a senior engineer
- Let Claude interview you for larger features: "Interview me in detail using the AskUserQuestion tool"

### Manage Sessions

- **Esc**: stop Claude mid-action
- **Esc+Esc** or `/rewind`: restore previous state
- `/clear`: reset context between unrelated tasks
- `/compact`: summarize context when it gets large
- `/btw`: side questions that don't enter history
- Use subagents for investigation to keep main context clean
- `--continue` / `--resume` to pick up where you left off

### Automate and Scale

- `claude -p "prompt"` for non-interactive mode in CI, scripts
- Run multiple parallel sessions (Desktop app, web, agent teams)
- Fan out across files with loops calling `claude -p`

### Common Failure Patterns

- **Kitchen sink session**: using one session for unrelated tasks. Fix: `/clear` between tasks.
- **Over-correcting**: correcting Claude repeatedly. Fix: after two fails, `/clear` with better prompt.
- **Over-specified CLAUDE.md**: too long, Claude ignores half. Fix: ruthlessly prune.
- **Trust-then-verify gap**: plausible code without edge cases. Fix: always provide verification.
- **Infinite exploration**: unscoped investigation fills context. Fix: scope narrowly or use subagents.

---

## 12. Security

### Security Foundation

Claude Code is built with security at its core, developed according to Anthropic's comprehensive security program. Learn more at [Anthropic Trust Center](https://trust.anthropic.com).

### Permission-based Architecture

Claude Code uses strict read-only permissions by default. When additional actions are needed, Claude Code requests explicit permission. Users control whether to approve actions once or allow them automatically.

### Built-in Protections

- **Sandboxed bash tool**: Sandbox bash commands with filesystem and network isolation. Enable with `/sandbox`.
- **Write access restriction**: Claude Code can only write to the folder where it was started and its subfolders.
- **Prompt fatigue mitigation**: Support for allowlisting frequently used safe commands.
- **Accept Edits mode**: Batch accept multiple edits while maintaining permission prompts for commands.

### Prompt Injection Protections

- **Permission system**: Sensitive operations require explicit approval
- **Context-aware analysis**: Detects potentially harmful instructions
- **Input sanitization**: Prevents command injection
- **Command blocklist**: Blocks risky commands like `curl` and `wget` by default

### Privacy Safeguards

- Limited retention periods for sensitive information
- Restricted access to user session data
- User control over data training preferences

### Additional Safeguards

- **Network request approval**: Tools making network requests require user approval by default
- **Isolated context windows**: Web fetch uses a separate context window
- **Trust verification**: First-time codebase runs and new MCP servers require trust verification
- **Command injection detection**: Suspicious bash commands require manual approval even if allowlisted
- **Fail-closed matching**: Unmatched commands default to requiring manual approval
- **Natural language descriptions**: Complex bash commands include explanations
- **Secure credential storage**: API keys and tokens are encrypted

> **Warning (Windows WebDAV):** When running Claude Code on Windows, do not enable WebDAV or allow access to paths like `\\*` that may contain WebDAV subdirectories. WebDAV has been deprecated by Microsoft due to security risks and may allow Claude Code to trigger network requests to remote hosts, bypassing the permission system.

### Best Practices

1. Review suggested commands before approval
2. Avoid piping untrusted content directly to Claude
3. Verify proposed changes to critical files
4. Use virtual machines (VMs) for scripts, especially when interacting with external web services
5. Report suspicious behavior with `/feedback`

### Cloud Execution Security

- **Isolated virtual machines**: Each cloud session runs in an isolated VM
- **Network access controls**: Network access is limited by default
- **Credential protection**: Authentication through secure proxy with scoped credentials
- **Branch restrictions**: Git push restricted to current working branch
- **Audit logging**: All operations logged for compliance
- **Automatic cleanup**: Cloud environments terminated after session completion

### Remote Control

Sessions work differently: the web interface connects to a Claude Code process on your local machine. All code execution stays local. The connection uses multiple short-lived, narrowly scoped credentials over TLS.

### Team Security

- Use managed settings to enforce organizational standards
- Share approved permission configurations through version control
- Train team members on security best practices
- Monitor usage through OpenTelemetry metrics
- Audit settings changes with `ConfigChange` hooks

---

## 13. Troubleshooting

### Quick Reference

| What you see | Solution |
|:-------------|:---------|
| `command not found: claude` or `'claude' is not recognized` | Fix your PATH (see below) |
| `syntax error near unexpected token '<'` | Install script returns HTML (see below) |
| `curl: (56) Failure writing output to destination` | Download script first, then run it |
| `Killed` during install on Linux | Add swap space for low-memory servers |
| `TLS connect error` or `SSL/TLS secure channel` | Update CA certificates |
| `Failed to fetch version` or can't reach download server | Check network and proxy settings |
| `irm is not recognized` or `&& is not valid` | Use the right command for your shell |
| `Claude Code on Windows requires git-bash` | Install or configure Git Bash |
| `Error loading shared library` | Wrong binary variant (musl/glibc mismatch) |
| `Illegal instruction` on Linux | Architecture mismatch |
| `dyld: cannot load` or `Abort trap` on macOS | Binary incompatibility |
| `Invoke-Expression: Missing argument in parameter list` | Install script returns HTML |
| `App unavailable in region` | Not available in your country |
| `unable to get local issuer certificate` | Configure corporate CA certificates |
| `OAuth error` or `403 Forbidden` | Fix authentication |

### Debug Installation Problems

#### Check Network Connectivity

```bash
curl -sI https://storage.googleapis.com
```

If behind a corporate proxy:

```bash
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080
curl -fsSL https://claude.ai/install.sh | bash
```

#### Verify Your PATH

The installer places `claude` at `~/.local/bin/claude`. Check if it's in PATH:

**macOS/Linux:**

```bash
echo $PATH | tr ':' '\n' | grep local/bin
# If missing:
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc  # or ~/.bashrc
source ~/.zshrc
```

**Windows PowerShell:**

```powershell
$env:PATH -split ';' | Select-String 'local\\bin'
# If missing:
$currentPath = [Environment]::GetEnvironmentVariable('PATH', 'User')
[Environment]::SetEnvironmentVariable('PATH', "$currentPath;$env:USERPROFILE\.local\bin", 'User')
```

#### Check for Conflicting Installations

```bash
which -a claude
npm -g ls @anthropic-ai/claude-code 2>/dev/null
```

Keep only one. Native install at `~/.local/bin/claude` is recommended.

#### Check Directory Permissions

```bash
test -w ~/.local/bin && echo "writable" || echo "not writable"
# Fix:
sudo mkdir -p ~/.local/bin
sudo chown -R $(whoami) ~/.local
```

### Common Installation Issues

#### Install Script Returns HTML

You see `syntax error near unexpected token '<'`. This means the URL returned HTML instead of the install script. If it says "App unavailable in region," Claude Code is not available in your country.

**Solutions:** Use Homebrew (`brew install --cask claude-code`) or WinGet (`winget install Anthropic.ClaudeCode`), or retry after a few minutes.

#### `command not found: claude`

The install directory isn't in your PATH. See "Verify your PATH" above.

#### `curl: (56) Failure writing output`

Network connection broke. Test: `curl -fsSL https://storage.googleapis.com -o /dev/null`. Use alternative install method if needed.

#### TLS or SSL Connection Errors

Update CA certificates:

```bash
# Ubuntu/Debian
sudo apt-get update && sudo apt-get install ca-certificates

# macOS
brew install ca-certificates
```

Windows: enable TLS 1.2 in PowerShell:

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```

Corporate proxies: `export NODE_EXTRA_CA_CERTS=/path/to/corporate-ca.pem`

#### `Failed to fetch version`

`storage.googleapis.com` is blocked. Set `HTTPS_PROXY` or use alternative install method.

#### Windows: `irm` or `&&` Not Recognized

- `irm` not recognized: you're in CMD, not PowerShell. Open PowerShell or use CMD installer.
- `&&` not valid: you're in PowerShell using CMD syntax. Use `irm https://claude.ai/install.ps1 | iex`.

#### Windows: "Claude Code on Windows requires git-bash"

Install Git for Windows from git-scm.com. If already installed but not detected:

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

#### Linux: musl/glibc Mismatch

If you see `Error loading shared library libstdc++.so.6`:

```bash
ldd /bin/ls | head -1  # Check which libc
```

On musl (Alpine): `apk add libgcc libstdc++ ripgrep`

#### `Illegal instruction` on Linux

Binary doesn't match CPU architecture. Check: `uname -m`.

#### `dyld: cannot load` on macOS

Binary incompatible with macOS version. Requires macOS 13.0+. Try Homebrew.

#### WSL Issues

- **npm detection**: Run `npm config set os linux` or install with `--force --no-os-check`
- **Node not found**: Ensure WSL uses Linux node, not Windows. Check `which npm`.
- **nvm conflicts**: Load nvm properly in `~/.bashrc`:
  ```bash
  export NVM_DIR="$HOME/.nvm"
  [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
  ```

#### WSL2 Sandbox

Requires `bubblewrap` and `socat`:

```bash
sudo apt-get install bubblewrap socat  # Ubuntu/Debian
```

WSL1 does not support sandboxing.

#### Permission Errors During Installation

Check directory permissions or switch from npm to native installer.

#### Install Hangs in Docker

Set a working directory:

```dockerfile
WORKDIR /tmp
RUN curl -fsSL https://claude.ai/install.sh | bash
```

#### Claude Desktop Overrides CLI

If older Claude Desktop overrides `claude` command, update Claude Desktop to latest version.

### Authentication Issues

#### Repeated Permission Prompts

Use `/permissions` to allowlist safe commands.

#### OAuth Error: Invalid Code

Press Enter to retry quickly. Type `c` to copy URL if browser doesn't open.

#### 403 Forbidden After Login

- Verify subscription at claude.ai/settings
- Confirm Console role includes "Claude Code" or "Developer"
- Check for proxy interference

#### "This organization has been disabled" with Active Subscription

An `ANTHROPIC_API_KEY` environment variable is overriding your subscription:

```bash
unset ANTHROPIC_API_KEY
claude
```

Remove from `~/.zshrc` / `~/.bashrc` permanently.

#### OAuth Login Fails in WSL2

```bash
export BROWSER="/mnt/c/Program Files/Google/Chrome/Application/chrome.exe"
claude
```

Or press `c` to copy the OAuth URL manually.

### Configuration File Locations

| File | Purpose |
|:-----|:--------|
| `~/.claude/settings.json` | User settings |
| `.claude/settings.json` | Project settings (committed) |
| `.claude/settings.local.json` | Local project settings (not committed) |
| `~/.claude.json` | Global state (theme, OAuth, MCP servers) |
| `.mcp.json` | Project MCP servers (committed) |
| `managed-mcp.json` | Managed MCP servers |
| Managed settings | Server-managed, MDM/OS-level, or file-based |

### Performance Issues

#### High CPU or Memory

- Use `/compact` regularly
- Close and restart between major tasks
- Add large build directories to `.gitignore`

#### Command Hangs

Press Ctrl+C to cancel. If unresponsive, close terminal and restart.

#### Search Issues

Install system `ripgrep`:

```bash
brew install ripgrep          # macOS
winget install BurntSushi.ripgrep.MSVC  # Windows
sudo apt install ripgrep      # Ubuntu/Debian
apk add ripgrep               # Alpine
```

Set `USE_BUILTIN_RIPGREP=0` in environment.

#### Slow Search on WSL

Move project to Linux filesystem (`/home/`) rather than Windows filesystem (`/mnt/c/`). Or use native Windows.

### IDE Issues

#### JetBrains on WSL2

WSL2 networking may prevent IDE detection. Configure Windows Firewall or switch to mirrored networking:

```ini
# .wslconfig
[wsl2]
networkingMode=mirrored
```

#### Esc Key in JetBrains

Go to Settings > Tools > Terminal, uncheck "Move focus to the editor with Escape".

### Markdown Formatting Issues

- Ask Claude to add language tags to code blocks
- Set up PostToolUse hooks for automatic formatting
- Include formatting requirements in CLAUDE.md

### Get More Help

1. Use `/feedback` to report problems directly to Anthropic
2. Check [GitHub issues](https://github.com/anthropics/claude-code)
3. Run `/doctor` to diagnose issues (checks installation, settings, MCP servers, keybindings, context usage)
4. Ask Claude directly about its capabilities - Claude has built-in access to its documentation
