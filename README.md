# cfetch

Local memory for agents: cited Markdown search, CPU vectors, Obsidian links,
code navigation and ordinary Git synchronization. One Rust binary; your files
remain the source of truth.

This is the current `main` architecture. Older releases and historical design
notes describe the removed remote-serving and peer-sharing system.

## Installation

Use a native archive from the [releases](https://git.corbet.ch/corbet-fsl/cfetch/releases) of this repository,
or `nix run git+https://git.corbet.ch/corbet-fsl/cfetch` (`.#cfetch` when building this checkout).
Linux, Apple Silicon and Windows CPU packages include the embedding engine.
Intel Mac packages currently provide lexical and graph retrieval: upstream
ONNX Runtime does not publish that target. Model weights remain a separate,
qualified input configured with `embeddings.local_model`; installation never
starts an accelerator or silently downloads a model.

## Storage

```text
agents/
├── knowledge/                    # shared, human-readable repositories
│   ├── rules/                    # ring 0: musts
│   ├── behaviours/               # ring 2: tools, skills, practices
│   └── <topic>/                  # ring 3: independently shareable topics
├── mind/
│   ├── <selected-mind>/          # one Git repository per mind
│   │   ├── guidance/            # ring 1: shoulds
│   │   ├── identity/
│   │   ├── policy/
│   │   └── memories/            # ring 5: observations awaiting promotion
│   └── models/                   # ignored model files
├── todo/                         # ring 4: shared task repository
│   ├── backlog/
│   ├── active/
│   ├── blocked/
│   └── done/
├── logs/                         # ring 6: local activity
├── scratch/                      # disposable working files
└── projects/                     # code checkouts
```

`CFETCH_BRAIN` selects the root; `CFETCH_MIND` selects the mind independently
of the hostname. The default mind is the hostname. `CFETCH_STATE_DIR` selects
the local derived index and daemon state. Model files, secrets, other minds,
scratch and logs stay outside knowledge retrieval.

Nested repositories are ordinary independent checkouts. Their parent ignores
them; cfetch still indexes their visible Markdown. Repository access controls
what can be shared. cfetch reads a filesystem and does not manage its mounts.

`projects/` is excluded by default because code checkouts belong to the code
index. A checkout of Markdown that is not code, such as a notes repository, is
brought in by three additive keys in the config, which add to the shipped lists
and never replace them:

```json
{
  "include_prefixes": ["projects/notes"],
  "extra_ring_rules": [{ "prefix": "projects/notes/", "ring": 4 }],
  "read_only_prefixes": ["projects/notes"]
}
```

`include_prefixes` indexes one subtree inside an excluded one (the secrets,
exhaust and Git-internals boundary is never lifted, and such a prefix is
refused at load). `extra_ring_rules` are matched before the shipped ring rules,
first match wins, and the shipped rules answer for everything else.
`read_only_prefixes` keeps a subtree recallable but never a maintenance target:
maintenance refuses to propose or apply a change to it, and edits to it stage no
candidates. A release without these keys ignores them, so the source is simply
not recalled there. `ring_rules` and `exclude_prefixes` still replace the shipped
lists whole, for a tree that wants its own taxonomy.

## Use

```sh
cfetch init
cfetch recall "deployment decision"
cfetch recall "deployment decision" --hybrid
cfetch recall --id r3-<citation>
cfetch recall "deployment decision" --fresh
cfetch graph --focus "deployment"
cfetch graph-path "Deployment" "Backups" --depth 6
cfetch find SymbolName
cfetch code-graph path path/to/source.rs path/to/dependency.rs
cfetch repos ~/agents/knowledge ~/agents/todo --sync
cfetch memories list
cfetch daemon run
cfetch mcp
```

Recall combines lexical and semantic candidates with citations. Vector coverage
and fallback are reported. The graph follows actual Markdown links/backlinks;
missing and ambiguous notes remain explicit. Code dependency edges carry source
evidence. Graph traversal is bounded, never an LLM-generated claim.

The daemon keeps indexes warm and fingerprints source files before answering.
Edits, deletions and Git updates invalidate derived content. Markdown remains
authoritative. `status` reads cached health; `doctor` explains configuration.

## Local vectors

Build with `--features embedded-embeddings`. Set `embeddings.local_model` to a
qualified offline EmbeddingGemma pack. The pack binds graph, weights, tokenizer
and pipeline by content digest. `cfetch qualify-model PACK REFERENCES` checks
short/long canonical vectors and semantic ordering before enabling it. Model
preparation lives in `scripts/prepare-local-model.py` and runs on a build worker.
Ordinary recall, citation expansion and MCP memory queries return a committed cached snapshot with its generation and an explicit freshness note, and request one coalesced background refresh. `recall --fresh` (MCP `freshness: "strict"`) waits at most five seconds for a background scan begun after the request; it returns a freshness error if that proof is unavailable. When the daemon is unavailable, memory queries return a bounded error instead of scanning the source tree. Semantic ranking has its own bounded inference wait.

No model is downloaded during recall. Inputs exceeding the model's context are
reported as uncovered, never silently truncated.

```json
{
  "resident": [],
  "embeddings": {
    "enabled": true,
    "local_model": "/path/to/qualified/model-pack"
  },
  "git": {
    "enabled": true,
    "roots": ["/path/to/agents/knowledge", "/path/to/agents/todo"],
    "interval_secs": 900
  }
}
```

Configuration belongs in the machine's cfetch config, outside shared Markdown.
Model packs are immutable inputs; indexes and vector caches are derived. Remote
inference endpoints are refused. Optional model services must use loopback.

## Git behavior

Sync discovers nested repositories and is event-driven: a commit tool touches
`git-sync.request` in cfetch's state directory after a push, and local ref
changes are watched. `interval_secs` is only the safety interval for what no
event can see (for example a remote push while this host reaches the tree over
NFS, whose inotify does not report another host's writes). A burst is debounced
into one pass, and a pass with no request and no real ref change is skipped.

Only a merge takes the writer lock; fetch and push never do, so a read-only sync
cannot make a commit wait. The lock has two layers: a kernel `flock` in Git's
common directory for local contenders (one kernel, FIFO, no polling), and the
atomic `cfetch-repository.lock` directory for the cross-boundary case — an NFS
client's lock is in a different lock domain and does not exclude a local
`flock`. The directory carries an `owner` record (`host`, `pid`, `start`,
`epoch`); a contender clears it only with proof that the owner died (local pid
gone or reused, remote record older than six hours), never by age alone.

Dirty worktrees, conflicting histories and repositories without an upstream are
reported individually. It never stashes, resets, force-pushes or silently commits
arbitrary edits. Commit intended changes explicitly; the next sync publishes them.
No Git LFS service or hosted memory account is required.

## License

See [LICENSE.md](LICENSE.md) and [third-party notices](THIRD-PARTY-LICENSES.txt).
