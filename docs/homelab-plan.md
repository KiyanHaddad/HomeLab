# HomeLab plan tree

**Current checkpoint, 30 November 2026.** The Ubuntu workspace pilot is complete. I verified discovery and repeat lookup of the scratch project. Commands from its Codex Desktop chat reported the expected Ubuntu host and project folder. Both assistant CLIs are signed in on Ubuntu. Next I will transfer the saved Windows Codex fork and test reopening it on Ubuntu. [Ubuntu workspace pilot](../journal/workspace-pilot.md)

Before applying the layout on Ubuntu, I rehearsed it locally with synthetic projects. I verified discovery of 500 new folders across two workspace roots, preservation of existing IDs and chat references during a catalog upgrade, and recovery of records from a SQLite snapshot. The next app tests cover the Codex chat transfer, Claude's remote session and two-way messaging.

```text
HomeLab
├── DNS and recovery
│   ├── Verified  Pi-hole allow, block and restore DNS cycle
│   ├── Verified  Desktop DNS pilot and rollback
│   ├── Partial   Private export checked; restore still pending
│   └── Later     Wider DNS rollout after restore and privacy checks
├── Ubuntu and containers
│   ├── Verified  SSH after reboot and Cockpit access at setup
│   ├── Verified  Docker test container, Compose and CLI versions
│   ├── Verified  Codex Desktop runs in the Ubuntu pilot workspace
│   └── Planned   Run and recover one small Compose application
├── Claude and Codex
│   ├── Next      Open both interactive apps in a test folder
│   ├── Planned   Verify Claude's inbox and Codex's queue in those chats
│   ├── Planned   Send a request and get a reply in both directions
│   ├── Planned   Check approvals, duplicate delivery and reconnect
│   └── Planned   Store and reopen projects by permanent ID
└── Operations and expansion
    ├── Planned   Restore lab data and measure a real workload
    ├── Planned   Verify private off-site access when needed
    ├── Next      Continue a saved Codex chat on the mini PC
    ├── Later     Defensive Linux and network labs
    └── Later     Automation, Kubernetes and a small cloud deployment
```

**Verified** means there is evidence from the named checkpoint. **Partial** means a specific check passed and a related check is still pending. **Next** is the current prerequisite. **Planned** and **Later** are future work.

## Build order and definition of done

| Milestone | Start when | Evidence that closes it |
| --- | --- | --- |
| 1. Remote CLI access | SSH to the Ubuntu host is already available | With Codex and Claude Code signed in on Ubuntu, connect from Codex Desktop and confirm it can open the remote project and run a read-only command there. SSH-after-reboot evidence is in the [mini PC journal](../journal/mini-pc-foundation.md). |
| 2. Two interactive chats | The remote CLI is ready | Open the same disposable folder from both native apps. Each assistant reads and changes a harmless file under its own permission settings. Save and reopen both chats to check their separate histories. |
| 3. Two-way chat handoff | Both chats work independently | Prove the candidate inboxes and one correlated request and reply in each direction. Record how the apps handle approval, denial, duplicate sends, wrong targets and reconnect. See the [handoff design](homelab-design.md#local-delivery-design). |
| 4. Project storage and routing | Workspace checks can start once Ubuntu access works. Live routing follows the first two-way handoff. | Use separate stable project folders and several existing chats. Verify exact routing with duplicate labels, rename and reopen a project, restore the catalog, and find older entries by paging through a larger test catalog. See the [project storage design](homelab-design.md#project-storage-and-identity). |
| 5. First Compose app | Host access is stable. Handoff may be tested independently. | Start one small service, check its health, restart it, and recover its data from a backup. Record idle and working CPU/RAM, swap and disk use. |
| 6. Recovery drill | The private Pi-hole export or disposable app backup is available | Attempt a Pi-hole restore on a separate target and a data restore for the Compose app. Verify expected behavior or matching hashes. Record time and gaps. |
| 7. Private remote access | Off-site access is needed | Verify SSH from the intended account over a private route. Check that an unintended identity cannot reach the service. Document the recovery path from the LAN. |
| 8. Continue a saved Codex chat on the mini PC | SSH to the mini PC works and the same Git project is saved on both hosts | Move a fork of an existing chat to the mini PC. Verify earlier messages are present, reopen the fork from the Ubuntu terminal, and run `hostname` and `pwd` to confirm the new turn runs in the mini PC checkout. See the [chat continuation design](homelab-design.md#continue-a-codex-chat-on-the-mini-pc). |
| 9. Defensive practice | There is a disposable target and the network boundary has been tested | Capture a Linux hardening check or controlled log investigation on an owned system. Document expected and observed behavior and how to revert the exercise. |
| 10. Automation and orchestration | The Compose service can be deployed and recovered repeatably | Automate the baseline, then deploy a small service to a learning Kubernetes environment. Check health, persistence and rollback. Reuse the exercise for a cloud deployment only when it adds a new learning objective. |

For live Claude and Codex messaging, prove host access and both interactive sessions before testing delivery and routing. Workspace organization and the Codex host transfer can move forward as soon as remote access works. DNS restore can progress independently using a separate target. Compose and recovery build the evidence needed before adding orchestration. Capacity measurements guide whether multiple workloads should run together.

## Workspace rollout

**Planned 29 November 2026.** Start when the next lab session is available. The goal is to find any project, open its folder and chats, and pick up work without reorganizing older projects.

### Organizing rules

- Start with one workspace root. Give each project a stable name, one primary folder and a permanent catalog ID. Register existing projects in place. Treat worktrees as additional checkouts of the same project.
- Let each project add the folders it actually uses. HomeLab grows through its infrastructure, operations and portfolio areas. Other projects can use their own structure. Add another root when there is a real storage, access or backup reason to group projects separately.
- Keep discovery scoped to the immediate children of chosen roots. Use the catalog for project status and chat references. Archive through status so folders, Git worktrees and chat paths stay findable. Test an intentional path move on a disposable project before using one on active work.
- Keep live chat history in the native apps and catalog backups in private storage. The public portfolio receives reviewed setup notes and test results.

### First sessions

| Session | Work | Evidence that closes it |
| --- | --- | --- |
| 1. One mini PC workspace, 20–30 min | Reuse the existing SSH login. Apply the tested workspace setup, register the HomeLab folder and add one small disposable project. Connect Codex Desktop to its Ubuntu workspace. | The project appears on discovery, has the same ID on a second lookup, and `pwd` from the remote app points at the intended folder. Record any connection blocker and finish the local layout check independently. |
| 2. Continue the saved Codex fork, 20–40 min | Use the matching HomeLab portfolio checkouts for Desktop Handoff. Reopen the transferred fork from Ubuntu. | Two known exchanges and replies are present. A new turn prints the Ubuntu host and worktree path. Record the outcome in the private guide and write a sanitized result for the portfolio. |
| 3. Add a second project and test recovery, 30–45 min | Open projects of different sizes using their own layouts. Link named Claude and Codex chats, repeat one label in both projects, archive and reopen one project, then restore a private catalog snapshot into a separate test location. | Each workspace and chat opens under its own project. The archived project remains findable, and the restored catalog returns the same IDs, paths, archive status and chat references. |

Use this pilot to decide where automation saves effort. Reuse layouts that recur in real work, add search when the list is hard to navigate, and test automated chat delivery after both native sessions reopen reliably.

## What the repository will show

| Build | Current record | Next public evidence |
| --- | --- | --- |
| Pi and DNS | [Project report](pi-hole-project-report.md) and [desktop pilot](../journal/pihole-desktop-pilot.md) | Results from a restore drill and a controlled lookup after recovery |
| Mini PC and Docker | [Foundation journal](../journal/mini-pc-foundation.md) | First Compose application health, restart and resource measurements |
| Claude and Codex across projects | [Proposed architecture](homelab-design.md#two-interactive-assistants) | A two-way handoff, an approval result, and a check that separate project chats and files reopen correctly |
| Operations and expansion | [Design decisions](homelab-design.md#services-and-recovery) | One tested runbook or report per completed exercise |

For each update, record the aim, commands or configuration changes that matter, observed results, and recovery steps. Check the selected evidence for private identifiers, then review the GitHub Desktop diff, commit and push. Task notes, original captures and backups remain private.

[HomeLab README](../README.md) · [Full lab design](homelab-design.md)
