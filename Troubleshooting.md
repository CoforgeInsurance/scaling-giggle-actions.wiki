# Troubleshooting

Common issues and solutions for Smart Issue Analyzer.

## Workflow Not Running

### Symptom
New issues created but no workflow runs appear in Actions tab.

### Possible Causes & Solutions

#### 1. Actions Disabled
**Check:** Settings → Actions → General  
**Solution:** Enable "Allow all actions and reusable workflows"

#### 2. Workflow File Location
**Check:** File must be at `.github/workflows/smart-issue-analyzer.yml`  
**Solution:** Verify path exactly matches (case-sensitive on Linux runners)

#### 3. Workflow Syntax Error
**Check:** Actions tab for parsing errors  
**Solution:** Validate YAML syntax
```bash
# Use yamllint or GitHub Actions validator
yamllint .github/workflows/smart-issue-analyzer.yml
```

#### 4. Branch Issue
**Check:** Workflow only runs if file is on default branch  
**Solution:** Merge workflow file to main/master branch

---

## Workflow Fails Immediately

### Symptom
Workflow runs but fails within seconds with authentication error.

### Possible Causes & Solutions

#### 1. Missing MODELS_PAT Secret
**Error message:** `"Authorization header is missing or invalid"`

**Solution:**
1. Go to Settings → Secrets and variables → Actions
2. Click "New repository secret"
3. Name: `MODELS_PAT`
4. Value: Your GitHub token with Models permission
5. Save

**Verify token:**
```bash
# Test token manually
curl -H "Authorization: Bearer YOUR_TOKEN" \
  https://models.inference.ai.azure.com/chat/completions
```

#### 2. Token Lacks Permissions
**Error message:** `"Insufficient permissions"`

**Solution:** Regenerate token with correct scopes:
- Go to Settings → Developer settings → Personal access tokens
- Create fine-grained token
- Permissions: Account permissions → Models (Read-only)

#### 3. Token Expired
**Solution:** Tokens expire - check expiration date and regenerate

---

## LLM API Call Failures

### Symptom
Workflow runs but analysis returns default values or errors.

### Possible Causes & Solutions

#### 1. Rate Limiting
**Error message:** `"Rate limit exceeded"`

**Solution:**
```javascript
// Add retry logic
async function callWithRetry(fn, retries = 3) {
  for (let i = 0; i < retries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (error.status === 429 && i < retries - 1) {
        await new Promise(r => setTimeout(r, 2000 * (i + 1)));
        continue;
      }
      throw error;
    }
  }
}
```

#### 2. Network Timeout
**Error message:** `"Request timeout"`

**Solution:** Increase timeout in fetch call:
```javascript
const controller = new AbortController();
const timeout = setTimeout(() => controller.abort(), 30000); // 30s

const response = await fetch(apiUrl, {
  signal: controller.signal,
  // ... other options
});

clearTimeout(timeout);
```

#### 3. Invalid Response
**Error message:** `"Unexpected token in JSON"`

**Check logs for raw response:**
```javascript
console.log('Raw LLM response:', llmResponse);
```

**Solution:** Improve regex parsing
```javascript
// More robust extraction
const jsonMatch = llmResponse.match(/\{[\s\S]*\}/);
if (!jsonMatch) {
  console.error('No JSON found in response');
  return fallbackValue;
}
```

---

## Incorrect Classification

### Symptom
Issues consistently mislabeled or wrong priority assigned.

### Possible Causes & Solutions

#### 1. Insufficient Context
**Problem:** Not enough information in issue description

**Solution:** Update issue templates to require more details
```yaml
# .github/ISSUE_TEMPLATE/bug_report.yml
- type: textarea
  id: description
  attributes:
    label: Detailed Description
    description: Include as much detail as possible
  validations:
    required: true
```

#### 2. Prompt Needs Tuning
**Problem:** LLM doesn't understand your label categories

**Solution:** Add examples to system prompt
```javascript
systemPrompt: `Classify issues using these labels:
- bug: Defects, errors, crashes (e.g., "App crashes on login")
- enhancement: New features (e.g., "Add dark mode")
- performance: Slow operations (e.g., "Page loads in 10 seconds")

Return JSON: {"labels": ["bug"], "priority": "P1", ...}`
```

#### 3. Model Hallucination
**Problem:** LLM returns invalid label names

**Solution:** Add validation
```javascript
const validLabels = ['bug', 'enhancement', 'documentation', 'security'];
const filteredLabels = classifyResult.labels.filter(l => validLabels.includes(l));
```

---

## Duplicate Detection Issues

### Symptom
False positives (unrelated issues marked duplicate) or false negatives (duplicates not detected).

### False Positives

**Solution:** Increase similarity threshold
```javascript
systemPrompt: `Compare this issue to existing issues.
Only mark as duplicate if:
1. Core problem is EXACTLY the same
2. Not just similar symptoms
3. Same root cause

Be conservative - when in doubt, mark as NOT duplicate.`
```

### False Negatives

**Solution:** Improve context
```javascript
// Include more issue details
const issueContext = allIssues.map(issue => ({
  number: issue.number,
  title: issue.title,
  body: issue.body?.substring(0, 500), // More context
  labels: issue.labels.map(l => l.name)
}));
```

---

## Label Application Fails

### Symptom
Analysis completes but labels not applied to issue.

### Possible Causes & Solutions

#### 1. Labels Don't Exist
**Error message:** `"Label does not exist"`

**Solution:** Create labels first
```bash
# Using GitHub CLI
gh label create "priority-p0" --color "b60205"
gh label create "size-m" --color "fef2c0"
# etc.
```

**Or use UI:** Issues → Labels → New label

#### 2. Permissions Issue
**Error message:** `"Resource not accessible by integration"`

**Solution:** Check workflow permissions
```yaml
permissions:
  issues: write  # Required for label application
```

#### 3. Label Name Mismatch
**Problem:** Workflow tries to apply "Priority-P0" but label is "priority-p0"

**Solution:** Ensure case consistency
```javascript
const normalizedLabel = label.toLowerCase();
```

---

## Performance Issues

### Symptom
Workflow takes >10 seconds to complete.

### Possible Causes & Solutions

#### 1. Too Many Existing Issues
**Problem:** Fetching 1000+ issues for context

**Solution:** Limit context
```javascript
const recentIssues = allIssues
  .slice(0, 100)  // Only last 100 issues
  .map(issue => ({
    number: issue.number,
    title: issue.title,
    body: issue.body?.substring(0, 200) // Truncate
  }));
```

#### 2. Sequential LLM Calls
**Problem:** Not using parallel processing

**Solution:** Already implemented - verify Promise.all usage
```javascript
const [dup, classify, context, translation] = await Promise.all([...]);
```

#### 3. Large Token Counts
**Problem:** Waiting for 1000+ token responses

**Solution:** Reduce max_tokens
```javascript
// Current: 250, 200, 300, 400
// Try: 200, 150, 250, 300
```

---

## Spanish Translation Issues

### Symptom
Translation missing or garbled.

### Possible Causes & Solutions

#### 1. Empty Issue Body
**Problem:** Nothing to translate

**Solution:** Add validation
```javascript
if (!body || body.length < 10) {
  translation = { title: 'N/A', description: 'Sin descripción' };
}
```

#### 2. Special Characters
**Problem:** Encoding issues with accents

**Solution:** Ensure UTF-8 encoding
```javascript
const translationPrompt = `Translate to Spanish (use proper UTF-8):
Title: ${title}
Description: ${body}`;
```

#### 3. Translation Timeout
**Problem:** Long text takes too long

**Solution:** Truncate before translation
```javascript
const truncated = body.substring(0, 2000);
```

---

## JSON Parsing Failures

### Symptom
Error: "Unexpected token" or "Cannot read property of undefined"

### Possible Causes & Solutions

#### 1. LLM Returns Markdown
**Problem:** Response wrapped in ```json ... ```

**Solution:** Already handled by regex, but verify:
```javascript
const jsonMatch = llmResponse.match(/\{[\s\S]*\}/);
if (!jsonMatch) {
  console.error('No JSON found:', llmResponse);
  return fallback;
}
```

#### 2. Incomplete JSON
**Problem:** Response cut off mid-JSON

**Solution:** Increase max_tokens
```javascript
max_tokens: 250 // Try 300 if seeing truncation
```

#### 3. Invalid JSON Structure
**Problem:** LLM returns `{labels: [bug]}` instead of `{"labels": ["bug"]}`

**Solution:** Emphasize in system prompt
```javascript
systemPrompt: `Return ONLY valid JSON with double quotes.
Example: {"labels": ["bug"], "priority": "P1"}
NOT: {labels: [bug], priority: P1}`
```

---

## Debugging Tips

### 1. Enable Verbose Logging

**Add throughout workflow:**
```javascript
console.log('Step 1: Fetching issues');
console.log('Fetched issues:', allIssues.length);

console.log('Step 2: Calling LLM for duplicate detection');
console.log('Duplicate prompt:', dupUserPrompt);

console.log('Step 3: LLM response received');
console.log('Raw response:', dup.substring(0, 200));
```

### 2. Test in Isolation

**Create minimal test workflow:**
```yaml
name: Test LLM Call
on: workflow_dispatch
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/github-script@v6
        with:
          script: |
            // Test single LLM call
            const response = await fetch('https://models.inference.ai.azure.com/chat/completions', {
              // ... single call test
            });
            console.log(await response.json());
```

### 3. Use Test Issues

**Create controlled test cases:**
```
Issue #1: "Test bug" (body: simple bug report)
Issue #2: "Test duplicate" (body: same as #1)
Issue #3: "Test enhancement" (body: feature request)
```

Verify each is classified correctly.

---

## Getting Help

### 1. Check Workflow Logs
Actions → [workflow run] → View job details

### 2. Review Recent Changes
Check if workflow was recently modified

### 3. Check GitHub Status
https://www.githubstatus.com/

### 4. Common Error Codes

| Code | Meaning | Solution |
|------|---------|----------|
| 401 | Unauthorized | Check MODELS_PAT secret |
| 403 | Forbidden | Verify token permissions |
| 404 | Not Found | Check API endpoint URL |
| 422 | Validation Error | Check request body format |
| 429 | Rate Limited | Add retry logic with backoff |
| 500 | Server Error | Retry request |

---

## Still Having Issues?

1. **Search existing issues** in this repository
2. **Create new issue** with:
   - Workflow run link
   - Error message (full stack trace)
   - Issue that triggered the problem
   - Expected vs actual behavior
3. **Include logs** from Actions tab

---

## Next Steps

- [[FAQ]] - Frequently asked questions
- [[Best Practices]] - Prevent common issues
- [[Examples]] - See working configurations
