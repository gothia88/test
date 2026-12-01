# 02 — RagStarter

**Path:** `D:\RagStarter` · **Type:** retrieval-augmented chat over your documents ·
**Ports:** API `:5080`, UI `:5081` · **Infra:** none (SQLite; Ollama optional)

Use it when the product is *"ask questions about our content"*: support assistants,
internal knowledge search, document Q&A. Runs fully offline.

---

## 1. Solution map

```
src/
  SharedKernel/     Result/Error, Entity, IDateTimeProvider
  Domain/           Document (status, chunk count), DocumentChunk (Text, Embedding, TokenCount),
                    Conversation + ConversationMessage (citations JSON), errors
  Application/      Documents/{Ingest,List,Delete}
                    Chat/{Ask,GetConversation}
                    Abstractions: IDocumentTextExtractor, ITextChunker, IDocumentRetriever,
                                  IApplicationDbContext
  Infrastructure/   Ai (Microsoft.Extensions.AI 11.0.1: IChatClient + IEmbeddingGenerator,
                        OpenAI-compatible provider, Deterministic provider for tests)
                    Documents (FileTextExtractor + PdfPig, ParagraphTextChunker,
                               SqliteDocumentRetriever, VectorMath)
                    Database (EF Core 10 + SQLite, InitialCreate migration)
  Api/              /api/documents, /api/chat/stream (SSE), Scalar
  Web/              Blazor Interactive Server: Chat.razor, Documents.razor
```

**Dependency flow:** `Web → Api → Infrastructure → Application → Domain → SharedKernel`.

The important rule, enforced by an architecture test: **`Application` must never
reference a provider SDK** (`OpenAI`, `Azure.AI.OpenAI`, `OllamaSharp`). It only sees
`IChatClient`.

---

## 2. The two pipelines

### Ingestion — `POST /api/documents`

```
IFormFile → IngestDocumentCommand (file buffered to MemoryStream)
  ├─ FileTextExtractor      .txt .md .csv .json .log (+ .pdf via PdfPig)
  ├─ ParagraphTextChunker   ~1200 chars, ~200 char overlap
  ├─ IEmbeddingGenerator    ONE batched call for all chunks
  └─ EF Core/SQLite         Document(status=Ready, ChunkCount) + N DocumentChunk
```

Guard rails already implemented: extension allow-list, 20 MB limit, empty-content
rejection, duplicate-filename conflict.

### Asking — `POST /api/chat/stream`

```
AskQuestionHandler
  ├─ get/create Conversation, persist the USER turn first   ← survives model failure
  ├─ IDocumentRetriever → embed question → cosine top-K over stored chunks
  ├─ RagPrompt   system rules + numbered CONTEXT blocks [1] [2] …
  ├─ IChatClient streaming completion
  └─ persist ASSISTANT turn + citations (JSON)
```

The SSE contract (`ChatStreamEvent`):

```
data: {"kind":"Citations","citations":[...],"conversationId":"..."}
data: {"kind":"Delta","text":"Refunds are "}
data: {"kind":"Delta","text":"processed within "}
data: {"kind":"Completed","conversationId":"..."}
data: {"kind":"Error","text":"..."}
```

Citations are emitted **before** the first token so the UI can render sources while
the answer streams.

---

## 3. Configuration

| Key | Default | Notes |
|---|---|---|
| `AI:Provider` | `OpenAICompatible` | or `Deterministic` (offline/tests) |
| `AI:Endpoint` | `http://localhost:11434/v1` | Ollama; Foundry Local `:5273/v1`; LM Studio `:1234/v1` |
| `AI:ApiKey` | `local` | local servers ignore it |
| `AI:ChatModel` | `llama3.2` | |
| `AI:EmbeddingModel` | `nomic-embed-text` | |
| `AI:EmbeddingDimensions` | `768` | must match the embedding model |
| `AI:Temperature` / `AI:MaxOutputTokens` | `0.2` / `1024` | |
| `ConnectionStrings:Database` | `Data Source=rag.db` | delete the file to reset |

Options are read **lazily** (`AiOptions` is resolved from DI, not captured at
registration). That is deliberate: it is what lets `WebApplicationFactory` override the
provider in integration tests.

---

## 4. Run

```powershell
cd D:\RagStarter

# model (once)
ollama pull llama3.2
ollama pull nomic-embed-text

& 'D:\dotnet\dotnet.exe' run --project src/Api    # :5080, Scalar at /scalar/v1
& 'D:\dotnet\dotnet.exe' run --project src/Web    # :5081
```

**No model?** Use the deterministic provider — real retrieval, real streaming,
deterministic vectors:

```powershell
$env:AI__Provider='Deterministic'
& 'D:\dotnet\dotnet.exe' run --project src/Api
```

Migrations are applied automatically on startup.

---

## 5. Extending it

**Add a file type** → extend `FileTextExtractor.CanHandle` + `ExtractAsync`
(e.g. `DocumentFormat.OpenXml` for `.docx`).

**Tune chunking** → `ParagraphTextChunker.MaxCharacters` / `OverlapCharacters`.
This is the highest-leverage knob for answer quality — change it before touching prompts.

**Change the prompt** → `Application/Chat/Ask/RagPrompt.cs` (single source of truth,
unit-tested).

**Swap the vector store** → implement `IDocumentRetriever`. Nothing else changes:

```csharp
internal sealed class PgVectorDocumentRetriever(...) : IDocumentRetriever
{
    public Task<IReadOnlyList<RetrievedChunk>> RetrieveAsync(string query, int topK, CancellationToken ct)
        => // SELECT ... ORDER BY embedding <=> $1 LIMIT $2
}
```

**Change provider** → configuration only; the code path is identical.

**Add a chat feature** (e.g. regenerate, feedback) → new slice under
`Application/Chat/<UseCase>/`; for streaming use the `IAskQuestionHandler` pattern.

---

## 6. Tests

```powershell
& 'D:\dotnet\dotnet.exe' test          # 24 tests, no Docker, no model, no network
```

- **Architecture (5):** layering + "no provider SDK in Application".
- **Unit (16):** chunker boundaries/overlap, cosine similarity, prompt formatting,
  ingest handler (success/unsupported/duplicate), ask handler (citations → deltas →
  completed, empty question, unknown conversation).
- **Integration (3):** real HTTP upload → retrieve → SSE stream → persisted answer.

> When asserting on SSE in tests, **reassemble the `Delta` frames** — the answer is
> streamed word by word, so a phrase never appears contiguously in the raw body.

---

## 7. Known limits / next steps

1. **Only the deterministic provider has been executed end-to-end** on this machine.
   The OpenAI-compatible path compiles and shares the same `IChatClient`, but nobody has
   asked a real local model a question yet. Do that first.
2. **Retrieval is exact cosine over every chunk in SQLite** (`O(n)` per query).
   Fine for thousands of chunks; replace `IDocumentRetriever` for production.
3. **No hybrid search, no reranking.** Add keyword + vector fusion and a reranker before
   expecting good answers on large or identifier-heavy corpora.
4. **No auth, no rate limiting, no per-user quotas.** Model calls are the expensive part.
5. **No evaluation harness.** Wire `Microsoft.Extensions.AI.Evaluation` (groundedness,
   relevance) against a golden question set in CI.
6. **PDF extraction is text-layer only** — scanned PDFs need OCR.
7. **Vectors live in SQLite, not `Microsoft.Extensions.VectorData`.** A deliberate
   trade-off so uploads survive restarts without extra infrastructure.
