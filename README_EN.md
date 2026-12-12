# VLA Expert Skill

**English** · [繁體中文](README.md)　/　[Install](#install) · [Source index](skill/references/HANDBOOK_INDEX.md) · [VLA Handbook](https://github.com/sou350121/VLA-Handbook)

**The robot sees the cup and still grasps behind it. Where would you start looking?**

VLA Expert helps you use robotics research to choose an architecture, evaluate a dataset, or investigate a deployment failure. Ask for a definition and a source, or ask it to compare explanations and design a test that would tell them apart.

<a id="use"></a>

## Try one diagnostic question

After installation, paste this into Codex.

> `$vla-expert` Offline replay looks fine, but the gripper consistently lands behind the cup on the real robot. Compare camera–action timing, frame transforms and action chunking. What observation would rule out each explanation? What logs are missing?

**What should a good answer do?** If someone reports “30 Hz,” ask which clock they measured. The camera, policy and controller can all run at different rates. Check how many actions the policy predicts, how many the controller executes, and how old the observation is when the robot moves. A rate alone cannot explain the miss.

### Other questions to try

- **Data collection** · What states would twice as many successful demonstrations cover? Design a held-out test of failure recovery.
- **Policy choice** · Compare Diffusion Policy and Flow Matching on the same robot, task, control rate and inference budget. Which results still fall outside that comparison?
- **Paper review** · Did the generalization test change the object, scene or robot? Cite the experiment and its conditions.
- **Industry claims** · Separate a demo, an order, a delivery and independent verification. Give a dated primary source for each claim you can verify.

<a id="installation"></a>

## Install

Run these Bash commands from the project where you want the skill. They copy the entire skill directory and stop before copying if the destination already exists.

```bash
git clone https://github.com/sou350121/VLA-expert-skill.git &&
mkdir -p .agents/skills &&
test ! -e .agents/skills/vla-expert && test ! -L .agents/skills/vla-expert &&
cp -R VLA-expert-skill/skill .agents/skills/vla-expert
```

<details>
<summary>Windows installation with PowerShell</summary>

```powershell
$dest = Join-Path "." ".agents/skills/vla-expert"
if (Test-Path -LiteralPath $dest) { throw "Skill already installed" }
git clone https://github.com/sou350121/VLA-expert-skill.git
if ($LASTEXITCODE -ne 0) { throw "Clone failed" }
New-Item -ItemType Directory -Force -Path (Split-Path -Parent $dest) | Out-Null
Copy-Item -LiteralPath "./VLA-expert-skill/skill" -Destination $dest -Recurse
```

</details>

For upgrades, review local edits before replacing the installed copy. Pulling changes in the clone leaves that copy untouched.

[Installation, Claude Code and Cursor](INSTALL.md) · [Skill behavior](skill/SKILL.md)

<a id="current-evidence-and-historical-memory"></a>
<a id="automatic-updates"></a>

## Follow the evidence

1. The [reading guide](skill/references/HANDBOOK_CURRENT.md) identifies the source revision, coverage and suggested reading.
2. The [complete index](skill/references/HANDBOOK_INDEX.md) links to specific versions of theory notes, deployment guides, company research and fortnightly reports.
3. The [manifest](skill/references/handbook-manifest.json) records the source commit and file hashes. Follow the citations to the original paper or announcement before quoting results.

The index refreshes daily. The sync date describes coverage, and document counts may include several notes on one paper. The [historical expert memory](skill/references/VLA_EXPERT_MEMORY.md) retains earlier judgments. Its probabilities, valuations and forecasts have not been recalibrated. Preserve labels for self-reports, historical backfills and gaps in coverage.

<a id="verification"></a>

<details>
<summary><strong>Maintainers</strong> · Verify the published source bundle</summary>

Run from this repository. The local Handbook clone must contain the commit pinned by the manifest.

```bash
python -m unittest discover -s scripts -p 'test_*.py'
python scripts/build-expert-memory.py --handbook /path/to/VLA-Handbook --check
```

The daily job maintains only the reading guide, index and manifest. Changes to code, routing and publication policy require maintainer review. See the [maintenance rules](AGENTS.md) and [platform adapter](platforms/codex/SYSTEM_PROMPT.md).

</details>

[MIT license](LICENSE) · [Changelog](CHANGELOG.md) · [Report an issue](https://github.com/sou350121/VLA-expert-skill/issues)
