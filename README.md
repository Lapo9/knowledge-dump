# Knowledge Dump

A Codex skill for saving, updating, querying, and identifying worthwhile additions to personal Markdown knowledge diaries. It merges new findings into existing notes and avoids duplicates.

## Setup

1. Copy the `knowledge-dump` directory to `~/.agents/skills/`.
2. Install `$write-like-me` to match your personal writing style.
3. Set `CODEX_KNOWLEDGE_DIR` to the directory containing your diaries.

**Linux (Fish)**

```fish
set -Ux CODEX_KNOWLEDGE_DIR ~/knowledge
```

**Windows (PowerShell)**

```powershell
[Environment]::SetEnvironmentVariable("CODEX_KNOWLEDGE_DIR", "$HOME\knowledge", "User")
```

Open a new terminal on Windows after configuring the variable.

## Usage

```text
$knowledge-dump Save our discussion about linking.
$knowledge-dump Update my notes with the new findings.
$knowledge-dump Have we already covered linkage?
$knowledge-dump Why can I have a duplicate singleton?
$knowledge-dump Is there anything interesting we should add to the diaries?
```

Update requests report new findings and existing coverage. Retrieval requests are read-only and answer exclusively from the diaries, with references to relevant sections. Review requests suggest new topics and updates to existing diaries without making changes. Subsequent questions without `$knowledge-dump` behave normally.
