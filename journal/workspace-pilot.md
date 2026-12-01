# Ubuntu workspace pilot

30 November 2026

I set up the HomeLab workspace on Ubuntu and checked that its project catalog could discover a folder created outside the catalog. The aim was to make new projects easy to find while keeping lab operations and portfolio files in separate folders.

## Procedure

I copied the prepared workspace tools and layout file from Windows over SSH. On Ubuntu I applied the layout, registered HomeLab, and created a scratch folder with `mkdir`.

```bash
bash ~/.local/bin/setup-homelab-workspace.sh
ls -1 ~/projects/homelab

catalog="$HOME/.local/bin/homelab-projects.py"
python3 "$catalog" register homelab "$HOME/projects/homelab" --name HomeLab
mkdir -p "$HOME/projects/workspace-pilot"
python3 "$catalog" list
python3 "$catalog" show workspace-pilot
```

## Observed results

| Check | Result |
| --- | --- |
| Workspace layout | Ubuntu listed `infrastructure/`, `operations/`, and `portfolio/` under HomeLab. |
| Existing workspace registration | The catalog showed HomeLab as active. |
| Automatic discovery | `list` showed `workspace-pilot` after `mkdir` created it. |
| First lookup | `show workspace-pilot` displayed an assigned ID and the expected folder. |
| Repeat lookup | A second `show workspace-pilot` returned the same ID, active status, and folder. |
| Key-based SSH | A fresh login from Windows ran without a password prompt. The Ubuntu login shell found the signed-in Codex CLI and opened the pilot folder. |
| Desktop SSH connection | The Codex Desktop connection panel showed the Ubuntu host as connected. Its project inventory listed the pilot as a saved remote project. |
| Desktop execution | I confirmed that `hostname` and `pwd` from the pilot's Codex Desktop chat matched the intended Ubuntu host and project folder. |

The repeat lookup and Desktop execution checks close this pilot. The next session will test transferring an existing Codex fork to a matching Git project on Ubuntu and reopening it from the terminal.

[HomeLab roadmap](../docs/homelab-plan.md#workspace-rollout) · [Project storage design](../docs/homelab-design.md#project-storage-and-identity)
