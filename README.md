# Pi Knowledge Graph

> A portable knowledge graph for the [Pi Coding Agent](https://github.com/doner21/pi-config) harness.  
> Helps AI agents understand the Pi harness architecture, extensions, tools, and configuration — without needing to re-analyze the entire codebase.

## What's Inside

| Artifact | Description |
|---|---|
| `brain-meta.json` | Brain-level metadata: schema version, project index, access heat tracker |
| `index.md` | Human-readable index of all graphified projects in the brain |
| `push-pi-to-git/GRAPH_REPORT.md` | **God nodes and community structure** — the best starting point for understanding the Pi harness |
| `push-pi-to-git/graph.json` | The full knowledge graph (nodes, edges, communities, hyperedges) — parseable by agents |
| `push-pi-to-git/meta.json` | Project metadata for the Pi config knowledge graph |
| `push-pi-to-git/wiki/` | Wiki articles: architecture overview, glossary, top 20 community deep-dives |
| `obsidian-vault/` | Obsidian brain canvas and index (open in [Obsidian](https://obsidian.md/) for visual exploration) |

**Graph stats** (push-pi-to-git project): 2,177 nodes · 4,287 edges · 20 communities

---

## Installation

### Prerequisites

- The [Pi Coding Agent](https://github.com/doner21/pi-config) installed at `~/.pi`
- Git (for cloning)

---

### Windows

```powershell
# Clone the knowledge graph into your Pi brain
git clone https://github.com/doner21/pi-knowledge-graph.git "$env:USERPROFILE\.pi\graphify-brain"

# Or, if you already have a graphify-brain and want to add this project:
git clone https://github.com/doner21/pi-knowledge-graph.git "$env:TEMP\pi-kg-temp"
Copy-Item -Recurse "$env:TEMP\pi-kg-temp\push-pi-to-git" "$env:USERPROFILE\.pi\graphify-brain\push-pi-to-git"
Copy-Item -Recurse "$env:TEMP\pi-kg-temp\obsidian-vault" "$env:USERPROFILE\.pi\graphify-brain\obsidian-vault\push-pi-to-git"
Copy-Item "$env:TEMP\pi-kg-temp\brain-meta.json" "$env:USERPROFILE\.pi\graphify-brain\brain-meta.json"
Copy-Item "$env:TEMP\pi-kg-temp\index.md" "$env:USERPROFILE\.pi\graphify-brain\index.md"
Remove-Item -Recurse "$env:TEMP\pi-kg-temp"
```

---

### macOS / Linux

```bash
# Clone the knowledge graph into your Pi brain
git clone https://github.com/doner21/pi-knowledge-graph.git ~/.pi/graphify-brain

# Or, if you already have a graphify-brain and want to add just this project:
TMPDIR=$(mktemp -d)
git clone https://github.com/doner21/pi-knowledge-graph.git "$TMPDIR"
cp -r "$TMPDIR/push-pi-to-git" ~/.pi/graphify-brain/
cp -r "$TMPDIR/obsidian-vault" ~/.pi/graphify-brain/obsidian-vault/push-pi-to-git
cp "$TMPDIR/brain-meta.json" ~/.pi/graphify-brain/
cp "$TMPDIR/index.md" ~/.pi/graphify-brain/
rm -rf "$TMPDIR"
```

---

## Usage

### For AI Agents (Pi, Claude, etc.)

When an agent starts a session in your project, Pi's `AGENTS.md` policy instructs it to:

1. Check `graphify-brain/` for project memory
2. Read `GRAPH_REPORT.md` for god nodes and community structure
3. Navigate `wiki/index.md` before reading raw files

If your Pi harness has this knowledge graph installed, any agent working on the Pi config itself will automatically discover:

- **How extensions connect** to tools and MCP servers
- **Which models are configured** and how model routing works
- **The NenFlow orchestration pipeline** (planner → executor → verifier)
- **How the subagent system works** and which agents are defined
- **Skill dependencies** and how skills register with the agent

### For Humans

Open the wiki in any markdown viewer or Obsidian:

```bash
cd ~/.pi/graphify-brain/push-pi-to-git/wiki
```

Start with `_INDEX.md` for a navigable table of contents.

Or open the Obsidian vault for a visual graph:

```bash
# Open the brain vault in Obsidian
obsidian://open?vault=graphify-brain
```

---

## Updating

When you want to refresh the knowledge graph after significant Pi harness changes:

```bash
cd ~/.pi/graphify-brain
git pull origin main
```

Or re-run Graphify from within Pi to regenerate the graph from your current harness state, then push an update to this repo.

---

## Repository Structure

```
pi-knowledge-graph/
├── README.md                  ← You are here
├── .gitignore
├── brain-meta.json            ← Brain-level metadata
├── index.md                   ← Project index
├── push-pi-to-git/            ← Pi harness knowledge graph
│   ├── GRAPH_REPORT.md        ← ★ Start here: god nodes & communities
│   ├── graph.json             ← Full knowledge graph (2,177 nodes, 4,287 edges)
│   ├── meta.json              ← Project metadata
│   └── wiki/                  ← Auto-generated wiki
│       ├── _INDEX.md
│       ├── 01_OVERVIEW/       ← Architecture overview, glossary
│       └── 02_TOP_COMMUNITIES/← Deep dives on top 20 communities
└── obsidian-vault/            ← Obsidian brain canvas
    ├── _BRAIN_CANVAS.canvas
    └── _INDEX.md
```

---

## Related Repos

- [pi-config](https://github.com/doner21/pi-config) — The Pi Coding Agent harness itself
- [Graphify](https://github.com/donedon/Graphify) — The tool that generates these knowledge graphs
