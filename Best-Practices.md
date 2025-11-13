# Best Practices

Optimize your Smart Issue Analyzer implementation with these proven practices.

## Configuration Best Practices

### 1. Token Limits

**Recommended settings:**
```javascript
// Duplicate Detection: 250 tokens
// - Needs space for comparison logic
// - Returns simple yes/no + issue number

// Classification: 200 tokens  
// - Structured output (labels, priority, size, type)
// - Concise responses

// Context Analysis: 300 tokens
// - More complex analysis
// - Multiple data points (sentiment, dependencies, etc.)

// Translation: 400 tokens
// - Needs space for longer descriptions
// - Maintains formatting
```

**When to increase:**
- Long issue descriptions (>1000 words) → +100 tokens
- Complex technical issues → +50 tokens per analysis
- Multiple languages → +200 tokens for translation

### 2. Temperature Setting

**Current: 0.3** (Recommended)

```javascript
temperature: 0.3  // Balanced consistency and creativity
```

**Alternatives:**
- **0.0-0.2:** Maximum consistency, may be too rigid
- **0.3-0.5:** Good balance (recommended)
- **0.6-1.0:** More creative, less predictable (not recommended for classification)

### 3. Model Selection

**Current: gpt-4o-mini**

**Why this model?**
- Fast responses (1-2s per call)
- Cost-effective
- Sufficient for classification tasks
- Good JSON adherence

**When to upgrade to gpt-4o:**
- Complex technical analysis needed
- Multi-language support beyond Spanish
- Advanced reasoning required
- Better handling of edge cases

---

## Prompt Engineering Best Practices

### 1. System Prompts

**Best practice: Be specific about output format**

Good:
```javascript
systemPrompt: `You are a GitHub issue classifier. 
Return ONLY valid JSON with this exact structure:
{
  "labels": ["bug", "performance"],
  "priority": "P1",
  "size": "M",
  "type": "bug"
}
Do not include explanations or markdown.`
```

Avoid:
```javascript
systemPrompt: `Classify this issue.` // Too vague
```

### 2. User Prompts

**Best practice: Include full context**

Good:
```javascript
userPrompt: `Issue Title: ${title}
Issue Body: ${body}

Existing Issues:
${issuesList}

Analyze for duplicates.`
```

Avoid:
```javascript
userPrompt: `${title}` // Missing context
```

### 3. JSON Parsing

**Best practice: Use regex for resilience**

```javascript
// Handles markdown code blocks
const jsonMatch = llmResponse.match(/\{[\s\S]*\}/);
const result = jsonMatch ? JSON.parse(jsonMatch[0]) : fallback;
```

**Always provide fallback:**
```javascript
catch (error) {
  console.error('Parse failed:', error);
  result = { labels: [], priority: 'P2', size: 'M', type: 'task' };
}
```

---

## Label Strategy

### 1. Create Labels in Advance

**Before enabling workflow:**
```bash
# Use GitHub CLI or UI to create:
bug, enhancement, documentation, security, performance, ui/ux
priority-p0, priority-p1, priority-p2, priority-p3
size-xs, size-s, size-m, size-l, size-xl
feature, task, question, epic
needs-attention, duplicate
```

### 2. Label Colors

**Recommended color scheme:**
```
Topic Labels:
- bug: #d73a4a (red)
- enhancement: #a2eeef (blue)
- documentation: #0075ca (dark blue)
- security: #ff0000 (bright red)
- performance: #fbca04 (yellow)
- ui/ux: #d4c5f9 (purple)

Priority Labels:
- priority-p0: #b60205 (dark red)
- priority-p1: #d93f0b (orange-red)
- priority-p2: #fbca04 (yellow)
- priority-p3: #0e8a16 (green)

Size Labels:
- size-xs: #c2e0c6 (light green)
- size-s: #7fdbca (teal)
- size-m: #fef2c0 (light yellow)
- size-l: #f9d0c4 (light orange)
- size-xl: #d73a4a (red)
```

### 3. Label Hierarchy

**Apply in this order:**
1. Topic labels (1-3 labels)
2. Priority (exactly 1)
3. Size (exactly 1)
4. Type (exactly 1)
5. Sentiment flags (0-1)

---

## Team Integration

### 1. Assignment Strategy

**Configure team mapping:**
```javascript
// In workflow, enhance assignment logic:
const teamMap = {
  'bug': '@backend-team',
  'ui/ux': '@frontend-team',
  'security': '@security-team',
  'documentation': '@tech-writers',
  'performance': '@devops-team'
};

const assignee = labels
  .map(label => teamMap[label])
  .find(team => team);
```

### 2. Notification Setup

**Recommended: Create team mentions**
```javascript
// Post comment mentioning relevant team
if (assignmentSuggestion) {
  commentBody += `\n\n${assignmentSuggestion} - please triage this issue.`;
}
```

### 3. Escalation Rules

**Auto-escalate critical issues:**
```javascript
if (priority === 'P0' || labels.includes('security')) {
  await github.rest.issues.addLabels({
    labels: ['urgent', 'needs-immediate-attention']
  });
  
  // Optional: Create Slack/Teams notification
}
```

---

## Performance Optimization

### 1. Parallel Processing

**Already implemented:** 4 concurrent calls

**Monitor performance:**
```javascript
console.log(`Analysis 1 completed: ${Date.now() - start1}ms`);
console.log(`Analysis 2 completed: ${Date.now() - start2}ms`);
// etc.
```

**When to serialize:**
- Rate limiting issues → Stagger calls with delays
- Dependency between analyses → Use sequential calls

### 2. Caching Strategy

**Consider caching for:**
```javascript
// Cache frequently referenced issues
const issueCache = new Map();

if (!issueCache.has(issueNumber)) {
  const issue = await github.rest.issues.get({...});
  issueCache.set(issueNumber, issue);
}
```

**TTL: 5-10 minutes** for active repositories

### 3. Rate Limit Handling

**Implement exponential backoff:**
```javascript
async function callWithRetry(fn, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (error.status === 429 && i < maxRetries - 1) {
        await new Promise(r => setTimeout(r, 2 ** i * 1000));
        continue;
      }
      throw error;
    }
  }
}
```

---

## Issue Template Integration

### 1. Add Structured Templates

**Create `.github/ISSUE_TEMPLATE/bug_report.yml`:**
```yaml
name: Bug Report
description: Report a bug
body:
  - type: input
    id: title
    attributes:
      label: Bug Title
      
  - type: textarea
    id: description
    attributes:
      label: Description
      
  - type: dropdown
    id: severity
    attributes:
      label: Severity
      options:
        - Critical (P0)
        - High (P1)
        - Medium (P2)
        - Low (P3)
```

**Benefit:** LLM has more structured data for better classification

### 2. Required Fields

**Enforce minimum information:**
```yaml
  - type: textarea
    id: steps
    attributes:
      label: Steps to Reproduce
    validations:
      required: true
```

---

## Monitoring and Metrics

### 1. Track Key Metrics

**Add to workflow:**
```javascript
// Log success metrics
const metrics = {
  totalIssues: allIssues.length,
  analysisTime: duration,
  labelsApplied: labels.length,
  duplicateDetected: dupResult.isDuplicate,
  sentimentFlag: contextAnalysis.sentiment === 'negative'
};

console.log('METRICS:', JSON.stringify(metrics));
```

### 2. Regular Review

**Weekly review checklist:**
- [ ] Check workflow success rate
- [ ] Review false positive duplicates
- [ ] Validate label accuracy
- [ ] Monitor analysis times
- [ ] Check token usage

### 3. Continuous Improvement

**Iterate on prompts:**
```javascript
// Version prompts for A/B testing
const promptVersion = 'v2.1';
console.log(`Using prompt version: ${promptVersion}`);

// Track which version performs better
```

---

## Error Handling Best Practices

### 1. Graceful Degradation

**Never fail the entire workflow:**
```javascript
try {
  await github.rest.issues.addLabels({...});
} catch (error) {
  console.error('Label application failed, continuing...', error);
  // Workflow continues
}
```

### 2. Detailed Logging

**Log at multiple levels:**
```javascript
console.log('INFO: Starting duplicate analysis');
console.log('DEBUG: Issue context:', { title, body });
console.error('ERROR: LLM call failed:', error.message);
```

### 3. Fallback Responses

**Always have defaults:**
```javascript
const fallbackClassification = {
  labels: ['triage-needed'],
  priority: 'P2',
  size: 'M',
  type: 'task'
};
```

---

## Security Best Practices

### 1. Token Management

**Do:**
- ✅ Use repository secrets
- ✅ Minimum required permissions
- ✅ Rotate tokens regularly
- ✅ Use fine-grained tokens

**Don't:**
- ❌ Commit tokens to repo
- ❌ Share tokens across workflows
- ❌ Grant unnecessary permissions

### 2. Input Sanitization

**Sanitize user input:**
```javascript
const sanitized = issueBody
  .replace(/[<>]/g, '') // Remove potential HTML
  .substring(0, 5000);  // Limit length
```

### 3. API Security

**Validate responses:**
```javascript
if (!response.ok) {
  throw new Error(`API error: ${response.status}`);
}

const data = await response.json();
if (!data.choices?.[0]?.message?.content) {
  throw new Error('Invalid response structure');
}
```

---

## Common Pitfalls to Avoid

### 1. Over-Classification
**Problem:** Too many labels make issues hard to filter  
**Solution:** Limit to 3-5 labels per issue

### 2. Ignoring Edge Cases
**Problem:** Workflow fails on empty issues  
**Solution:** Add validation

```javascript
if (!title || title.length < 3) {
  console.log('Issue title too short, skipping analysis');
  return;
}
```

### 3. Not Testing Changes
**Problem:** Broken workflows affect all new issues  
**Solution:** Use a test repository first

### 4. Hardcoded Values
**Problem:** Difficult to maintain and customize  
**Solution:** Use workflow inputs or config files

---

## Next Steps

- [[Troubleshooting]] - Fix common issues
- [[Customization Guide]] - Adapt to your needs
- [[FAQ]] - Frequently asked questions
