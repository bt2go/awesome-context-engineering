# awesome-context-engineering

**Everything that decides what actually goes into the model's context window.**

<p align="center">
  <img src="assets/demo.gif" alt="awesome-context-engineering demo" width="780">
</p>

## Start here

- [Failure modes](#failure-modes) - why a long session gets worse, and what to do about it.
- [Retrieval](#retrieval) - chunking, hybrid search, reranking, and the infrastructure under them.
- [Evaluation and benchmarks](#evaluation-and-benchmarks) - how to tell whether any of it is working.

Most "prompt engineering" advice stops at wording. The problems that break production systems are further upstream: which documents got retrieved, what got summarised away three turns ago, how many tool results are still sitting in the window, and whether the one relevant fact is buried in the middle where attention is weakest. This list collects the research, tools and hard rules for that layer.

## Contents

- [What context engineering is](#what-context-engineering-is)
- [Context windows and attention](#context-windows-and-attention)
- [Retrieval](#retrieval)
- [Compaction and summarisation](#compaction-and-summarisation)
- [Agent memory](#agent-memory)
- [Tool result management](#tool-result-management)
- [Prompt caching](#prompt-caching)
- [Evaluation and benchmarks](#evaluation-and-benchmarks)
- [Failure modes](#failure-modes)
- [Papers](#papers)
- [Talks](#talks)
- [Field notes](#field-notes)

## What context engineering is

Context engineering is the discipline of deciding, for every model call, exactly which tokens occupy the window and in what order. It covers retrieval, ranking, compaction, memory, tool output handling and cache layout. It treats the context window as a scarce, ordered, cache-shaped resource rather than a text box. Its unit of work is the assembled request, not the prompt template. It is measured by task success at a given token budget, not by prompt elegance.

## Context windows and attention

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) - The transformer paper, and the reason attention cost scales quadratically with sequence length.
- [FlashAttention](https://arxiv.org/abs/2205.14135) - IO-aware exact attention, the work that made long contexts economically viable.
- [RoFormer (RoPE)](https://arxiv.org/abs/2104.09864) - Rotary position embeddings, the positional scheme most long-context extension tricks build on.
- [YaRN](https://arxiv.org/abs/2309.00071) - Efficient context window extension of RoPE models beyond their training length.
- **Effective context length** - The window a model is sold with and the window where it still reasons reliably are different numbers. Benchmark yours before budgeting against the marketing figure.
- **Position matters** - Instructions at the very start and very end of a long context are attended to far more reliably than anything in the middle. Order is a design decision.

## Retrieval

### Surveys and foundations

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) - The original RAG paper.
- [Retrieval-Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997) - Broad survey covering naive, advanced and modular RAG.
- [Dense Passage Retrieval](https://arxiv.org/abs/2004.04906) - DPR, the dual-encoder baseline that most vector search still resembles.
- [ColBERT](https://arxiv.org/abs/2004.12832) - Late interaction retrieval, a middle ground between dense vectors and full cross-encoding.
- [HyDE: Precise Zero-Shot Dense Retrieval without Relevance Labels](https://arxiv.org/abs/2212.10496) - Generate a hypothetical answer, embed that, retrieve against it.

### Chunking

- **Fixed-size with overlap** - The boring baseline. Usually beats clever schemes until you measure otherwise.
- **Structure-aware chunking** - Split on headings, function boundaries, or table rows. Respecting the document's own structure is the single cheapest retrieval win.
- **Contextual chunk headers** - Prepend the document title and section path to every chunk so an isolated paragraph is still interpretable after retrieval.
- **Parent document retrieval** - Embed small chunks for precision, return the larger parent for context. Removes most "the answer was in the next paragraph" failures.

### Hybrid search and reranking

- [BM25 / Okapi ranking](https://en.wikipedia.org/wiki/Okapi_BM25) - Lexical scoring. Still catches exact identifiers, error codes and rare names that embeddings smear.
- **Reciprocal Rank Fusion** - Score each document as the sum of 1/(k + rank) across result lists. The standard way to merge lexical and vector results without tuning score scales, and it needs no training data.
- [Sentence Transformers cross-encoders](https://www.sbert.net/) - Rerank the top 50 candidates with a cross-encoder before spending context on them.
- **Two-stage retrieval** - Retrieve wide and cheap, rerank narrow and expensive. Almost always better than one perfectly tuned retriever.

### Infrastructure

- [FAISS](https://github.com/facebookresearch/faiss) - Similarity search library, the default for local vector indexes.
- [Qdrant](https://github.com/qdrant/qdrant) - Vector database with payload filtering.
- [Chroma](https://github.com/chroma-core/chroma) - Embedded vector store, good for prototypes and local tools.
- [pgvector](https://github.com/pgvector/pgvector) - Vector similarity inside Postgres, so retrieval stays next to your relational filters.
- [Elasticsearch](https://github.com/elastic/elasticsearch) - Mature lexical search with vector support, worth it when filters and facets matter as much as similarity.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Data framework focused on ingestion, indexing and query pipelines.
- [Haystack](https://github.com/deepset-ai/haystack) - Composable retrieval and generation pipelines.

## Compaction and summarisation

- **Rolling summarisation** - Replace the oldest turns with a summary once the window fills. Cheap, lossy, and the loss is invisible until it is expensive.
- **Structured state extraction** - Instead of prose summaries, maintain a typed record (goal, decisions, open questions, files touched). Survives compaction far better than free text.
- **Anchor the summary in artifacts** - Summarise to references (file paths, ticket ids, commit hashes) rather than restated content, so the agent can re-read the source when it matters.
- **Compaction is a lossy write, not a display change** - Log what got dropped. Debugging an agent whose context was silently rewritten is miserable.
- [LLMLingua](https://github.com/microsoft/LLMLingua) - Prompt compression that drops low-information tokens before the call.

## Agent memory

- **Short-term memory** is the conversation window: exact, ordered, and doomed. Treat it as a cache, not a store.
- **Long-term memory** is anything that survives compaction: files, a database, a vector index. If it is not written down outside the window, it does not exist.
- **File-backed memory** - Let the agent read and write plain markdown files in a workspace. It is inspectable, diffable, greppable, and the user can edit it. This beats opaque embedding stores for most single-user agents.
- **Retrieval-based memory** - Embed past episodes and pull the relevant ones back. Good for scale, bad for auditability, and it will occasionally resurface something stale and confident.
- **Write policy is the hard part** - Deciding what is worth remembering is a harder problem than storing or retrieving it. Prefer explicit, few, curated memories over automatic capture of everything.
- [MemGPT / Letta](https://github.com/letta-ai/letta) - Treats the context window like virtual memory with paging between tiers.
- [Generative Agents](https://arxiv.org/abs/2304.03442) - Memory stream with recency, importance and relevance scoring, the reference design many memory systems copy.
- [MixUA](https://arxiv.org/abs/2611.10439) - Distills trajectories into lessons and scopes each to a user, agent, pair, or everyone.
- [Model Context Protocol](https://modelcontextprotocol.io/) - Open protocol for connecting models to external tools and data sources, so context can come from live systems instead of a snapshot.

## Tool result management

- **Truncate at the boundary, not in the model** - A 40k-token API response should be trimmed by your code before it ever enters the window.
- **Return references, not payloads** - Write the large result to a file or a store and hand back a path plus a preview. The agent can pull what it needs.
- **Paginate, and tell the model there are more pages** - Silent truncation makes a model confidently answer from the first ten rows of a hundred.
- **Schema before data** - A tool that returns 200 rows of JSON should lead with a description of the shape. Cheaper for the model to orient.
- **Drop old tool results** - Once a tool result has been acted on, it is usually dead weight. Evict aggressively; keep the conclusion, not the transcript.
- **Errors are context too** - A raw stack trace teaches the model to retry correctly. A swallowed error teaches it nothing and it will repeat the mistake.

## Prompt caching

- **Stable prefix, volatile suffix** - Put the system prompt, tool definitions and long static documents first, and everything that changes last. Caching only helps if the prefix is byte-identical.
- **Timestamps break caches** - A clock, a request id or a random ordering near the top of the prompt invalidates the whole cached prefix on every call.
- **Cache-aware history editing** - Appending to history is cache friendly. Rewriting or reordering earlier turns is not, and compaction is exactly such a rewrite. Compact rarely and in large steps.
- **Measure hit rate, not just tokens** - Providers report cache reads and writes. If your hit rate is low, the layout is wrong, not the model.
- [vLLM](https://github.com/vllm-project/vllm) - Self-hosted serving with PagedAttention and prefix caching, if you run your own inference.

## Evaluation and benchmarks

- [MTEB](https://github.com/embeddings-benchmark/mteb) - Massive Text Embedding Benchmark, the standard leaderboard for embedding model selection.
- [BEIR](https://github.com/beir-cellar/beir) - Zero-shot IR benchmark across heterogeneous retrieval tasks.
- [Needle in a Haystack](https://github.com/gkamradt/LLMTest_NeedleInAHaystack) - The pressure test that popularised measuring retrieval accuracy by depth and context length.
- [RULER](https://github.com/NVIDIA/RULER) - Synthetic long-context benchmark that goes well past single-needle retrieval.
- [LongBench](https://github.com/THUDM/LongBench) - Bilingual multi-task long-context understanding benchmark.
- [Ragas](https://github.com/explodinggradients/ragas) - Evaluation metrics for RAG pipelines, including faithfulness and context precision.
- [TREC](https://trec.nist.gov/) - Decades of information retrieval evaluation methodology that predates all of this and still applies.
- **Evaluate retrieval separately from generation** - If you only score final answers you cannot tell a retrieval miss from a reasoning miss, and you will tune the wrong half.

## Failure modes

- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) - Performance is highest when relevant information is at the start or end of the context and degrades in the middle.
- **Context rot** - Long-running sessions accumulate stale instructions, dead tool output and superseded decisions. The model follows the old ones. Periodically rebuild the context from ground truth instead of appending forever.
- **Distractor documents** - Retrieved chunks that are topically similar but wrong are worse than retrieving nothing. Precision beats recall once you are past the first few chunks.
- **Instruction dilution** - Every added rule reduces adherence to the others. A 4000-token system prompt does not get followed four times as well as a 1000-token one.
- **Conflicting sources** - Two retrieved documents disagreeing produces confident averaging. Deduplicate and prefer a single authoritative source with a timestamp.
- **Stale memory** - A remembered fact with no expiry becomes a lie. Store when a memory was written and treat old ones as suspect.
- **Over-summarisation** - Compaction that drops the user's original phrasing loses constraints nobody realised were load-bearing. Keep the original request verbatim, always.
- **Silent truncation** - Anything that trims context without telling you turns a debuggable failure into a mysterious one.

## Papers

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)
- [Retrieval-Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997)
- [Dense Passage Retrieval for Open-Domain Question Answering](https://arxiv.org/abs/2004.04906)
- [ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction](https://arxiv.org/abs/2004.12832)
- [Precise Zero-Shot Dense Retrieval without Relevance Labels (HyDE)](https://arxiv.org/abs/2212.10496)
- [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442)
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Self-RAG: Learning to Retrieve, Generate and Critique through Self-Reflection](https://arxiv.org/abs/2310.11511)
- [FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](https://arxiv.org/abs/2205.14135)
- [YaRN: Efficient Context Window Extension of Large Language Models](https://arxiv.org/abs/2309.00071)
- [MTEB: Massive Text Embedding Benchmark](https://arxiv.org/abs/2210.07316)
- [BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models](https://arxiv.org/abs/2104.08663)

## Talks

Rather than link to conference videos that get reuploaded and rot, here are the talk topics worth searching for by name:

- "Lost in the Middle" author presentations, for the attention-position result explained with the plots.
- Stanford CS25 (Transformers United) lectures on long context and retrieval.
- Any recorded walkthrough of Needle in a Haystack methodology, which is the fastest way to understand why context length claims need testing.
- Conference talks on production RAG postmortems. The failure stories are more useful than the architecture diagrams.

## Field notes

Eight rules learned the expensive way. No links, no citations, just things that turned out to be true.

1. **Retrieval quality dominates everything else.** Model choice, prompt wording and temperature are rounding errors next to whether the right chunk was in the window. Spend your time on the retriever.

2. **More context makes systems worse before it makes them better.** The instinct when an answer is wrong is to add more documents. Usually the fix is fewer, better ones. Measure quality per token, not per document.

3. **Every fact must have a location.** If the model states something you cannot trace to a specific chunk, file or tool result, you have no way to debug it and no way to fix it. Design for attribution from the first day.

4. **Compaction is where agents go to die.** Long sessions do not fail dramatically. They quietly forget the constraint from turn three and then confidently violate it at turn forty. Preserve the original user request verbatim across every compaction, no exceptions.

5. **The context window is a cache layout problem.** Order your prompt by volatility: never-changing first, per-session next, per-turn last. This one habit is worth more in latency and cost than most optimisations you will attempt.

6. **Write memory sparingly, read it eagerly.** Systems that remember everything retrieve noise. Systems that remember ten curated things and check them every turn feel eerily competent. The bottleneck is the write policy.

7. **Tool output is the leading cause of context bloat.** Nobody plans to put 60k tokens of JSON in the window. It happens one uncapped API call at a time. Cap every tool at the boundary and log what you trimmed.

8. **If you cannot see the assembled prompt, you cannot fix the system.** Before adding a reranker, a memory layer or a bigger model, build the ability to dump the exact final request to disk. Most bugs are visible in thirty seconds of reading it, and stay invisible for weeks without it.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). One line per entry, no vendor pitches, and every link must resolve.

## License

CC0 1.0 Universal. See [LICENSE](LICENSE). To the extent possible under law, the contributors have waived all copyright and related rights to this list.
