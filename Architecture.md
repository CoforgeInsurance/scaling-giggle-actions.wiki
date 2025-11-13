# Architecture

Deep dive into the technical architecture of Smart Issue Analyzer.

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    GitHub Issue Created                      │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│               GitHub Actions Workflow Triggered              │
│                  (issues.opened event)                       │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│             actions/github-script@v6 Container               │
│                    (Node.js 20 runtime)                      │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
         ┌─────────────┴──────────────┐
         │  Fetch Issue Context        │
         │  - New issue details        │
         │  - All existing issues      │
         │  - Repository metadata      │
         └─────────────┬───────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│              4 Parallel LLM API Calls                        │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Duplicate   │  │Classification│  │   Context    │      │
│  │  Detection   │  │   Analysis   │  │   Analysis   │      │
│  │  (250 tok)   │  │  (200 tok)   │  │  (300 tok)   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                              │
│                    ┌──────────────┐                         │
│                    │  Translation │                         │
│                    │  (400 tok)   │                         │
│                    └──────────────┘                         │
│                                                              │
│         All via GitHub Models API (gpt-4o-mini)             │
│         Endpoint: models.inference.ai.azure.com             │
└─────────────────────────────────────────────────────────────┘
                       ↓
         ┌─────────────┴──────────────┐
         │   Response Processing       │
         │   - JSON extraction (regex) │
         │   - Error handling          │
         │   - Fallback values         │
         └─────────────┬───────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│                GitHub REST API Operations                    │
│  - Apply labels (addLabels)                                 │
│  - Post analysis comment (createComment)                    │
│  - Close duplicates (update)                                │
└─────────────────────────────────────────────────────────────┘
```

## Component Architecture

### 1. Workflow Trigger

**File:** `.github/workflows/smart-issue-analyzer.yml`

**Trigger configuration:**
```yaml
on:
  issues:
    types: [opened]
```

**Permissions:**
```yaml
permissions:
  issues: write
```

**Key design decisions:**
- Single trigger event (opened) - simple, predictable
- Minimal permissions (issues write only) - security best practice
- No manual triggers - fully automated

---

### 2. Execution Environment

**Platform:** GitHub Actions (Ubuntu latest runner)  
**Runtime:** Node.js 20 (via actions/github-script@v6)  
**Secrets:** MODELS_PAT (GitHub token for Models API)

**Why github-script?**
- Built-in Octokit client (GitHub REST API)
- Direct JavaScript execution
- Access to workflow context
- No need for separate action repository

---

### 3. LLM Integration Layer

**API Endpoint:** `https://models.inference.ai.azure.com/chat/completions`  
**Model:** `gpt-4o-mini`  
**Authentication:** Bearer token (MODELS_PAT secret)

**Helper Function:**
```javascript
async function callLLM(systemPrompt, userPrompt, maxTokens) {
  const response = await fetch(apiUrl, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${apiKey}`
    },
    body: JSON.stringify({
      messages: [
        { role: 'system', content: systemPrompt },
        { role: 'user', content: userPrompt }
      ],
      model: 'gpt-4o-mini',
      temperature: 0.3,
      max_tokens: maxTokens
    })
  });
  
  const data = await response.json();
  return data.choices[0].message.content;
}
```

**Key parameters:**
- **Temperature 0.3** - Consistent, predictable outputs
- **Max tokens** - Varies by analysis type (200-400)
- **System prompts** - Define role and output format
- **User prompts** - Include full issue context

---

### 4. Parallel Processing Architecture

**Pattern:** Promise.all with 4 concurrent LLM calls

```javascript
const [dup, classify, contextAnalysis, translation] = await Promise.all([
  // Call 1: Duplicate Detection (250 tokens)
  callLLM(dupSystemPrompt, dupUserPrompt, 250),
  
  // Call 2: Classification (200 tokens)
  callLLM(classifySystemPrompt, classifyUserPrompt, 200),
  
  // Call 3: Context Analysis (300 tokens)
  callLLM(contextSystemPrompt, contextUserPrompt, 300),
  
  // Call 4: Spanish Translation (400 tokens)
  callLLM(transSystemPrompt, transUserPrompt, 400)
]);
```

**Performance benefits:**
- 3x faster than sequential calls
- Total time: ~3-5 seconds (vs 12-15 sequential)
- Independent analyses - no data dependencies
- Fail-safe: Each call has independent error handling

---

### 5. Response Parsing Strategy

**Challenge:** LLM may wrap JSON in markdown code blocks

**Solution:** Regex extraction
```javascript
const jsonMatch = llmResponse.match(/\{[\s\S]*\}/);
const parsed = jsonMatch ? JSON.parse(jsonMatch[0]) : fallbackJSON;
```

**Patterns handled:**
```
✓ {"key": "value"}
✓ ```json\n{"key": "value"}\n```
✓ Some text\n{"key": "value"}\nMore text
```

**Fallback mechanism:**
```javascript
catch (error) {
  console.error('Parse error:', error);
  dupResult = { isDuplicate: false, duplicateOf: null };
}
```

---

### 6. Label Management System

**Label types applied:**
- **Topic labels:** bug, enhancement, documentation, security, performance, ui/ux
- **Priority labels:** priority-p0, priority-p1, priority-p2, priority-p3
- **Size labels:** size-xs, size-s, size-m, size-l, size-xl
- **Type labels:** feature, task, question, epic
- **Sentiment flags:** needs-attention

**Label building logic:**
```javascript
const labels = [];

// Topic labels (from classification)
if (classifyResult.labels?.length) {
  labels.push(...classifyResult.labels);
}

// Priority label
if (classifyResult.priority) {
  labels.push(`priority-${classifyResult.priority.toLowerCase()}`);
}

// Size label
if (classifyResult.size) {
  labels.push(`size-${classifyResult.size.toLowerCase()}`);
}

// Type label
if (classifyResult.type) {
  labels.push(classifyResult.type);
}

// Sentiment flag
if (contextAnalysis.sentiment === 'negative') {
  labels.push('needs-attention');
}
```

---

### 7. Error Handling Strategy

**Three-tier approach:**

**Tier 1: LLM call failure**
```javascript
try {
  const response = await fetch(apiUrl, {...});
  if (!response.ok) throw new Error(`API error: ${response.status}`);
} catch (error) {
  console.error('LLM call failed:', error);
  return JSON.stringify(fallbackResponse);
}
```

**Tier 2: JSON parsing failure**
```javascript
try {
  const parsed = JSON.parse(jsonMatch[0]);
} catch (error) {
  console.error('JSON parse failed:', error);
  parsed = { /* safe defaults */ };
}
```

**Tier 3: GitHub API failure**
```javascript
try {
  await github.rest.issues.addLabels({...});
} catch (error) {
  console.error('Label application failed:', error);
  // Continue with other operations
}
```

**Design principle:** Graceful degradation - partial failure doesn't block entire workflow

---

### 8. Performance Monitoring

**Built-in timing:**
```javascript
const startTime = Date.now();

// ... workflow execution ...

const endTime = Date.now();
const duration = ((endTime - startTime) / 1000).toFixed(2);
console.log(`Total execution time: ${duration}s`);
```

**Logged metrics:**
- Individual LLM call latencies
- Total workflow duration
- Parse success/failure rates
- Label application counts

---

## Data Flow Diagram

```
Issue Created
     │
     ├─→ Extract: title, body, number, author
     │
     ├─→ Fetch: All existing issues (context)
     │
     ├─→ Build: 4 specialized prompts
     │
     ├─→ Call: 4 parallel LLM requests
     │         │
     │         ├─→ Duplicate? → Close if yes
     │         ├─→ Labels → Apply to issue
     │         ├─→ Context → Include in comment
     │         └─→ Translation → Include in comment
     │
     └─→ Post: Comprehensive analysis comment
```

## Technology Stack

| Component | Technology | Version |
|-----------|------------|---------|
| CI/CD Platform | GitHub Actions | Latest |
| Runtime | Node.js | 20 |
| Action Library | actions/github-script | v6 |
| LLM API | GitHub Models | gpt-4o-mini |
| API Client | Octokit (REST) | Built-in |
| Language | JavaScript | ES2020+ |

## Security Considerations

- **Token scope:** MODELS_PAT limited to Models API read
- **Secrets:** Stored in GitHub Secrets, never logged
- **Permissions:** Workflow has minimal issues:write only
- **API limits:** GitHub Models rate limiting applies
- **Input validation:** Issue content sanitized in prompts

## Scalability

**Current capacity:**
- **Issues/hour:** 100+ (limited by GitHub Actions concurrency)
- **Response time:** 3-5 seconds average
- **Token usage:** ~1150 tokens per issue (250+200+300+400)
- **Cost:** Free tier via GitHub Models

**Scaling considerations:**
- Increase max_tokens if analysis insufficient
- Add retry logic for rate limiting
- Consider caching for frequently referenced issues
- Monitor workflow execution quota

## Next Steps

- [[Performance Tuning]] - Optimization techniques
- [[Customization Guide]] - Adapt to your workflow
- [[API Reference]] - Complete function reference
