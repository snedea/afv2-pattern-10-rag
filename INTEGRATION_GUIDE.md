# Integration Guide: AFv2 Pattern #10 - RAG

**Document Store Setup and Configuration**

This guide walks you through setting up the Document Store prerequisite for the RAG pattern.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Document Store Creation](#document-store-creation)
3. [Document Upload and Upsert](#document-upload-and-upsert)
4. [Retriever Configuration](#retriever-configuration)
5. [Testing the Integration](#testing-the-integration)
6. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required

- ✅ Flowise instance (self-hosted or cloud)
- ✅ Vector database (Pinecone, Supabase, Chroma, or built-in Flowise DB)
- ✅ Embedding model API key (OpenAI, Cohere, or HuggingFace)
- ✅ Sample documents to upload (PDF, TXT, DOCX, etc.)

### Recommended

- ✅ At least 10-20 documents for meaningful testing
- ✅ Documents in consistent format (all PDF or all TXT)
- ✅ Domain-specific content (not generic web pages)

---

## Document Store Creation

### Step 1: Choose Vector Database

**Flowise supports multiple vector databases:**

| Database | Best For | Setup Complexity | Cost |
|----------|----------|-----------------|------|
| **Flowise In-Memory** | Development, small datasets | Low | Free |
| **Pinecone** | Production, large datasets | Medium | Paid ($0.096/GB/month) |
| **Supabase** | Self-hosted, PostgreSQL | Medium | Free (self-host) |
| **Chroma** | Local development | Low | Free |

**Recommendation for this pattern**: Start with Flowise In-Memory for testing, migrate to Pinecone/Supabase for production.

### Step 2: Create Document Store in Flowise

1. **Navigate to Document Stores**:
   ```
   Flowise UI → Document Stores → + Create New
   ```

2. **Configure Store**:
   ```
   Name: "RAG Knowledge Base"
   Description: "Sample documents for RAG pattern testing"
   Vector Store: Flowise In-Memory (or your chosen DB)
   Embedding Model: text-embedding-3-small (OpenAI)
   Chunk Size: 1000 tokens
   Chunk Overlap: 200 tokens
   ```

3. **Save Document Store**:
   - Click "Create"
   - Note the **Document Store ID** (you'll need this for Retriever configuration)

### Step 3: Configure Embeddings

**Embedding Model Options:**

| Model | Provider | Cost | Quality | Speed |
|-------|----------|------|---------|-------|
| **text-embedding-3-small** | OpenAI | $0.02/1M tokens | Good | Fast |
| **text-embedding-3-large** | OpenAI | $0.13/1M tokens | Excellent | Medium |
| **embed-english-v3.0** | Cohere | $0.10/1M tokens | Good | Fast |
| **all-MiniLM-L6-v2** | HuggingFace | Free | Adequate | Fast |

**Recommendation**: `text-embedding-3-small` (OpenAI) - best balance of cost/quality

**Configure in Flowise**:
1. Go to Settings → Credentials
2. Add OpenAI API Key if not already configured
3. Verify embedding model selected in Document Store

---

## Document Upload and Upsert

### Step 4: Prepare Sample Documents

**Create a sample knowledge base** for testing. Example topics:

**Option 1: Customer Support KB**
```
documents/
├── refund-policy.pdf           # Refund and return policies
├── shipping-policy.pdf         # Shipping times and costs
├── product-warranty.pdf        # Warranty terms and coverage
├── faq.pdf                     # Frequently asked questions
└── contact-information.pdf     # Support contact details
```

**Option 2: Technical Documentation**
```
documents/
├── installation-guide.pdf      # Setup and installation
├── configuration.pdf           # Configuration options
├── api-reference.pdf           # API endpoints and parameters
├── troubleshooting.pdf         # Common issues and solutions
└── security-guide.pdf          # Security best practices
```

**Document Preparation Tips**:
- ✅ Use clear, descriptive filenames
- ✅ Include metadata in documents (titles, headers, sections)
- ✅ Keep documents focused on specific topics
- ✅ Remove duplicate content across documents
- ✅ Use consistent formatting (headings, lists, etc.)

### Step 5: Upload Documents to Flowise

1. **Navigate to Document Store**:
   ```
   Document Stores → Select "RAG Knowledge Base" → Upload
   ```

2. **Upload Files**:
   - Click "Upload Documents"
   - Select 5-20 PDF/TXT files
   - Wait for upload to complete

3. **Configure Document Processing**:
   ```
   Text Splitter: Recursive Character (recommended)
   Chunk Size: 1000 tokens
   Chunk Overlap: 200 tokens
   Metadata: Extract from document headers
   ```

### Step 6: Upsert Documents (Generate Embeddings)

**CRITICAL**: Documents must be upserted to generate embeddings before retrieval works.

1. **Select All Documents**:
   - Check "Select All" checkbox
   - Or manually select documents to upsert

2. **Click "Upsert"**:
   - Flowise will process documents
   - Generate embeddings for each chunk
   - Store in vector database

3. **Wait for Completion**:
   ```
   Processing: [█████████████████] 100%
   Status: ✅ Upserted 47 chunks from 5 documents
   ```

4. **Verify Upsert**:
   - Check "Total Chunks" count
   - Should match expected number (documents × chunks per document)

---

## Retriever Configuration

### Step 7: Get Document Store ID

**Option 1: From UI**:
1. Document Stores → Select "RAG Knowledge Base"
2. Copy ID from URL: `https://flowise.com/document-stores/{DOCUMENT_STORE_ID}`

**Option 2: From API**:
```bash
curl https://your-flowise-instance.com/api/v1/document-stores \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Step 8: Configure Retriever Node

1. **Import RAG Pattern**:
   - Import `10-rag-pattern.json` to Flowise

2. **Open Retriever Node**:
   - Double-click "Document Store Retriever" node

3. **Configure Document Store**:
   ```
   Knowledge (Document Stores):
   └─ Document Store: [Select "RAG Knowledge Base" from dropdown]
      OR
   └─ Document Store ID: {PASTE_YOUR_DOCUMENT_STORE_ID}
   ```

4. **Verify Settings**:
   ```
   Retriever Query: {{$flow.state.query}} ✅ (pre-configured)
   Output Format: textWithMetadata ✅ (pre-configured)
   Top K: 5 (default, adjustable)
   ```

5. **Save Node**:
   - Click "Save"
   - Verify no validation errors

---

## Testing the Integration

### Step 9: Test Retrieval

**Test 1: Direct Retriever Test**

1. Click "Test" on Retriever node
2. Enter test query: "refund policy"
3. Verify output:
   ```
   [Document 1]
   Page Content: Our refund policy allows returns within 30 days...
   Source: refund-policy.pdf, page 1

   [Document 2]
   Page Content: Damaged items can be returned for a full refund...
   Source: refund-policy.pdf, page 2
   ...
   ```

**Test 2: End-to-End Workflow Test**

1. Click "Chat" button on workflow
2. Enter question: "What is the refund policy for damaged items?"
3. Verify response includes:
   - ✅ Accurate answer from documents
   - ✅ Source citations (e.g., "According to refund-policy.pdf...")
   - ✅ Confidence score mention (if visible)

**Test 3: No Relevant Documents**

1. Enter unrelated question: "What is your policy on time travel?"
2. Verify response:
   - ✅ "I don't have information on that topic"
   - ✅ Low confidence warning
   - ✅ No fabricated answer

---

## Advanced Configuration

### Adjusting Retrieval Parameters

**Top K (Number of Documents)**:
```
Default: 5
Range: 1-20
Recommendation: 3-7 for most use cases
```

**When to increase**:
- Complex questions requiring multiple sources
- Large knowledge base with diverse topics

**When to decrease**:
- Simple questions with clear answers
- Cost reduction (fewer LLM input tokens)

**Chunk Size and Overlap**:
```
Chunk Size: 500-2000 tokens
Chunk Overlap: 10-20% of chunk size
```

**Guidelines**:
- Smaller chunks: More precise retrieval, more API calls
- Larger chunks: More context, but less precise
- Overlap: Prevents important info from being split across chunks

### Multi-Source Retrieval

**Add Multiple Document Stores**:
1. Create separate Document Stores:
   - "Product Documentation"
   - "Customer Support KB"
   - "Internal Policies"

2. Configure Retriever with multiple stores:
   ```
   Knowledge (Document Stores):
   └─ Document Store 1: Product Documentation
   └─ Document Store 2: Customer Support KB
   └─ Document Store 3: Internal Policies
   ```

3. Retriever will search all stores and rank results by relevance

---

## Troubleshooting

### Issue: "No documents found"

**Symptoms**: Retriever returns empty or "No results"

**Causes**:
- Documents not upserted
- Query terms don't match document content
- Embedding model mismatch

**Solutions**:
1. Verify documents upserted in Document Store UI
2. Check "Total Chunks" count > 0
3. Test with exact phrase from document
4. Re-upsert documents if needed

### Issue: Low relevance results

**Symptoms**: Retrieved documents not related to query

**Causes**:
- Query too vague
- Document Store has limited content
- Chunk size too large

**Solutions**:
1. Refine query to be more specific
2. Add more relevant documents to store
3. Reduce chunk size (500-1000 tokens)
4. Increase chunk overlap (20%)

### Issue: Embeddings fail

**Symptoms**: Upsert fails with API error

**Causes**:
- Invalid API key
- Rate limit exceeded
- Network issues

**Solutions**:
1. Verify OpenAI API key in Flowise Settings
2. Check API quota/rate limits
3. Retry upsert after delay
4. Use different embedding model (Cohere, HuggingFace)

### Issue: Document Store not appearing in dropdown

**Symptoms**: Retriever node doesn't show Document Store

**Causes**:
- Document Store not created
- Flowise cache issue
- Permission issues

**Solutions**:
1. Verify Document Store exists in Flowise UI
2. Refresh browser page
3. Clear Flowise cache
4. Manually enter Document Store ID

---

## Performance Optimization

### Indexing Strategy

**For large knowledge bases (1000+ documents)**:
1. Use production vector database (Pinecone, Supabase)
2. Enable metadata filtering
3. Create separate stores by topic/category
4. Use hybrid search (vector + keyword)

### Cost Optimization

**Embedding costs**:
- Use smaller embedding model (text-embedding-3-small)
- Increase chunk size to reduce chunk count
- Cache embeddings (don't re-upsert unnecessarily)

**LLM costs**:
- Reduce Top K (fewer documents retrieved)
- Use GPT-4o-mini for generation (not GPT-4)
- Implement caching for common queries

---

## Next Steps

✅ **Document Store configured and tested**
✅ **RAG pattern ready to use**

**Recommended**:
1. Test with 10-20 diverse questions
2. Monitor response quality and citations
3. Adjust retrieval parameters based on results
4. Add more documents to improve coverage
5. Implement feedback loop for continuous improvement

---

## Support

**Issues?**
- Check [Troubleshooting](#troubleshooting) section
- Review [Flowise Documentation](https://docs.flowiseai.com)
- Validate workflow: `python3 validate_workflow.py 10-rag-pattern.json`

**Need help?**
- Flowise Community: https://github.com/FlowiseAI/Flowise/discussions
- Context Foundry: https://github.com/snedea/context-foundry

🤖 **Generated by Context Foundry**
