# Testing Guide: AFv2 Pattern #10 - RAG

**Comprehensive Test Cases and Expected Results**

This guide provides detailed test cases for validating the RAG pattern workflow.

---

## Table of Contents

1. [Test Environment Setup](#test-environment-setup)
2. [Test Case 1: Basic RAG Query](#test-case-1-basic-rag-query)
3. [Test Case 2: No Relevant Documents](#test-case-2-no-relevant-documents)
4. [Test Case 3: Multi-Source Answer](#test-case-3-multi-source-answer)
5. [Structural Validation](#structural-validation)
6. [Performance Testing](#performance-testing)
7. [Edge Cases](#edge-cases)

---

## Test Environment Setup

### Prerequisites

Before running tests, ensure:
- ✅ RAG pattern imported to Flowise
- ✅ Document Store configured with sample documents
- ✅ At least 10-20 documents upserted
- ✅ API keys configured (Anthropic, OpenAI)

### Sample Document Store

**Create a test knowledge base** with these documents:

```
Test Knowledge Base/
├── refund-policy.txt           # Refund rules and timeframes
├── shipping-policy.txt         # Shipping costs and delivery times
├── product-warranty.txt        # Warranty coverage and claims
├── customer-support.txt        # Contact information and hours
└── faq.txt                     # Common questions and answers
```

**Sample Content** (refund-policy.txt):
```
REFUND POLICY

1. General Policy
All products can be returned within 30 days of purchase for a full refund.

2. Damaged Items
Items damaged during shipping are eligible for immediate replacement or full refund.
Contact customer support within 48 hours of delivery.

3. Return Process
- Contact support to initiate return
- Receive return authorization number
- Ship item back with tracking
- Refund processed within 5-7 business days

4. Exclusions
- Sale items (final sale, no returns)
- Opened software or digital products
- Custom or personalized items
```

---

## Test Case 1: Basic RAG Query

### Objective

Verify the workflow correctly retrieves relevant documents and generates a grounded answer with source citations.

### Input

**Question**: "What is the refund policy for damaged items?"

### Expected Flow

1. **Query Analyzer** extracts search terms:
   ```
   Input: "What is the refund policy for damaged items?"
   Output: "refund policy damaged items shipping replacement"
   State Update: state.query = "refund policy damaged items shipping replacement"
   ```

2. **Retriever** searches Document Store:
   ```
   Query: "refund policy damaged items shipping replacement"
   Retrieved Documents (Top 5):

   [1] refund-policy.txt (Score: 0.92)
   "Items damaged during shipping are eligible for immediate replacement or full refund.
   Contact customer support within 48 hours of delivery."

   [2] refund-policy.txt (Score: 0.88)
   "All products can be returned within 30 days of purchase for a full refund."

   [3] customer-support.txt (Score: 0.65)
   "For damaged items, contact support at support@example.com or call 1-800-SUPPORT."

   [4] shipping-policy.txt (Score: 0.52)
   "We inspect all items before shipping. Report damage within 48 hours."

   [5] product-warranty.txt (Score: 0.48)
   "Warranty covers manufacturing defects but not shipping damage."

   State Update: state.docs = [formatted documents with metadata]
   ```

3. **Generator LLM** creates JSON answer:
   ```json
   {
     "answer": "Items damaged during shipping are eligible for immediate replacement or a full refund. You must contact customer support within 48 hours of delivery to report the damage and initiate the return process.",
     "confidence": 0.92,
     "sources_used": ["refund-policy.txt", "customer-support.txt"]
   }
   ```
   State Update: state.answer = {JSON object above}

4. **Formatter Agent** adds citations:
   ```
   Input: {JSON from Generator}
   Output:
   "Items damaged during shipping are eligible for immediate replacement or a full refund. You must contact customer support within 48 hours of delivery to report the damage and initiate the return process.

   Sources:
   - refund-policy.txt (Section 2: Damaged Items)
   - customer-support.txt (Contact Information)
   "
   State Update: state.final_answer = [formatted text above]
   ```

5. **Direct Reply** returns formatted answer to user

### Success Criteria

| Criterion | Expected | Status |
|-----------|----------|--------|
| Query extracted correctly | Contains "refund", "damaged", "items" | ✅ |
| Retriever returns documents | 3-5 relevant documents | ✅ |
| Generator produces JSON | Valid JSON with all fields | ✅ |
| Confidence score | > 0.7 | ✅ |
| Sources cited | 2+ sources listed | ✅ |
| Answer accuracy | Matches document content | ✅ |
| Citations present | Source names in final answer | ✅ |

### Validation

```bash
# Test query
curl -X POST https://your-flowise.com/api/v1/agentflows/{FLOW_ID}/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "What is the refund policy for damaged items?"}'

# Expected response structure
{
  "response": "Items damaged during shipping...\n\nSources:\n- refund-policy.txt...",
  "metadata": {
    "confidence": 0.92,
    "sources": ["refund-policy.txt", "customer-support.txt"]
  }
}
```

---

## Test Case 2: No Relevant Documents

### Objective

Verify the workflow gracefully handles queries with no relevant documents in the knowledge base.

### Input

**Question**: "What is your policy on time travel?"

### Expected Flow

1. **Query Analyzer** extracts terms:
   ```
   Input: "What is your policy on time travel?"
   Output: "time travel policy guidelines"
   State Update: state.query = "time travel policy guidelines"
   ```

2. **Retriever** searches (finds no relevant docs):
   ```
   Query: "time travel policy guidelines"
   Retrieved Documents (Top 5):

   [1] faq.txt (Score: 0.12) [Low relevance]
   "Frequently Asked Questions..."

   [2] refund-policy.txt (Score: 0.08)
   "Refund Policy..."

   [3] shipping-policy.txt (Score: 0.05)
   "Shipping Policy..."

   [All scores < 0.3 indicate no relevant documents]

   State Update: state.docs = [low-relevance documents]
   ```

3. **Generator LLM** recognizes insufficient context:
   ```json
   {
     "answer": "I don't have information about a time travel policy in the available knowledge base.",
     "confidence": 0.12,
     "sources_used": []
   }
   ```

4. **Formatter Agent** adds low confidence warning:
   ```
   "I don't have information about a time travel policy in the available knowledge base.

   ⚠️ Note: This answer has low confidence (0.12/1.0). The knowledge base may not contain relevant information for this question."
   ```

5. **Direct Reply** returns formatted response

### Success Criteria

| Criterion | Expected | Status |
|-----------|----------|--------|
| Retriever returns docs | Returns docs (even if irrelevant) | ✅ |
| Low document scores | All scores < 0.3 | ✅ |
| Generator recognizes gap | Confidence < 0.3 | ✅ |
| Answer indicates lack | "I don't have information" | ✅ |
| No fabrication | No invented answer | ✅ |
| Warning added | Low confidence warning present | ✅ |
| Sources empty | sources_used = [] | ✅ |

### Validation

```bash
# Test query
curl -X POST https://your-flowise.com/api/v1/agentflows/{FLOW_ID}/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "What is your policy on time travel?"}'

# Expected response
{
  "response": "I don't have information about...\n\n⚠️ Note: This answer has low confidence...",
  "metadata": {
    "confidence": 0.12,
    "sources": []
  }
}
```

---

## Test Case 3: Multi-Source Answer

### Objective

Verify the workflow synthesizes information from multiple documents and cites all sources.

### Input

**Question**: "What are the warranty and return policies?"

### Expected Flow

1. **Query Analyzer** extracts terms:
   ```
   Output: "warranty return policies coverage terms"
   ```

2. **Retriever** finds documents from multiple sources:
   ```
   Retrieved Documents:

   [1] product-warranty.txt (Score: 0.90)
   "Products come with a 1-year manufacturer's warranty covering defects..."

   [2] refund-policy.txt (Score: 0.88)
   "All products can be returned within 30 days for a full refund..."

   [3] product-warranty.txt (Score: 0.82)
   "Warranty claims require proof of purchase and return of defective item..."

   [4] refund-policy.txt (Score: 0.78)
   "Refund processed within 5-7 business days after item received..."

   [5] customer-support.txt (Score: 0.65)
   "Contact warranty department at warranty@example.com for claims..."
   ```

3. **Generator LLM** synthesizes from multiple sources:
   ```json
   {
     "answer": "Our warranty policy provides a 1-year manufacturer's warranty covering defects in materials and workmanship. Warranty claims require proof of purchase. Separately, our return policy allows all products to be returned within 30 days of purchase for a full refund, processed within 5-7 business days.",
     "confidence": 0.88,
     "sources_used": ["product-warranty.txt", "refund-policy.txt", "customer-support.txt"]
   }
   ```

4. **Formatter Agent** formats with multiple citations:
   ```
   "Our warranty policy provides a 1-year manufacturer's warranty covering defects in materials and workmanship. Warranty claims require proof of purchase. Separately, our return policy allows all products to be returned within 30 days of purchase for a full refund, processed within 5-7 business days.

   Sources:
   - product-warranty.txt (Warranty Coverage and Claims)
   - refund-policy.txt (General Policy and Refund Process)
   - customer-support.txt (Warranty Contact Information)"
   ```

### Success Criteria

| Criterion | Expected | Status |
|-----------|----------|--------|
| Multiple sources retrieved | Docs from 2+ files | ✅ |
| Information synthesized | Coherent combination, not concatenation | ✅ |
| Confidence high | > 0.8 | ✅ |
| Multiple sources cited | 2+ sources in sources_used | ✅ |
| Citations clear | Each source referenced in answer | ✅ |
| No contradictions | Synthesized answer is consistent | ✅ |

---

## Structural Validation

### Workflow Structure Tests

**Test 1: Node Count**
```bash
jq '.nodes | length' 10-rag-pattern.json
# Expected: 6
```

**Test 2: Edge Count**
```bash
jq '.edges | length' 10-rag-pattern.json
# Expected: 5
```

**Test 3: Agent inputParams**
```bash
jq '.nodes[] | select(.data.name == "agentAgentflow") | .data.inputParams | length' 10-rag-pattern.json
# Expected: 8 (both agents)
```

**Test 4: Standard Tools**
```bash
jq '.nodes[] | select(.data.name == "agentAgentflow") | .data.inputs.agentTools | length' 10-rag-pattern.json
# Expected: 2 (currentDateTime, searXNG)
```

**Test 5: agentMessages Validation**
```bash
jq '.nodes[] | select(.data.name == "agentAgentflow") | .data.inputs.agentMessages' 10-rag-pattern.json
# Expected: "" (empty string, not array)
```

### Pattern Compliance

Run comprehensive validator:
```bash
python3 /path/to/validate_workflow.py 10-rag-pattern.json

# Expected output:
# ✅ Pattern #1: Complete Flow
# ✅ Pattern #4: Node Connectivity
# ✅ Pattern #5: Phantom Tools
# ✅ Pattern #6: Tool Structure
# ✅ Pattern #8: InputParams
# ✅ STRUCTURE: Authority Compliance
# ✅ ALL VALIDATIONS PASSED
```

---

## Performance Testing

### Response Time Test

**Objective**: Measure end-to-end latency

**Test Setup**:
```bash
# Start timer
START_TIME=$(date +%s)

# Execute query
curl -X POST https://your-flowise.com/api/v1/agentflows/{FLOW_ID}/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "What is the refund policy?"}' \
  -o response.json

# End timer
END_TIME=$(date +%s)
DURATION=$((END_TIME - START_TIME))
echo "Response time: ${DURATION}s"
```

**Expected Performance**:
| Phase | Expected Time |
|-------|--------------|
| Query Analyzer | 2-3s |
| Retriever | 1-2s |
| Generator LLM | 3-5s |
| Formatter Agent | 2-3s |
| **Total** | **8-13s** |

### Throughput Test

**Objective**: Test concurrent requests

```bash
# Run 10 concurrent requests
for i in {1..10}; do
  curl -X POST https://your-flowise.com/api/v1/agentflows/{FLOW_ID}/chat \
    -H "Content-Type: application/json" \
    -d '{"question": "What is the refund policy?"}' &
done
wait

# Expected: All 10 requests complete successfully
# Expected time: 15-20s (with rate limiting)
```

---

## Edge Cases

### Test 4: Very Long Question

**Input**: 500-word question with multiple sub-questions

**Expected**:
- Query Analyzer extracts key terms (not full question)
- Retriever handles long query without errors
- Generator provides focused answer (not addressing every detail)

**Success**: Workflow completes without timeout or errors

### Test 5: Question in Different Language

**Input**: "Quelle est votre politique de remboursement?" (French)

**Expected**:
- Query Analyzer may translate or extract language-agnostic terms
- Retriever searches English documents
- Generator responds in English (or indicates language mismatch)

**Success**: Graceful handling (no errors), ideally with multi-language support note

### Test 6: Malformed Input

**Input**: Empty string, special characters, SQL injection attempt

**Expected**:
- Query Analyzer handles gracefully
- No errors in workflow execution
- Safe response (no security issues)

**Success**: Workflow completes, returns safe error message

---

## Regression Testing

### After Modifications

**If you modify the workflow**, re-run:
1. Structural validation (node/edge counts)
2. Pattern compliance (validate_workflow.py)
3. All 3 main test cases
4. Performance baseline

### Continuous Testing

**Recommended**:
- Weekly: Run Test Cases 1-3
- Monthly: Full performance testing
- After updates: Regression suite

---

## Test Results Log Template

```markdown
# Test Execution: [Date]

## Environment
- Flowise Version: [version]
- Document Store: [name/type]
- Documents: [count] documents, [chunk count] chunks
- Models: Claude Sonnet 4.5, GPT-4o-mini

## Test Case 1: Basic RAG Query
- Status: [PASS/FAIL]
- Response Time: [X]s
- Confidence: [0.0-1.0]
- Sources Cited: [count]
- Notes: [observations]

## Test Case 2: No Relevant Documents
- Status: [PASS/FAIL]
- Confidence: [0.0-1.0]
- Warning Shown: [YES/NO]
- Notes: [observations]

## Test Case 3: Multi-Source Answer
- Status: [PASS/FAIL]
- Sources Used: [count]
- Synthesis Quality: [rating]
- Notes: [observations]

## Structural Validation
- Validator: [PASS/FAIL]
- Errors: [count]
- Warnings: [count]

## Overall Status
- [✅ ALL TESTS PASSED / ❌ FAILURES DETECTED]
- Issues: [list any issues]
- Next Steps: [actions needed]
```

---

## Troubleshooting Test Failures

### Test Case 1 Fails

**Common Issues**:
- Document Store not configured
- Documents not upserted
- API keys missing

**Debug Steps**:
1. Test Retriever node directly
2. Verify Document Store has chunks
3. Check API keys in Flowise Settings

### Low Confidence on Valid Questions

**Common Issues**:
- Insufficient relevant documents
- Chunk size too large
- Query terms don't match document language

**Debug Steps**:
1. Add more relevant documents
2. Reduce chunk size to 500-1000 tokens
3. Check query terms extracted by Query Analyzer

### Missing Citations

**Common Issues**:
- Retriever outputFormat is "text" (not "textWithMetadata")
- Generator not extracting sources
- Formatter not formatting citations

**Debug Steps**:
1. Set Retriever outputFormat to "textWithMetadata"
2. Verify sources_used in Generator JSON
3. Check Formatter system message

---

## Next Steps

After testing:
1. ✅ Document test results
2. ✅ Fix any issues found
3. ✅ Optimize based on performance metrics
4. ✅ Add more test cases for your domain
5. ✅ Set up continuous testing workflow

---

## Support

**Questions?**
- Review [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md)
- Check [README.md](./README.md) for usage examples
- Run validator: `python3 validate_workflow.py 10-rag-pattern.json`

🤖 **Generated by Context Foundry**
