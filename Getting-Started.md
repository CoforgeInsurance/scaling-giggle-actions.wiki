# Getting Started with Smart Issue Analyzer

Get your intelligent issue analysis up and running in 5 minutes!

## Prerequisites

- GitHub repository with Issues enabled
- GitHub Actions enabled
- Access to GitHub Models (requires GitHub token with Models scope)

## Quick Setup

### Step 1: Add the Workflow File

1. In your repository, create .github/workflows/smart-issue-analyzer.yml
2. Copy the workflow from [scaling-giggle-actions repository](https://github.com/CoforgeInsurance/scaling-giggle-actions/blob/main/.github/workflows/smart-issue-analyzer.yml)

### Step 2: Create GitHub Personal Access Token

1. Go to **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens**
2. Click **Generate new token**
3. Set permissions:
   - **Account permissions** → **Models**: Read-only
4. Generate and copy the token

### Step 3: Add Token as Secret

1. Go to your repository **Settings** → **Secrets and variables** → **Actions**
2. Click **New repository secret**
3. Name: `MODELS_PAT`
4. Value: Paste your token
5. Click **Add secret**

### Step 4: Test It!

Create a new issue and watch the workflow run! Within 3-5 seconds, you'll see:
- Auto-applied labels
- Priority assignment
- Comprehensive analysis comment
- Spanish translation

## What Happens Next?

When you create an issue, the workflow automatically:

1. ✅ Fetches all existing issues for context
2. ✅ Runs 4 parallel LLM analyses
3. ✅ Applies labels (bug, feature, priority, size, type)
4. ✅ Suggests team member assignment
5. ✅ Posts comprehensive analysis comment
6. ✅ Closes duplicates (if found)

## Example Output

\\\markdown
🤖 Comprehensive Auto-Analysis

### 📊 Triage Information
- Priority: 🔴 P0
- Size Estimate: L
- Type: bug

### 👤 Assignment Suggestion
Recommended: @backend-team

### 🔗 Related Issues
#42, #38

### ⚠️ Missing Information
Please provide:
- error logs
- repro steps

### 🌐 Spanish Translation
**Título:** Error crítico en inicio de sesión
**Descripción:** Los usuarios no pueden...
\\\

## Next Steps

- [[Configuration]] - Customize the workflow
- [[Features Overview]] - See all capabilities
- [[Best Practices]] - Tips for optimal usage

## Troubleshooting

**Workflow not running?**
- Check that Actions are enabled
- Verify MODELS_PAT secret is set correctly

**Analysis failing?**
- Check Actions logs for detailed error messages
- Verify token has Models permission

Need help? See [[Troubleshooting]] or [[FAQ]].
