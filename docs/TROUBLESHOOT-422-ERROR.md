# Troubleshooting 422 Error - Coral Workflow Template

## 🔴 Error: `Unexpected Exception Occurred: Request failed with status code 422`

**Status Code 422** = Unprocessable Entity (validation error)

---

## 🔍 Common Causes & Solutions

### 1. **Invalid Trigger Configuration**
```yaml
❌ WRONG:
triggers:
  - type: github_webhook
    events:
      - pull_request

✅ CORRECT:
triggers:
  - type: github
    events:
      - pull_request
```

**Solution:** Use `type: github` not `type: github_webhook`

---

### 2. **Missing Required Fields**

**Check these fields exist:**
```yaml
✓ name: (workflow name - required)
✓ description: (description - required)
✓ triggers: (at least one trigger - required)
✓ steps or jobs: (at least one step - required)
```

---

### 3. **Invalid Job/Step Definitions**

```yaml
❌ WRONG:
jobs:
  - id: validate
    type: github_workflow

✅ CORRECT:
steps:
  - name: Validate
    id: validate
    type: github_workflow
    settings:
      repository: owner/repo
      workflow: workflow-file.yml
```

**Solution:** Use `steps` not `jobs` and include required `settings`

---

### 4. **Invalid Field Names**

```yaml
❌ WRONG:
github:
  repository: qualcomm-linux/video-config
  workflow_file: .github/workflows/video-topic-update.yml

✅ CORRECT:
settings:
  repository: qualcomm-linux/video-config
  workflow: video-topic-update.yml
```

---

### 5. **Duplicate Workflow Name**

```
Error: Workflow with name "Video Upstream PR" already exists
```

**Solution:** Use a unique name or update the existing workflow

---

### 6. **Invalid Approval Configuration**

```yaml
❌ WRONG:
approval_gates:
  - name: "Manual Approval"
    required_approvals: 1

✅ CORRECT:
approval:
  enabled: true
  required_approvers: 1
  teams:
    - team-name
```

---

## 📋 Which Template to Use?

### **For Coral System Dashboard:**
Use: `coral-video-upstream-pr-simple.yaml` (simplified)

```bash
1. Go to Coral Dashboard
2. Click "New Workflow"
3. Upload: coral-video-upstream-pr-simple.yaml
4. Click "Create"
```

### **For REST API:**
Use: `coral-video-upstream-pr-api.json` (structured)

```bash
curl -X POST https://qswat.qualcomm.com/coral/api/workflows \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d @coral-video-upstream-pr-simple-api.json
```

### **For Manual Deployment:**
Use: `coral-video-upstream-pr-template.yaml` (complete)

---

## 🛠️ Quick Fixes

### Fix 1: Validate YAML Syntax
```bash
# Check YAML is valid
python3 -m yaml /tmp/coral-video-upstream-pr-simple.yaml

# Or use online validator: https://www.yamllint.com/
```

### Fix 2: Simplify the Template
- Start with minimal template
- Add features one at a time
- Test after each addition

### Fix 3: Check Required Fields
```yaml
✓ name: required
✓ description: required
✓ triggers: required (at least 1)
✓ steps: required (at least 1 for dashboard upload)
```

### Fix 4: Use Correct Field Names

**Common Mistakes:**
```yaml
❌ github_workflow_repository → ✅ repository
❌ workflow_file → ✅ workflow
❌ event_type → ✅ event
❌ client_payload → ✅ payload
❌ jobs → ✅ steps
❌ approval_gates → ✅ approval
```

---

## 📝 Step-by-Step Upload to Coral

### Method 1: Dashboard Upload (Recommended)

```
1. Login to: https://qswat.qualcomm.com/coral
2. Click: "New Workflow" or "Import Workflow"
3. Choose: "Upload YAML file"
4. Select: coral-video-upstream-pr-simple.yaml
5. Click: "Validate" (checks for errors)
6. If validation passes → Click "Create"
7. If validation fails → Review error message
```

### Method 2: Paste Template

```
1. Login to Coral Dashboard
2. Click: "New Workflow"
3. Choose: "Paste YAML"
4. Paste content of: coral-video-upstream-pr-simple.yaml
5. Click: "Validate"
6. Review any errors
7. Click: "Create"
```

### Method 3: REST API

```bash
# Using simple YAML version first
curl -X POST https://qswat.qualcomm.com/coral/api/workflows/import \
  -H "Authorization: Bearer <CORAL_TOKEN>" \
  -H "Content-Type: application/yaml" \
  --data-binary @coral-video-upstream-pr-simple.yaml
```

---

## 🔧 Debugging 422 Errors

### Step 1: Check Error Details
```
When you see 422 error, check the error message box for:
- "field X is invalid"
- "Missing required field: Y"
- "Duplicate workflow name"
- "Invalid trigger type"
```

### Step 2: Validate Local File First
```bash
# YAML validation
python3 -c "import yaml; yaml.safe_load(open('coral-video-upstream-pr-simple.yaml'))"

# JSON validation
python3 -m json.tool coral-video-upstream-pr-simple-api.json > /dev/null
```

### Step 3: Start Minimal
```yaml
# Minimal valid template
name: Test Workflow
description: Test
enabled: true

triggers:
  - type: github

steps:
  - name: Test Step
    id: test
    type: github_workflow
    settings:
      repository: qualcomm-linux/video-config
      workflow: video-topic-update.yml
```

### Step 4: Add Features Incrementally
1. Test with minimal template
2. Add approval section
3. Add notifications
4. Add complex logic

---

## ✅ Validation Checklist

Before uploading, verify:

```
□ Workflow has unique name
□ Description is provided
□ At least one trigger configured
□ Trigger type is valid (github, webhook, etc.)
□ At least one step defined
□ Step has: name, id, type, settings
□ All field names are correct
□ No trailing commas in YAML
□ Indentation is consistent (2 spaces)
□ All variables are properly referenced
□ No duplicate field names
```

---

## 🆘 If Still Getting 422

### Try These:

1. **Use the simplified template:**
   ```bash
   Upload: coral-video-upstream-pr-simple.yaml
   ```

2. **Contact Coral Support:**
   - Email: coral-support@qualcomm.com
   - Slack: #coral-support
   - Include: Error message, template file, screenshots

3. **Check Coral Version:**
   - Different Coral versions may have different schema
   - Ask: "What version of Coral are we using?"

4. **Review Coral Documentation:**
   - Ask for Coral template documentation
   - Look for required fields for your version

---

## 📚 Reference

**Files:**
- Simple YAML: `coral-video-upstream-pr-simple.yaml`
- Complete YAML: `coral-video-upstream-pr-template.yaml`
- API JSON: `coral-video-upstream-pr-api.json`

**Status Codes:**
- 200: Success
- 400: Bad request (client error)
- 422: Unprocessable entity (validation error) ← You are here
- 500: Server error

---

## 💡 Next Steps

1. **Try the simplified template first:**
   ```bash
   coral-video-upstream-pr-simple.yaml
   ```

2. **If that fails, check error message for specific field**

3. **Post error message in this format:**
   ```
   Error: [exact error message]
   File: [which template]
   Field: [which field if mentioned]
   ```

4. **We can fix and try again**

---

**Last Updated:** 2026-12-22
**Version:** 1.0
