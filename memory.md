# Memory System Architecture and Implementation

Moltis provides a sophisticated memory system enabling persistent, cross-session recall of conversations, notes, and context. The system combines SQLite storage with full-text search (FTS5), optional vector embeddings for semantic search, and intelligent chunking strategies to maximize retrieval accuracy.

## Core Architecture

The memory system is implemented in the `moltis-memory` crate (`crates/memory/src/`) and exposes three primary agent tools: `memory_search`, `memory_get`, and `memory_save`. At its foundation, the system uses plain Markdown files as the source of truth, indexed in SQLite for both keyword and semantic retrieval.

### Storage Backend Architecture

Moltis supports two storage backends, each with distinct capabilities:

**Built-in Backend (Default)**

The default SQLite-based backend is pure Rust with zero external runtime dependencies. It combines multiple indexing strategies:

- **FTS5 Keyword Search**: Fast, instant full-text search using SQLite's built-in FTS5 module. Provides traditional keyword matching with ranking based on term frequency and proximity.
- **Vector Similarity**: Optional semantic search using cosine similarity between embeddings. Queries and stored chunks are embedded and compared in vector space to find semantically related content even when keywords don't match.
- **Hybrid Search**: Combines both FTS5 and vector scoring. Results are ranked using a configurable weight (typically 70% vector similarity, 30% keyword score) to balance precision with semantic understanding.
- **Embedding Cache**: SQLite-based cache with LRU eviction to avoid re-embedding unchanged content. Dramatically reduces API costs when content is stable.
- **Fallback Chain**: Automatically switches between configured embedding providers (local, Ollama, OpenAI) if one fails. Supports batch embedding via OpenAI's batch API for 50% cost savings on large sync operations.

**QMD Backend (Optional External Sidecar)**

QMD (https://github.com/tobi/qmd) is an optional external search engine providing enhanced capabilities:

- **BM25 Keyword Search**: Fast, Elasticsearch-style keyword matching with better relevance than FTS5 for large collections.
- **Vector Search**: Semantic similarity using local GGUF models without API dependencies.
- **LLM Reranking**: Re-scores search results using the configured LLM to optimize for query relevance. Results are ranked by combined score (70% LLM relevance, 30% original BM25/vector score).

QMD operates as a CLI tool, not a daemon, and is invoked directly by Moltis for indexing and search operations.

## Embedding Providers

The system supports multiple embedding providers with automatic fallback:

| Provider | Model | Dimensions | Deployment | Notes |
|----------|-------|-----------|------------|-------|
| **Local (GGUF)** | EmbeddingGemma-300M | 768 | On-device | Offline, ~300MB download, via llama-cpp-2 |
| **Ollama** | nomic-embed-text | 768 | Local server | Requires Ollama running at localhost:11434 |
| **OpenAI** | text-embedding-3-small | 1536 | Cloud API | Supports batch API for cost reduction |
| **Custom** | User-configured | Varies | OpenAI-compatible | Generic OpenAI-compatible endpoint |

The provider fallback chain automatically detects available providers and creates a chain:

1. Try configured provider first
2. Fall back to other available providers if it fails (circuit breaker pattern)
3. Use keyword-only search if no embedding provider is available

### Circuit Breaker Implementation

The `embeddings_fallback` module implements a circuit breaker pattern that tracks provider failures and automatically routes around broken providers. This ensures that temporary API outages don't break the memory system entirely — the agent can still search using FTS5 while the broken provider recovers.

## Chunking Strategy

The `chunker` module implements Markdown-aware document chunking that respects content structure:

- **Target chunk size**: ~400 tokens (configurable)
- **Overlap**: Configurable overlap between consecutive chunks to preserve context
- **Markdown structure preservation**: Chunks respect heading boundaries and code blocks
- **Chunk ID format**: `<file>:<line>` (e.g., `MEMORY.md:42`)

This chunking strategy ensures that search results are granular enough to be useful while maintaining semantic coherence within each chunk.

## Search Implementation

The `search` module implements hybrid search combining keyword and vector retrieval:

```rust
pub async fn search(
    query: &str,
    limit: usize,
    rerank: bool,
) -> Result<Vec<SearchResult>>
```

**Search Pipeline**:

1. **Query embedding**: Embed the user's search query using the configured provider
2. **Parallel retrieval**: Run FTS5 keyword search and vector similarity search in parallel
3. **Score normalization**: Normalize scores from both methods to 0.0-1.0 range
4. **Hybrid scoring**: Combine with weights (default: 70% vector, 30% FTS5)
5. **Optional reranking**: If enabled, use LLM to re-score results for relevance
6. **Result assembly**: Format results with citations, chunk content, and source metadata

### LLM Reranking

When enabled, the `reranking` module uses the LLM to re-evaluate search results:

1. Initial search returns top-N candidates
2. LLM evaluates each result's relevance to the query (0.0-1.0 score)
3. Results are reordered by combined score (70% LLM, 30% original search score)
4. Top results are returned to the agent

This provides better results than keyword or vector matching alone, at the cost of additional latency (requires one LLM call per search).

## Writing to Memory

The `memory_save` tool provides type-safe memory writes with strict path validation:

```json
{
  "content": "User prefers dark mode and Vim keybindings.",
  "file": "MEMORY.md",
  "append": true
}
```

**Path Validation**: Strict allowlist prevents directory traversal attacks:

- Allowed: `MEMORY.md`, `memory.md`, `memory/<name>.md`
- Rejected: absolute paths, `..` traversal, non-`.md` extensions, nested directories
- Size limit: 50 KB per write

**Auto-reindex**: After writing, the affected file is immediately re-indexed so new content is searchable via `memory_search` without requiring a manual sync.

## Silent Memory Turn (Pre-Compaction Flush)

Before context compaction (summarizing old messages to free window space), Moltis runs a silent agentic turn that reviews the conversation and saves important information:

1. **Trigger**: When session approaches the LLM's context window limit
2. **Execution**: Hidden agent loop with special system prompt asking to save noteworthy information
3. **Writing**: Agent calls `write_file` (backed by `MemoryWriter` trait) to persist to `MEMORY.md` and `memory/YYYY-MM-DD.md`
4. **Reindex**: Written files are automatically re-indexed
5. **Visibility**: LLM response text is discarded; user sees nothing

**What gets saved**:
- User preferences and working style
- Key decisions and their reasoning
- Project context, architecture choices, and conventions
- Technical setup details (tools, languages, frameworks)
- Important facts, names, dates, and relationships

## Session Export

When enabled, session transcripts are automatically exported to memory for cross-run recall:

- **Export destination**: `memory/sessions/<date>-<session-id>.md`
- **Sanitization**: Removes sensitive tool results and system messages
- **Automatic cleanup**: Expired sessions cleaned based on age/count limits
- **Indexing**: Exported transcripts are immediately indexed for search

This allows agents to recall past conversations and learn from them across sessions without explicitly writing to memory.

## Tool Interface

Three agent tools manage memory:

### memory_search

Search memory with natural language query. Returns relevant chunks ranked by hybrid (vector + keyword) similarity.

```json
{
  "query": "what did we discuss about the API design?",
  "limit": 5
}
```

**Response** includes:
- Chunk ID (for `memory_get`)
- Source file path and line range
- Search score (0.0-1.0)
- Chunk text
- Optional citations

### memory_get

Retrieve specific memory chunk by ID. Useful for reading full text after finding via search.

```json
{
  "chunk_id": "memory/notes.md:42"
}
```

### memory_save

Save content to long-term memory files with automatic re-indexing.

```json
{
  "content": "User prefers dark mode.",
  "file": "MEMORY.md",
  "append": true
}
```

## Configuration

Memory settings in `moltis.toml`:

```toml
[memory]
backend = "builtin"         # "builtin" or "qmd"
provider = "local"          # "local", "ollama", "openai", "custom"
disable_rag = false         # Disable vector embeddings, force keyword-only
base_url = "http://localhost:11434/v1"  # Embedding API endpoint
citations = "auto"          # "on", "off", or "auto"
llm_reranking = false       # Enable LLM reranking for hybrid search
session_export = true       # Export sessions to memory for recall

[memory.qmd]
command = "qmd"
max_results = 10
timeout_ms = 30000
```

Or via web UI: **Settings > Memory**

## Memory Directories

By default, memory indexes files from:

- `~/.moltis/MEMORY.md` - Main long-term memory
- `~/.moltis/memory/*.md` - Additional memory files
- `~/.moltis/memory/sessions/*.md` - Exported session transcripts

All paths are relative to the configured `data_dir()`.

## Implementation Details

### Key Components

| Module | Purpose |
|--------|----------|
| `manager.rs` | Central `MemoryManager`, orchestrates all operations |
| `store_sqlite.rs` | SQLite backend implementation |
| `search.rs` | Hybrid search pipeline |
| `embeddings.rs` | Trait for embedding providers |
| `embeddings_local.rs` | Local GGUF embedding via llama-cpp-2 |
| `embeddings_openai.rs` | OpenAI API embedding provider |
| `embeddings_batch.rs` | OpenAI batch API wrapper for cost savings |
| `embeddings_fallback.rs` | Circuit breaker and automatic fallback logic |
| `reranking.rs` | LLM-based result re-ranking |
| `chunker.rs` | Markdown-aware document chunking |
| `session_export.rs` | Session transcript export and cleanup |
| `tools.rs` | Agent tool implementations |
| `writer.rs` | `MemoryWriter` trait for safe writes |
| `watcher.rs` | File watcher for real-time sync |

### MemoryWriter Trait

The `MemoryWriter` trait abstracts memory writing, implemented by both `memory_save` tool and the silent memory turn:

```rust
#[async_trait]
pub trait MemoryWriter: Send + Sync {
    async fn write_memory(
        &self,
        file: &str,
        content: &str,
        append: bool,
    ) -> Result<()>;
}
```

This abstraction ensures that both regular agent writes and silent pre-compaction flushes go through the same validation, caching, and re-indexing logic.

## Database Schema

Memory uses SQLite with these core tables:

```sql
CREATE TABLE files (
    id TEXT PRIMARY KEY,
    path TEXT NOT NULL,
    content_hash TEXT NOT NULL,
    updated_at INTEGER NOT NULL
);

CREATE TABLE chunks (
    id TEXT PRIMARY KEY,
    file_id TEXT NOT NULL,
    line_start INTEGER NOT NULL,
    line_end INTEGER NOT NULL,
    text TEXT NOT NULL,
    embedding BLOB,
    FOREIGN KEY(file_id) REFERENCES files(id)
);

CREATE TABLE embedding_cache (
    text_hash TEXT PRIMARY KEY,
    provider TEXT NOT NULL,
    model TEXT NOT NULL,
    embedding BLOB NOT NULL,
    created_at INTEGER NOT NULL
);

CREATE VIRTUAL TABLE chunks_fts USING fts5(
    text,
    content=chunks,
    content_rowid=rowid
);
```

## Comparison with OpenClaw

Moltis and OpenClaw share the same fundamental architecture (Markdown source of truth, hybrid search, pre-compaction flushes) but differ in:

1. **Tool approach**: Moltis provides dedicated `memory_save` tool with path validation; OpenClaw uses generic `write_file`
2. **Write safety**: Moltis validates at tool level; OpenClaw relies on workspace sandboxing
3. **Implementation**: Moltis is pure Rust; OpenClaw is TypeScript
4. **Embedding providers**: Moltis includes Ollama and custom endpoints; OpenClaw includes Gemini and Voyage
5. **Features**: Moltis has web UI config; OpenClaw has CLI memory commands

See `docs/src/memory-comparison.md` for detailed comparison.

## Troubleshooting

### Memory not working

1. Check status in Settings > Memory
2. Ensure at least one embedding provider is available
3. Verify local embeddings feature enabled at build time
4. Restart moltis to trigger re-indexing

### Search returns no results

1. Check memory files exist in expected directories
2. Trigger manual sync by restarting
3. Check logs for sync errors
4. Verify files are in Markdown format

### QMD not available

1. Install: `npm install -g --ignore-scripts @tobilu/qmd` or `bun add -g @tobilu/qmd`
2. Verify: `qmd --version`
3. Check path in settings matches installation location
4. Verify QMD has indexed collections: `qmd stats`

## Performance Characteristics

- **Chunking**: ~1ms per 1000 tokens of content
- **Indexing**: ~10ms per chunk for FTS5, ~50ms for vector embedding (local), ~200ms (OpenAI API)
- **Search**: ~5-50ms for FTS5 only, ~100-500ms with vector search, +LLM time if reranking enabled
- **Embedding cache hit rate**: Typically 90%+ for stable content

## Security Considerations

- **Path traversal prevention**: `memory_save` validates paths strictly
- **Size limits**: 50 KB per write prevents memory exhaustion
- **API keys**: Stored using `secrecy::Secret<String>` to prevent accidental logging
- **Circuit breaker**: Protects against provider outages without breaking search
- **Local embeddings**: Optional offline mode avoids sending content to cloud APIs
