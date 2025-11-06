# AFv2 Pattern #10: RAG (Retrieval-Augmented Generation)

**Flowise AgentFlow v2 Pattern Template**

A Flowise workflow demonstrating Retrieval-Augmented Generation (RAG) - combining semantic document search with LLM-powered generation to provide accurate, cited answers grounded in a knowledge base.

---

## 📊 Workflow Architecture

**[View Full Workflow Diagram →](./WORKFLOW-DIAGRAM.md)**

```mermaid
graph LR
    Start([🎬 Start])
    QueryAnalyzer[🔍 Query Analyzer]
    Retriever[📚 Retriever]
    Generator[🤖 Generator LLM]
    Formatter[✨ Formatter]
    Reply([💬 Direct Reply])

    Start --> QueryAnalyzer
    QueryAnalyzer --> Retriever
    Retriever --> Generator
    Generator --> Formatter
    Formatter --> Reply

    style Start fill:#7EE787
    style QueryAnalyzer fill:#4DD0E1
    style Retriever fill:#b8bedd
    style Generator fill:#64B5F6
    style Formatter fill:#4DD0E1
    style Reply fill:#FFD700
```

---

## Overview

This pattern template demonstrates how to build a RAG (Retrieval-Augmented Generation) system using Flowise AgentFlow v2. It retrieves relevant documents from a knowledge base and uses them to generate accurate, cited answers.

### What is RAG?

**Retrieval-Augmented Generation** combines:
1. **Semantic Search**: Finding relevant documents using vector similarity
2. **Context Injection**: Providing retrieved documents to an LLM
3. **Grounded Generation**: LLM answers based on provided context (not memorized data)
4. **Source Citation**: Tracking which documents informed the answer

### Why RAG?

- ✅ **Reduces hallucination**: LLM answers from real documents
- ✅ **Domain specificity**: Works with proprietary/specialized knowledge
- ✅ **Transparency**: Users see which sources informed the answer
- ✅ **Cost efficiency**: Smaller context windows than full document injection
- ✅ **Always current**: Knowledge base can be updated without retraining

---

## Features

### Novel Contributions to AFv2 Pattern Library

This is the **first AFv2 pattern** to demonstrate:

1. **Retriever Node** (`retrieverAgentflow`)
   - Semantic search over Flowise Document Stores
   - Returns top K documents with metadata
   - Configurable output format (text or text with metadata)

2. **LLM Node** (`llmAgentflow`)
   - Direct LLM access without full agent wrapper
   - 50-70% cheaper than agent nodes (no tool-calling overhead)
   - JSON structured output for consistent response format

3. **Citation Tracking**
   - Source metadata preserved through pipeline
   - JSON schema includes `sources_used` array
   - Formatter adds source references to final answer

4. **Confidence Scoring**
   - LLM assigns confidence score (0.0-1.0) based on document relevance
   - Low confidence triggers warning to user
   - No relevant documents handled gracefully

---

## Workflow Components

### 6 Nodes (Linear Pipeline)

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | **Start** | `startAgentflow` | Capture user question |
| 2 | **Query Analyzer** | `agentAgentflow` | Extract optimal search terms |
| 3 | **Retriever** | `retrieverAgentflow` | Semantic search over Document Store |
| 4 | **Generator** | `llmAgentflow` | Generate answer with JSON schema |
| 5 | **Formatter** | `agentAgentflow` | Format answer with citations |
| 6 | **Direct Reply** | `directReply` | Return formatted answer |

### 5 Edges (Sequential Flow)

```
Start → Query Analyzer → Retriever → Generator → Formatter → Reply
```

### State Management

| Variable | Set By | Used By | Purpose |
|----------|--------|---------|---------|
| `query` | Query Analyzer | Retriever | Extracted search terms |
| `docs` | Retriever | Generator | Retrieved documents with metadata |
| `answer` | Generator | Formatter | JSON: {answer, confidence, sources_used} |
| `final_answer` | Formatter | Direct Reply | User-friendly formatted text |

---

## Use Cases

### Perfect For

- ✅ **Customer Support**: Answer questions from knowledge base/docs
- ✅ **Internal Documentation**: Query company policies, procedures
- ✅ **Research Assistant**: Find information in research papers
- ✅ **Compliance Q&A**: Answer questions about regulations/standards
- ✅ **Product Information**: Technical specs, manuals, FAQs

### Examples

**Example 1: Customer Support**
```
User: "What is the refund policy for damaged items?"
→ Query Analyzer: "refund policy damaged items return process"
→ Retriever: [5 relevant policy documents]
→ Generator: {answer: "Items damaged during shipping...", confidence: 0.92, sources: ["Policy Doc v2.3"]}
→ Formatter: "According to our refund policy (Policy Doc v2.3, Section 3.2)..."
```

**Example 2: Technical Documentation**
```
User: "How do I configure SSL for the API?"
→ Query Analyzer: "SSL API configuration setup"
→ Retriever: [Installation guide, Security docs, API reference]
→ Generator: {answer: "To configure SSL...", confidence: 0.88, sources: ["Security Guide", "API Docs"]}
→ Formatter: "Based on the Security Guide and API Documentation: To configure SSL..."
```

**Example 3: No Relevant Documents**
```
User: "What is your policy on time travel?"
→ Query Analyzer: "time travel policy"
→ Retriever: [0 relevant documents or low relevance]
→ Generator: {answer: "I don't have information on that topic", confidence: 0.12, sources: []}
→ Formatter: "⚠️ I don't have information on that topic in the knowledge base."
```

---

## Installation

### Prerequisites

1. **Flowise Instance**: Running Flowise (self-hosted or cloud)
2. **API Keys**:
   - Anthropic API Key (for Query Analyzer and Formatter agents)
   - OpenAI API Key (for Generator LLM - GPT-4o-mini)
3. **Document Store**: Pre-configured Document Store with upserted documents

### Import Workflow

1. **Import JSON**:
   ```bash
   # In Flowise UI
   Agentflows → Import → Select 10-rag-pattern.json
   ```

2. **Configure Document Store**:
   - Open Retriever node
   - Select your Document Store from dropdown
   - Click Save

3. **Verify API Keys**:
   - Check Query Analyzer agent: Anthropic API Key configured
   - Check Generator LLM: OpenAI API Key configured
   - Check Formatter agent: Anthropic API Key configured

4. **Test Workflow**:
   - Click "Chat" button
   - Enter test question
   - Verify response includes source citations

---

## Configuration

### Document Store Setup

**See [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md) for detailed instructions.**

Quick setup:
1. Create Document Store in Flowise (Vector DB + Embeddings)
2. Upload sample documents (PDFs, text files, etc.)
3. Upsert documents to generate embeddings
4. Note Document Store ID for Retriever configuration

### Model Selection

**Query Analyzer Agent**:
- **Model**: Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`)
- **Temperature**: 0.3 (deterministic query extraction)
- **Why**: Strong reasoning for extracting optimal search terms

**Generator LLM**:
- **Model**: GPT-4o-mini (`gpt-4o-mini`)
- **Temperature**: 0.3 (focused generation)
- **Why**: Cost-effective, supports JSON structured output, 128K context

**Formatter Agent**:
- **Model**: Claude Sonnet 4.5
- **Temperature**: 0.5 (balanced formatting)
- **Why**: Excellent at natural language formatting and citation

### Customization Options

**Adjust Retriever**:
- `topK`: Change number of documents retrieved (default: 5)
- `outputFormat`: Use `"text"` for simpler output (no metadata)

**Modify JSON Schema**:
```javascript
// Add reasoning field to LLM structured output
{
  "key": "reasoning",
  "type": "string",
  "description": "Explain how documents support the answer"
}
```

**Add Knowledge Bases**:
- Add multiple Document Stores to Retriever
- Route by document type using Condition node
- Parallel retrieval from multiple stores

---

## Testing

**See [TESTING.md](./TESTING.md) for complete test cases and expected results.**

### Quick Test

**Test Question**: "What is the refund policy?"

**Expected Behavior**:
1. Query Analyzer extracts: "refund policy"
2. Retriever returns 3-5 documents
3. Generator produces JSON with confidence > 0.7
4. Formatter adds source citations
5. Reply includes: "According to [Source]..."

### Validation

```bash
# Validate workflow structure
python3 /path/to/context-foundry/extensions/flowise/validate_workflow.py 10-rag-pattern.json

# Expected output:
# ✅ ALL VALIDATIONS PASSED
```

---

## Architecture Details

### Why LLM Node vs Agent Node?

**LLM Node Benefits**:
- **Cost**: 50-70% cheaper (no tool selection overhead)
- **Speed**: Faster response (single LLM call)
- **Determinism**: JSON schema ensures structured output
- **Simplicity**: Single-purpose generation task

**Agent Node Benefits**:
- **Tool Use**: Can call external APIs, search, etc.
- **Multi-step**: Can reason and iterate
- **Flexibility**: Handles complex workflows

**Use LLM Node when**: Single-purpose generation from provided context
**Use Agent Node when**: Need tool calling or multi-step reasoning

### State Flow

```
[Start] question
    ↓
[Query Analyzer] → state.query = "search terms"
    ↓
[Retriever] (uses state.query) → state.docs = "retrieved text"
    ↓
[Generator] (uses state.docs + question) → state.answer = {JSON}
    ↓
[Formatter] (uses state.answer) → state.final_answer = "formatted text"
    ↓
[Reply] (uses state.final_answer)
```

### Error Handling

**No Relevant Documents**:
- Retriever returns empty or low-relevance docs
- Generator assigns confidence < 0.3
- Formatter outputs: "I don't have information on that topic"

**Document Store Not Configured**:
- Retriever fails with error
- Workflow stops at Retriever node
- User must configure Document Store ID

**Low Confidence**:
- Generator assigns confidence < 0.3
- Formatter adds warning: "⚠️ This answer has low confidence"

---

## Comparison to Other Patterns

| Feature | Pattern #10 (RAG) | Pattern #2 (Parallel) | Pattern #9 (API Integration) |
|---------|-------------------|----------------------|------------------------------|
| **External Data** | Document Store | None | External API |
| **Citation Support** | ✅ Yes | ❌ No | ❌ No |
| **Grounded Output** | ✅ Yes | ❌ No | ✅ Yes |
| **JSON Schema** | ✅ Yes | ❌ No | ❌ No |
| **Cost** | High (LLM node) | Medium | Low (conditions) |
| **Complexity** | Moderate | Medium | Medium |

---

## Troubleshooting

### Issue: No Documents Retrieved

**Symptoms**: Retriever returns empty, low confidence

**Causes**:
- Document Store not upserted
- Query terms don't match document content
- Document Store misconfigured

**Solutions**:
1. Verify documents uploaded and upserted
2. Check embedding model matches Document Store
3. Test query terms manually in Document Store UI

### Issue: LLM Not Returning JSON

**Symptoms**: Generator output is plain text, not JSON

**Causes**:
- JSON structured output not configured
- Wrong model (not GPT-4o-mini or Claude)
- System message missing JSON instructions

**Solutions**:
1. Verify `llmStructuredOutput` array configured
2. Use OpenAI model (GPT-4o-mini) or Claude
3. Check system message includes JSON schema instructions

### Issue: Missing Source Citations

**Symptoms**: Answer lacks source references

**Causes**:
- Retriever `outputFormat` set to `"text"` (no metadata)
- Generator not extracting sources
- Formatter not adding citations

**Solutions**:
1. Set Retriever `outputFormat` to `"textWithMetadata"`
2. Verify `sources_used` in JSON schema
3. Check Formatter system message includes citation instructions

---

## License

This pattern template is part of the Context Foundry AFv2 Pattern Library.

**License**: MIT

---

## Contributing

Contributions welcome! To extend this pattern:

1. Fork the Context Foundry repository
2. Modify `10-rag-pattern.json`
3. Run validator: `python3 validate_workflow.py 10-rag-pattern.json`
4. Submit pull request with description

---

## Credits

**Built with**: [Context Foundry](https://github.com/snedea/context-foundry)
**Pattern Type**: Flowise AgentFlow v2
**Author**: Context Foundry Autonomous Orchestrator
**Date**: 2025-01-13

---

## Related Patterns

- **Pattern #2 (Parallel)**: Multi-source information gathering
- **Pattern #9 (API Integration)**: External HTTP API calls
- **Pattern #4 (Iteration)**: Quality improvement loops

---

## Support

- **Documentation**: [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md), [TESTING.md](./TESTING.md)
- **Validation**: Run `validate_workflow.py` for structural checks
- **Flowise Docs**: https://docs.flowiseai.com
- **Context Foundry**: https://github.com/snedea/context-foundry

🤖 **Generated autonomously by Context Foundry**
