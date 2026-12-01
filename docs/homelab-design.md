# HomeLab design

I use a Raspberry Pi for DNS and a headless Ubuntu mini PC for Linux development and containers. Windows is where I open the apps and make approval decisions. The next build gives Claude and Codex a shared home for small tasks and ongoing projects, with separate files and chats for each project and a way to send tasks between existing chats.

The Pi-hole, Ubuntu, Cockpit, and basic Docker milestones have evidence in the build journals. The two-app workflow and the handoff are designs awaiting a live test. See the [plan tree](homelab-plan.md) for order and acceptance checks.

## Machines and connections

```mermaid
flowchart LR
    Windows[Windows desktop] -->|SSH administration on the LAN| Ubuntu[Ubuntu compute host]
    Windows -.->|Planned: two app SSH sessions| Ubuntu
    Ubuntu --> Projects[Project files, builds and containers]
    Ubuntu -.-> Sessions[Project catalog, interactive chats and local handoff]
    Client[Selected desktop DNS client] --> Pi[Raspberry Pi with Pi-hole]
    Pi --> Resolver[Upstream resolver]
```

| Component | Role | Status |
| --- | --- | --- |
| Windows desktop | Administration, native Codex and Claude interfaces, local approval prompts and Windows-specific work | Desktop DNS pilot captured. Dual app SSH sessions planned. |
| Raspberry Pi 4 | Pi-hole and client DNS testing | Allowed, blocked and restored lookups verified. One private export structurally checked. |
| Ubuntu Server mini PC | Linux project files, builds, tests, Cockpit and Docker Compose | SSH after reboot, the Cockpit dashboard, Docker's test container and CLI versions captured. |
| Home LAN | Current path for trusted devices and lab administration | The access point shares the household LAN. An isolated lab network would be a separate build. |
| Private mesh connection | Optional access to the mini PC from outside the LAN | Enrollment, policy and SSH reachability need to be checked together before relying on it. |

The Pi has a separate job so a mini PC restart or container test does not take down Pi-hole. DNS changes start on a chosen client with a recorded rollback. Wider use depends on the DNS recovery checks in the plan.

An SSH session runs its Linux commands on Ubuntu. Tests, compilers and containers use the mini PC's CPU and memory. The Windows apps display the chats and collect my approval decisions. Claude and Codex use their hosted models for inference. Each provider needs a working sign-in for its own session. [Codex SSH projects](https://learn.chatgpt.com/docs/remote-connections#connect-to-an-ssh-host) · [Claude Desktop SSH](https://code.claude.com/docs/en/desktop#ssh-sessions)

## Two interactive assistants

I open a project's Ubuntu folder in each Windows app. A project can have several Claude and Codex chats for work such as design, implementation and debugging. Either assistant can plan, edit, run tests and ask for approval. One assistant owns edits to a checkout at a time. For parallel work on a Git project, give each assistant a separate worktree and choose who integrates the changes. A plain folder is enough for the first trial.

### Project storage and identity

Project folders have stable names, such as `~/projects/report-tool/` or `~/projects/test-fixtures/`. Existing folders can be registered where they are. A new workday starts in the same folder with the same saved chats. Dates are metadata for sorting and history. This HomeLab layout is one example. Other projects can choose their own combination of code, docs, tests and deployment folders.

```text
~/projects/
├── homelab/
│   ├── infrastructure/
│   │   ├── dns/           DNS configuration and utilities
│   │   ├── hosts/         Host configuration and baselines
│   │   └── containers/    Compose definitions and deployment scripts
│   ├── operations/
│   │   ├── runbooks/      Setup, maintenance and recovery procedures
│   │   ├── changes/       Change records and verification results
│   │   └── evidence/      Private screenshots and diagnostic captures
│   └── portfolio/        Public HomeLab Git checkout
└── <project-name>/        Independent project workspace
```

Keep service definitions in `infrastructure/` and procedures, changes and results in `operations/`. Write reviewed portfolio documentation and examples in `portfolio/`. Keep Docker volume data, provider chat sessions and private backups in their respective storage locations. Independent projects each get a named workspace and can start as plain folders. The [chat transfer](#continue-a-codex-chat-on-the-mini-pc) uses the portfolio checkout as its matching Git project.

Each project uses one canonical directory and a permanent catalog ID. Use the project README for the purpose, how to run or test it, and the current checkpoint. The local catalog discovers project folders directly under configured roots and retains project IDs as new folders appear. A project can also be registered by its exact path. The catalog records native chat references and archives projects by status. Each live chat continues in its native app. The portfolio gets reviewed documentation and test outcomes.

I verified the HomeLab layout and discovery of a scratch folder on Ubuntu, then confirmed that commands from a Codex Desktop chat ran in the pilot folder. [Workspace pilot results](../journal/workspace-pilot.md)

| Record | What it stores | How it stays organized |
| --- | --- | --- |
| Project | Permanent ID, display name, canonical workspace path and archive state | The ID survives display-name changes. A folder move requires updating the path and verifying that both apps can still reopen the chats. |
| Chat | Project ID, provider, native chat ID and optional label | One project can link many chats per provider. Labels help with selection. Delivery uses the exact chat ID. |
| Handoff | Project ID, source and destination chat IDs, request ID and delivery state | Replies go to the original sender within that project. Track delivery and retry state without copying full transcripts. |

Keep the catalog in a private SQLite database outside the project directories. The initial catalog records projects and chat references. Delivery records, paginated search, and app integration remain follow-up work. The design sets no project-count limit. Disk and backup capacity constrain how much history can be stored. Saved projects can stay on disk while their sessions are closed. Running jobs use CPU and RAM, so measure concurrent work separately.

Chat transcripts stay in the original providers' session stores. Back up project data and the catalog privately. As part of recovery, verify that restored mappings still open the intended project and conversations. Provider session history has its own retention and recovery behavior.

The handoff is the equivalent of asking one chat to message the other, without needing to copy the text myself. I ask Codex to pass a failing test and the expected result to Claude. The request lands in Claude's existing project chat. Claude can inspect or fix the test using its regular permissions, then send the outcome into the original Codex chat. The same path works in the other direction once verified.

```mermaid
sequenceDiagram
    actor User
    participant Codex as Existing Codex chat
    participant Helper as Local handoff helper on Ubuntu
    participant Claude as Existing Claude chat
    User->>Codex: Ask Claude to take over a named test
    Codex->>Helper: Send task, project and source references
    Helper->>Claude: Deliver to the registered Claude inbox
    Claude-->>User: Ask for approval if a tool needs it
    Claude->>Helper: Return outcome and test evidence
    Helper->>Codex: Queue the correlated reply in the original chat
```

### Local delivery design

Start with a small helper invoked for each send. Resolve the source and destination from the registered project and verify both chat IDs belong to it. If several chats could receive the task, require a choice. Recheck the running session's endpoint after reconnect or restart. A message carries a unique request ID, project ID, direction, a short task or result, any relevant file references, and the request ID it answers. Source labels make it clear that the text comes from a peer. A peer request does not grant user approval. The helper needs neither provider credentials nor a new network listener for local delivery.

| Direction | Candidate interface | Proof required |
| --- | --- | --- |
| Claude → Codex | `codex queue` addressed to the existing thread | Confirm the installed CLI and the Desktop SSH host support the queue and use the right runtime or store. Check the live chat for the incoming message. |
| Codex → Claude | Claude Code's same-user inbox socket | Confirm the actual Desktop SSH session has an inbox, find its supported message format and test delivery under its inbound policy. |
| Return to sender | The receiver posts a result tied to the original request ID | Confirm the reply lands in the original chat and retains the project context. The enqueue receipt cannot establish that the work ran. |

OpenAI documents queueing text for an existing Codex session. Anthropic documents a local inbox for a running Claude Code session. Those interfaces provide a route to test. Their behavior together in the lab's Desktop SSH sessions is still unverified. Keep the original session owners and present approvals in the usual app. Opening a second Claude process with `--resume` against a live Desktop session can create two writers to the conversation. [Codex queue](https://learn.chatgpt.com/docs/developer-commands#codex-queue) · [Claude inbox socket](https://code.claude.com/docs/en/cross-session-messaging#the-sessions-inbox-socket) · [Claude Desktop reconnect behavior](https://code.claude.com/docs/en/desktop#reopen-a-session-after-you-quit-desktop)

For the first implementation, allow one requested handoff and its reply per exchange. Track **queued**, **observed in chat**, **replied**, or **failed/uncertain** using the request ID. Stop on a refused or stale target, a mismatched project, an expired request, or uncertain delivery. Check the target before retrying so a duplicate cannot start another edit. If direct delivery is unavailable, the shared project can still carry a handoff note for the next interactive turn.

### Acceptance checks

1. Both apps open a disposable Ubuntu folder, report Linux and the same path, and retain two separate conversations.
2. Send a unique harmless prompt each way. Observe each delivery and the correlated reply in the original two chats. A new conversation or background reviewer fails this check.
3. Exercise an ordinary permission prompt in each app. Confirm denial prevents the action and approval allows the intended action. Test Claude's held or refused inbound message separately from tool approval.
4. Exercise a busy chat, a repeat request and a stale or wrong project registration. Record how each stops or resumes. Verify that the helper ends after the requested exchange.
5. Disconnect and reconnect the Windows client, then reopen both chats. Record separately whether the history returned, the original process continued, and a new handoff worked.
6. Register two project folders with similar names and several chats. Give two chats the same label. Verify that a message and reply land only in the exact selected sessions and that a wrong-project target is rejected. Rename a project's display name, archive and reopen it, then restore a test copy of the catalog and verify the IDs and workspace mappings. Page through a larger synthetic catalog to check that older projects remain findable.

## Continue a Codex chat on the mini PC

Both CLI sign-ins are complete on Ubuntu. I created a Codex chat fork in a clean Windows checkout of HomeLab and verified that two earlier messages and their replies are available in the fork. Codex Desktop access to the mini PC, the transfer, and terminal resume still need a live test.

Use the existing Ubuntu installation on the mini PC. Connect Codex over SSH and save the same Git project on both hosts, using the same repository subdirectory if applicable. Reuse a matching checkout on Ubuntu or clone the public repository once into `~/projects/homelab/portfolio/` for this transfer. Fork the chat on its source host and use Codex Handoff on the fork. The destination receives the conversation and Git changes in a worktree. Check that the older messages are present, then test reopening the fork by session ID with `codex resume` on Ubuntu. Run `hostname` and `pwd` on the next turn to confirm the host and its checkout. Keep the verification results with the project. [Codex Handoff](https://learn.chatgpt.com/docs/remote-connections#hand-off-a-chat-between-hosts) · [Codex resume](https://learn.chatgpt.com/docs/developer-commands#codex-resume)

Record the connection, history check, and terminal resume as separate results. The public evidence can state whether the expected messages were present and the working directory was on Ubuntu. Keep account details, conversation contents and session IDs in the private runbook.

## Services and recovery

| Area | Build decision | Proof to collect |
| --- | --- | --- |
| DNS | Keep the existing Pi-hole pilot and record how to switch one client back to automatic DNS | Fresh client lookup, matching Query Log result, and a recovery lookup after rollback |
| Backups | Store the Pi-hole export and mini PC backup privately on independent storage. Restore disposable data in a separate location. | Restore steps, file hashes or equivalent functional checks, and elapsed recovery time |
| First application | Run one small Compose project with explicitly named persistent data and a documented health check | Recreate it, check the service and verify persistence across a restart |
| Host capacity | Compare an idle snapshot with one build, one assistant turn and one deliberate concurrent run | CPU, available RAM, swap and disk measurements with the exact workload noted |
| Network access | Use existing LAN SSH first. Add a private off-site route when it is useful. | Login and reconnect on each intended path, with access limited to the intended identities |
| Defensive lab | Use an owned test target, synthetic data and a measured network boundary | Allowed management access, blocked unintended traffic, and a short hardening or log-investigation report |

The public repository holds diagrams, notes, reproducible examples and reviewed evidence. Credentials, backups, raw session transcripts, machine addresses and unrelated project files stay in private storage. Each journal entry records the change, what I expected, what happened, and how I could recover.

[Plan tree and milestones](homelab-plan.md) · [Pi-hole report](pi-hole-project-report.md) · [Desktop DNS pilot](../journal/pihole-desktop-pilot.md) · [Mini PC foundation](../journal/mini-pc-foundation.md)
