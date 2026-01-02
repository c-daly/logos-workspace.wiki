# Hermes Architecture

Hermes provides stateless language services - embeddings, NLP, speech processing.

**Repository:** [hermes](https://github.com/c-daly/hermes)
**Port:** 18000

---

## Role

Hermes handles all linguistic processing:
- Text embeddings for semantic search
- NLP preprocessing (tokens, POS, NER)
- Speech-to-text transcription
- Text-to-speech synthesis

**Key principle:** Hermes is stateless. It doesn't store data - it processes and returns.

---

## API Endpoints

| Endpoint | Purpose | Status |
|----------|---------|--------|
| `/embed_text` | Generate text embeddings | **Implemented** |
| `/simple_nlp` | NLP preprocessing | **Implemented** |
| `/stt` | Speech-to-text | **Implemented** |
| `/tts` | Text-to-speech | **Implemented** |
| `/health` | Service health check | **Implemented** |

---

## Embedding Pipeline

```
Text ──► Tokenize ──► Model Encode ──► Vector (384d)
                          │
                          ▼
                    Milvus Insert
```

### Supported Models

| Type | Default Model | Config |
|------|---------------|--------|
| Embedding | all-MiniLM-L6-v2 | `HERMES_EMBED_MODEL` |
| NLP | en_core_web_sm | `HERMES_NLP_MODEL` |
| STT | whisper-small | `HERMES_STT_MODEL` |

---

## NLP Processing

`/simple_nlp` returns:

```json
{
  "tokens": ["the", "red", "block"],
  "pos_tags": ["DET", "ADJ", "NOUN"],
  "entities": [{"text": "block", "label": "OBJECT"}],
  "noun_chunks": ["the red block"]
}
```

---

## Integration Points

| Consumer | Use Case |
|----------|----------|
| Sophia | Embed entities for Milvus, NLP for intent parsing |
| Apollo | STT for voice input, TTS for responses |
| HCG ingestion | Embed text fields on graph nodes |

---

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `HERMES_PORT` | 18000 | API port |
| `MILVUS_HOST` | localhost | Vector store |
| `MILVUS_PORT` | 19530 | Milvus gRPC |
| `HERMES_EMBED_MODEL` | all-MiniLM-L6-v2 | Embedding model |

---

## Deployment

Hermes can run:
- **Standalone** - Direct API calls
- **As sidecar** - Co-located with Sophia
- **Shared service** - Single instance for multiple consumers

---

## Key Files

| File | Purpose |
|------|---------|
| `src/hermes/api.py` | FastAPI endpoints |
| `src/hermes/embedding.py` | Embedding logic |
| `src/hermes/nlp.py` | NLP processing |
| `src/hermes/speech.py` | STT/TTS |

---

## See Also

- [Architecture](Architecture)
- [HCG & Ontology](HCG-Ontology)
- [Ingestion](Ingestion)
