# LLM Wiki Skill

A [Claude Code](https://claude.ai/claude-code) Skill for LLM-driven personal knowledge base management.

Inspired by [Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), enhanced with **fact-labeling** and **good-question collection**.

## What is this?

You provide sources (articles, PDFs, URLs) and ask questions. The LLM builds and maintains a persistent, interlinked Markdown knowledge base in [Obsidian](https://obsidian.md/).

Like Karpathy's original vision: *"You curate, the LLM does the bookkeeping."*

## What's different from Karpathy's original?

Two improvements discovered through real-world usage:

### 1. Fact Labeling

LLMs confidently present guesses as facts. This skill enforces strict labeling:

| Type | Meaning | How to mark |
|------|---------|-------------|
| **Fact** | Has a primary source (paper, patent, official doc) | Cite the source |
| **Inference** | Logical deduction from facts | Mark reasoning chain |
| **Opinion** | Personal judgment or someone else's view | Mark as opinion + source |

Rule: **No unsourced claim may be written into the wiki as if it were fact.**

### 2. Good Question Collection

Knowledge grows through good questions. This skill tracks questions that triggered research, corrections, or new pages.

Good questions share common traits:
- Challenge unverified assumptions (*"Do you have evidence for that?"*)
- Connect across domains (*"How does this relate to my Salesforce experience?"*)
- Expose knowledge gaps (*"Why isn't URI a standalone page?"*)

## Commands

| Command | What it does |
|---------|-------------|
| `/wiki ingest` | Feed new sources → LLM reads, discusses, compiles into wiki pages |
| `/wiki query` | Ask questions → LLM answers with citations, labels facts vs inferences |
| `/wiki lint` | Health check → find contradictions, orphan pages, missing links |
| `/wiki export` | Export research into content drafts |
| `/wiki status` | Overview of wiki stats |
| `/wiki questions` | View collected good questions |

## Setup

### 1. Install the Skill

Copy `SKILL.md` to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/knowledge-wiki
cp SKILL.md ~/.claude/skills/knowledge-wiki/
```

### 2. Create Your Knowledge Base

```bash
mkdir -p ~/knowledge-wiki/{sources,wiki}
cp CLAUDE.md.template ~/knowledge-wiki/CLAUDE.md
```

### 3. Open in Obsidian

Open `~/knowledge-wiki/` as an Obsidian Vault. That's it.

### 4. Start Using

Tell Claude Code:

> `/wiki ingest https://some-article-url`

Or paste text, or point to a local file. The LLM will:
1. Read the source
2. Discuss key points with you
3. Compile into wiki pages with `[[wikilinks]]`
4. Update the index and log

## Architecture

Based on Karpathy's three-layer design:

```
~/knowledge-wiki/
├── sources/          # Layer 1: Raw sources (LLM reads, never writes)
│   └── {topic}/
├── wiki/             # Layer 2: Wiki pages (LLM maintains, you browse)
│   ├── index.md      # Content directory
│   ├── log.md        # Timeline log
│   ├── good-questions.md  # Collected good questions
│   └── {topic}/      # Pages organized by topic
└── CLAUDE.md         # Layer 3: Schema (rules and conventions)
```

## Real-World Results

Built a 29-page ontology knowledge base in one day:
- From zero knowledge to understanding OWL, RDF, RDFS, Palantir Ontology
- 5 sources, cross-linked concepts, opposing viewpoints
- Multiple corrections where LLM inferences were caught and fixed

## Credits

- [Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — the original LLM Wiki concept
- Built with [Claude Code](https://claude.ai/claude-code) + [Obsidian](https://obsidian.md/)

## License

MIT
