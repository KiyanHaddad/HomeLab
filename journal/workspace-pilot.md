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

Next I will check the ID on a second lookup and open the pilot folder from Codex Desktop. A `pwd` from that session will verify its remote working directory.

[HomeLab roadmap](../docs/homelab-plan.md#workspace-rollout) · [Project storage design](../docs/homelab-design.md#project-storage-and-identity)
