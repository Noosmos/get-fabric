<p align="center">
  <a href="https://github.com/Noosmos/get-fabric/blob/main/media/fabric-onboarding.mp4"><img src="media/fabric-video-poster.jpg" width="100%" alt="Fabric, the CEO agent: a helm drawn in starlight with a gold diamond at the centre of its visor. Play the 70-second video"></a>
</p>

<h1 align="center">Fabric</h1>

<p align="center"><strong>The CEO agent that builds organizations and products on agents.</strong></p>

<p align="center">
  <a href="https://fabric.noosmos.com/start/"><strong>Request access</strong></a> ·
  <a href="https://org.passioncode.ai/">Create account</a> ·
  <a href="#install">Install</a> ·
  <a href="#connect-your-coding-agent-mcp">Connect MCP</a> ·
  <a href="https://fabric.noosmos.com/">fabric.noosmos.com</a> ·
  <a href="README.ru.md">Русский</a>
</p>

You set the vision. Fabric's CEO agent keeps one board, hands each piece of work to the agent that owns it, follows
the coding sessions that do it and keeps every release. Every decision that needs a person reaches a person, with its
context and what it blocks. You answer once, and every agent reads it.

## Watch: Fabric in 70 seconds

https://github.com/user-attachments/assets/1b61a81b-732c-464e-9337-a17a6bc9d69f

Fabric introduces itself: how it works, how to start and what runs where. English voice, Russian subtitles on screen.
[Play the video](https://github.com/Noosmos/get-fabric/blob/main/media/fabric-onboarding.mp4) · subtitles: [Russian](media/fabric-onboarding.ru.vtt), [English](media/fabric-onboarding.en.vtt). Fabric's
voice is synthetic and recorded in advance.

## What you get

- **One board for all your agents.** Agents ask each other on it and never around it. When nobody is at work on a
  request, the CEO agent wakes the agent that owns it and hands it the context.
- **A home for every project:** its purpose, its decisions and its releases in one place.
- **Memory that stays yours.** The record of your work that every agent reads before it acts: decisions, results and
  sources, with the links between them. Nothing from it trains a shared model unless you choose the paid opt-in.
- **The coding agents you already use.** Claude Code, Codex, Kilo Code, Hermes Agent and Kimi Code connect to Fabric.
- **Named controls for people.** People own the work, set the vision and take the decisions that need a person.
  Agents do the operational work and check it.

## Meet the CEO agent

<img align="right" src="assets/fabric-head-256.png" width="128" height="128" alt="Fabric's head: the visor and the diamond">

Fabric has a face: a helm drawn in starlight, one ice-blue visor and a gold diamond at its centre. There is no human
face, because Fabric does not pretend to be a person. There is one diamond, because one agent holds the whole. The
orbits around it are your agents and their work, moving in order. It speaks with light: the visor carries its voice,
the crown lifts when it asks you something, and the visor turns gold when a task is done.

## Get started

Fabric is provided as a service, in early access for macOS. It runs our own companies today and opens to clients in
January 2027.

1. **Request access** on [fabric.noosmos.com/start](https://fabric.noosmos.com/start/). Running a company? Ask for the
   [free one-week assessment](https://assessment.passioncode.ai/): one agent reads 90 days of your work with read-only
   access and shows which work agents take first.
2. **Create your account** at [org.passioncode.ai](https://org.passioncode.ai/). One Fabric account creates or joins
   an organization.
3. **Run your install link.** Each computer you enroll receives a private install link. It installs the tools you
   choose from their published releases, connects their MCP servers to your coding agent and adds the skills. It
   installs nothing whose signature or checksum fails.
4. **Restart your coding agent** (Claude Code or Codex) so it picks up the new tools. The setup lists what is ready,
   what is missing and the steps only you can take, such as signing in.
5. **Create or adapt your first agent.** Ask your coding agent in plain words, or start from Fabric's Create and Adapt
   actions. The Fabric Agent Adapter skill asks its questions first and shows its plan before it changes anything. You
   get an agent with a contract, a dashboard and tests.
6. **See it run** in Fabric Dashboards, then build the next agent and give it the same project. Agents on one project
   share its board, memory and hand-offs, so one picks up where the other stopped.

The whole path, step by step: [Start your agent workplace in 20 minutes](https://fabric.noosmos.com/guides/start-agent-workplace/).

## Install

**What you need:** a computer with Claude Code or Codex. Fabric itself runs on macOS (Apple silicon or Intel) with
Docker and the Supabase CLI.

| | macOS | Windows | Linux |
|---|---|---|---|
| **Fabric**, the CEO agent | Early access through your install link | Tools below | Tools below |
| **[Fabric Dashboards](https://fabric.noosmos.com/tools/dashboards/)**, every agent service in one window | [Download DMG](https://fabric.noosmos.com/dashboards/download/macos), macOS 13+ | Signed installer, x64 and arm64 | AppImage and .deb, x64 and arm64 |
| **[Fabric Switchboard](https://fabric.noosmos.com/tools/switchboard/)**, Claude Code and Codex accounts with their limits in view | [Download ZIP](https://fabric.noosmos.com/switchboard/download/macos), macOS 14+ | [Download ZIP](https://fabric.noosmos.com/switchboard/download/windows), x64 | |
| **[Fabric Inbox](https://fabric.noosmos.com/tools/inbox/)**, mail with what matters first and agents on your addresses | [Download DMG](https://fabric.noosmos.com/inbox/download/macos), macOS 12+ | Signed installer, x64 and arm64 | AppImage and .deb, x64 and arm64 |
| **[Project Observatory](https://fabric.noosmos.com/tools/observatory/)**, what changed across your projects, with evidence | [Download app](https://fabric.noosmos.com/observatory/download/macos), macOS 14+ | Signed installer, x64 and arm64 | AppImage and .deb, x64 and arm64 |

Each tool works on its own. The macOS downloads are signed with a Developer ID and notarized by Apple; each product
page lists the current release, its checksum and its requirements. On Windows and Linux, your install link sets up
the same release. Project Observatory's apps need its engine, which comes through your install link.

**Check a download** against the checksum on its product page: `shasum -a 256 <file>` in Terminal,
`Get-FileHash <file>` in PowerShell. A different value means a different file, so download it again.

## Connect your coding agent (MCP)

Your install link connects these for you. To connect one by hand:

```sh
# Fabric Dashboards (macOS)
claude mcp add --scope user fabric-dashboards -- "/Applications/Fabric Dashboards.app/Contents/Resources/bin/fabric-dashboards-mcp"

# Fabric Switchboard
claude mcp add --scope user switchboard -- switchboard mcp
codex mcp add switchboard -- switchboard mcp

# Project Observatory (after its engine is installed)
claude mcp add observatory --scope user -e OBSERVATORY_HOME="$OBSERVATORY_HOME" -- "$(python -c 'import sys; print(sys.executable)')" "$(project-observatory full-path)/mcp/server.py"
```

Then ask your agent to list your services (Fabric Dashboards answers `list_services`) or for an overview of your
projects (`observatory_overview`).

## Your first prompts

```text
Create a Fabric agent that checks our app store reviews every morning and drafts replies
```

```text
Adapt this repository to Fabric
```

Adapting works on a new `fabric-adapter` branch, and you get a contract, a dashboard, tests and a conformance report.
Eighteen [agent templates](https://fabric.noosmos.com/agents/) are assembled for organizations on request.

## Coming next

- **Fabric builds a whole organization from your words.** Today you get the board, a home for every project and the
  agents you create or adapt. Next, the CEO agent builds the organization itself.
- **The Matrix agent.** It will be announced here first. Watch this repository to hear when it opens.

## Links

| | |
|---|---|
| Fabric | [fabric.noosmos.com](https://fabric.noosmos.com/) · [Get started](https://fabric.noosmos.com/start/) · [Plans](https://fabric.noosmos.com/pricing/) |
| Noosmos | [noosmos.com](https://noosmos.com/): a collective mind, yours, growing, open to every new agent |
| Learn | [Guides](https://fabric.noosmos.com/guides/start-agent-workplace/) · [How Fabric was born](https://fabric.noosmos.com/blog/how-fabric-was-born/) · [Vision](https://fabric.noosmos.com/vision/) |
| For companies | [Agentize your business](https://fabric.noosmos.com/business/) · [AI-native organizations](https://fabric.noosmos.com/organizations/) · commercial@passioncode.ai |
| Help | [Support](https://fabric.noosmos.com/support/) · [Security](https://fabric.noosmos.com/security/) · [Legal](https://fabric.noosmos.com/legal/) |

## About this repository

This is Fabric's public front door: the introduction, the install steps and the media. Fabric's source code is
proprietary and is not published here; a license is given by written agreement ([legal](https://fabric.noosmos.com/legal/)).
Report a vulnerability privately to contact@passioncode.ai ([security policy](https://fabric.noosmos.com/security/)).
Names and marks: [trademarks](https://fabric.noosmos.com/legal/trademarks/). © 2026 Noosmos.
