# Coral Workflow Implementation Guide
## Video Upstream PR - Merge & Validate

**Created:** 2026-12-22  
**Version:** 1.0  
**Repository:** https://github.qualcomm.com/manigurr

---

## 📋 Overview

This document provides a complete implementation guide for the **Coral Workflow** that automates the validation and merge of PRs from the `kernel-topics` repository's `tech/mm/video` branch into the `video-config` repository.

### Workflow Architecture

```
┌─────────────────────────────────────────────────────────┐
│  kernel-topics / tech/mm/video (PR)                     │
└──────────────┬──────────────────────────────────────────┘
               │ Webhook Trigger
               ▼
┌─────────────────────────────────────────────────────────┐
│  Coral Workflow: Video Upstream PR Validation          │
├─────────────────────────────────────────────────────────┤
│ 1. Pre-Validation Lint & Format Check                  │
│ 2. Video Topic Validation (Merge & Validate)           │
│ 3. Security Vulnerability Scan                         │
│ 4. Kernel Compatibility Check                          │
│ 5. Post Status & Approval Gate                         │
│ 6. Conditional Merge to video-config                   │
└──────────────┬──────────────────────────────────────────┘
               │ Success
               ▼
┌─────────────────────────────────────────────────────────┐
│  video-config Repository (Merged)                      │
└─────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### 1. Prerequisites

- Access to `github.qualcomm.com/manigurr` repository
- GitHub Personal Access Token (PAT) with repo access
- Slack webhook URL for notifications
- Access to Coral/CI system

### 2. File Structure

```
coral-workflows/
├── templates/
│   ├── coral-video-upstream-pr-template.yaml      # Main workflow template
│   ├── coral-video-upstream-pr-api.json           # API configuration
│   ├── coral-approval-workflow.yaml               # Approval stages
│   └── coral-rollback-revert-strategy.yaml        # Rollback procedures
├── scripts/
│   ├── lint-check.sh                             # Linting validation
│   ├── check-kernel-compat.sh                    # Compatibility checks
│   ├── check-abi-compat.sh                       # ABI validation
│   ├── merge-candidate.sh                        # Merge operation
│   └── verify-deployment.sh                      # Post-merge verification
├── templates/
│   └── pr-validation-report.md                   # PR comment template
└── README.md                                      # This file
```

### 3. Configuration Steps

#### Step 1: Set Environment Variables

```bash
# In Coral system settings
GITHUB_WORKFLOW_REPOSITORY_OWNER=qualcomm-linux
GITHUB_WORKFLOW_REPOSITORY=video-config
TOPICS_REPO=qualcomm-linux/kernel-topics
KERNEL_STG_REPO=qualcomm-linux-stg/video-kernel
```

#### Step 2: Configure GitHub Secrets

Add the following secrets to both repositories:

```bash
# In qualcomm-linux/kernel-topics
- PAT: GitHub Personal Access Token
- SLACK_WEBHOOK: Slack webhook URL
- GITHUB_TOKEN: Standard GitHub token

# In qualcomm-linux/video-config  
- PAT: GitHub Personal Access Token
- SLACK_WEBHOOK: Slack webhook URL
```

#### Step 3: Deploy Coral Templates

```bash
# Using Coral API
curl -X POST https://qswat.qualcomm.com/coral/api/workflows \
  -H "Authorization: Bearer <CORAL_TOKEN>" \
  -H "Content-Type: application/json" \
  -d @coral-video-upstream-pr-api.json
```

---

## 📁 Configuration Files

### 1. Main Template: `coral-video-upstream-pr-template.yaml`

**Purpose:** Primary workflow orchestration

**Key Components:**
- Webhook trigger for `tech/mm/video` branch
- Multi-job pipeline execution
- Status reporting and approval gates
- Slack/Email notifications

**Usage:**
```yaml
Deploy as: Coral Workflow Template
Trigger: GitHub webhook on PR events
Target: qualcomm-linux/kernel-topics (tech/mm/video branch)
```

### 2. API Configuration: `coral-video-upstream-pr-api.json`

**Purpose:** REST API-compatible workflow definition

**Key Features:**
- Pre-validation linting
- Video topic validation
- Security scanning (Trivy)
- Kernel compatibility checks
- Multi-stage approval gates
- Automatic rollback on failure

**Jobs:**
1. `pre-validation-lint` - Syntax and format checks
2. `video-validate` - Main validation workflow
3. `security-scan` - Vulnerability detection
4. `compatibility-check` - Kernel ABI validation
5. `post-status` - PR status reporting
6. `approval-check` - Review gate
7. `merge-candidate` - Final merge to video-config

### 3. Approval Workflow: `coral-approval-workflow.yaml`

**Purpose:** Multi-stage approval process

**Stages:**
1. **Initial Technical Review** (video-team)
   - Validates merge success
   - Checks for conflicts
   - 24-hour timeout

2. **Quality Assurance Review** (video-qa-team)
   - Tests validation
   - Performance benchmarks
   - Regression detection

3. **Final Approval & Merge** (video-admins)
   - Executive sign-off
   - Merge execution
   - Release notes generation

**Auto-Approval Rules:**
- Trusted maintainers can auto-approve initial stages
- Minor documentation updates can bypass QA
- Security issues escalate immediately

### 4. Rollback Strategy: `coral-rollback-revert-strategy.yaml`

**Purpose:** Automated failure recovery

**Auto-Rollback Triggers:**
- Post-merge test failures (5 min timeout)
- Critical security vulnerabilities (10 min)
- Build failures (15 min timeout)
- Critical regressions (30 min timeout)
- Deployment failures (5 min timeout)

**Revert Operations:**
- Automatic git revert with commit history
- Hard reset for emergency cases
- Root cause analysis automation
- Incident creation and escalation

**Recovery Procedures:**
- Standard recovery: Stop → Revert → Verify → Redeploy
- Emergency recovery: Hard reset → Cache clear → Emergency deploy

---

## 🔄 Workflow Execution Flow

### Trigger Flow

```
PR Created on tech/mm/video
        ↓
GitHub Webhook
        ↓
Coral Receives Event
        ↓
Parse PR Details (number, branch, author)
        ↓
Execute Workflow Jobs (sequential/parallel)
```

### Job Execution Flow

```
1. Pre-Validation Lint
   ├─ Checkout repositories
   ├─ Run linting checks
   ├─ Validate YAML syntax
   └─ Continue on failure (non-blocking)

2. Video Topic Validation (Parallel)
   ├─ Merge PR with qcom-next
   ├─ Merge all 49 kernel topics
   ├─ Handle conflicts gracefully
   └─ Push to staging as candidate

3. Security Scan (Parallel to above)
   ├─ Checkout merged candidate
   ├─ Run Trivy security scan
   ├─ Upload to GitHub Code Scanning
   └─ Report vulnerabilities

4. Compatibility Check (Parallel)
   ├─ Check kernel version compatibility
   ├─ Validate ABI compatibility
   └─ Report incompatibilities

5. Post Status (Sequential after validation)
   ├─ Compile results
   ├─ Post comment to kernel-topics PR
   ├─ Set GitHub status check
   └─ Send notifications

6. Approval Gate (Manual/Automatic)
   ├─ Check approval requirements
   ├─ Route to appropriate reviewers
   ├─ Monitor timeout (24 hours)
   └─ Escalate if needed

7. Merge Candidate (On approval)
   ├─ Checkout video-config
   ├─ Merge candidate branch
   ├─ Push to main/stable
   └─ Create release notes
```

---

## 📊 Approval Workflow Details

### Stage 1: Initial Technical Review

```
Triggered By: video-validate job completion (success)
Approvers: video-team (1 required)
Timeout: 24 hours
Conditions:
  - All validation passed
  - No conflicts detected
  - Merge topics successful

On Approval:
  ✅ Post success comment to PR
  ✅ Set status: "approved"
  ✅ Proceed to QA review

On Rejection:
  ❌ Request changes
  ❌ Notify author
  ❌ Create comment with reason
```

### Stage 2: Quality Assurance Review

```
Triggered By: Stage 1 approval
Approvers: video-qa-team (1 required)
Timeout: 24 hours
Conditions:
  - All tests passed
  - Performance benchmarks met
  - No regressions detected

On Approval:
  ✅ Set status: "qa-approved"
  ✅ Proceed to final approval

On Rejection:
  ❌ Block merge
  ❌ Request test fixes
  ❌ Escalate to team
```

### Stage 3: Final Approval & Merge

```
Triggered By: Stage 2 approval
Approvers: video-admins (1 required)
Timeout: 24 hours

On Approval:
  ✅ Execute merge
  ✅ Close PR
  ✅ Create release notes
  ✅ Notify stakeholders
  ✅ Archive candidate branch
```

---

## 🚨 Rollback Procedures

### Auto-Rollback Triggers

#### 1. Post-Merge Test Failure
```yaml
Trigger: 5 minutes after merge
Tests:
  - Unit tests (required, 30 min)
  - Integration tests (required, 60 min)
  - Performance tests (optional, 90 min)
Action: Auto revert
Grace Period: 0 minutes
```

#### 2. Security Vulnerability
```yaml
Trigger: 10 minutes after merge (or on-demand)
Severity: Critical
Action: Auto revert + block merge
Grace Period: 0 minutes
Escalate To: security-team@qualcomm.com
```

#### 3. Build Failure
```yaml
Trigger: 15 minutes after merge
Build Targets: aarch64, armv8-2a
Action: Auto revert
Grace Period: 10 minutes (notify team)
```

#### 4. Critical Regression
```yaml
Trigger: 30 minutes after merge
Regression Threshold: 15%
Action: Auto revert
Grace Period: 30 minutes (allow fix attempt)
Escalate To: video-team@qualcomm.com
```

### Manual Rollback

**Authorized Users:**
- video-team (any member)
- video-admins (any member)

**Process:**
1. User requests rollback with reason
2. Requires approval from one team member
3. Workflow executes git revert
4. Creates incident report
5. Sends notifications
6. Escalates if needed

**Post-Revert Actions:**
- Create incident in tracking system
- Post comment to original PR
- Create investigation issue
- Notify stakeholders
- Run root cause analysis

---

## 🔐 Security Considerations

### Secrets Management

```bash
# Store in GitHub Organization Secrets
- PAT (Personal Access Token)
  Scope: repo, workflow
  Rotation: Quarterly

- SLACK_WEBHOOK
  Scope: Slack channel integration
  Rotation: On team change

- GITHUB_TOKEN
  Scope: Default with repo access
  Rotation: Automatic (GitHub)
```

### Access Control

```yaml
Approvers:
  - Type: Team
    Name: video-team
    Members: Visible in GitHub
  
  - Type: Team
    Name: video-admins
    Members: Limited to core maintainers

Admin Overrides:
  - Allowed: video-admins only
  - Logged: All admin actions
  - Audited: Reviewed monthly
```

### Audit Trail

```yaml
Logged Events:
  - Workflow trigger
  - Job execution
  - Approval decisions
  - Rollback events
  - Admin overrides
  - Merge operations

Retention: 365 days
Review: Monthly audit reports
```

---

## 📈 Monitoring & Metrics

### Key Metrics

```yaml
Workflow Performance:
  - Average execution time
  - Success rate
  - Failure reasons
  - Rollback frequency

Approval Metrics:
  - Average approval time per stage
  - Rejection rate
  - Common rejection reasons
  - Escalation frequency

Quality Metrics:
  - Test pass rate
  - Security issues detected
  - Regression detection rate
  - Merge conflicts frequency
```

### Dashboards

**Primary Dashboard:** Coral/CI System Dashboard

```
Section 1: Workflow Stats
  - Total PRs processed
  - Success/Failure breakdown
  - Average processing time

Section 2: Approval Metrics
  - Approval timeline
  - Bottleneck stages
  - Escalation triggers

Section 3: Quality Indicators
  - Security scan results
  - Compatibility issues
  - Regression detections

Section 4: Rollback Activity
  - Rollback frequency
  - Root causes
  - Recovery time
```

---

## 📝 Troubleshooting

### Common Issues

#### Issue 1: PR Validation Fails with Merge Conflicts

```
Symptom: "PR has merge conflicts with qcom-next"
Solution:
  1. User must rebase PR locally
  2. Resolve conflicts manually
  3. Push updated PR
  4. Coral will automatically retry
```

#### Issue 2: Approval Gate Timeout

```
Symptom: "PR waiting for approval > 24 hours"
Solution:
  1. Check if approvers are available
  2. Manually assign reviewer if needed
  3. If urgent, escalate to video-admins
  4. Can be overridden by video-admins
```

#### Issue 3: Security Scan Failures

```
Symptom: "Critical vulnerability detected"
Solution:
  1. Check Trivy scan results
  2. Assess vulnerability severity
  3. If false positive, update Trivy config
  4. If real issue, fix in code and update PR
  5. Automatic rollback will prevent merge
```

#### Issue 4: Rollback Loop

```
Symptom: "Merge → Rollback → Merge → Rollback"
Solution:
  1. Manual intervention required
  2. Escalate to video-admins
  3. Identify root cause
  4. Fix underlying issue
  5. Create new PR with fix
  6. Consider feature flag for temporary disable
```

### Debug Commands

```bash
# Check workflow status
gh workflow list -R qualcomm-linux/video-config

# View workflow run details
gh run view <RUN_ID> -R qualcomm-linux/video-config

# Check PR validation status
gh pr checks <PR_NUMBER> -R qualcomm-linux/kernel-topics

# View approval status
gh pr view <PR_NUMBER> -R qualcomm-linux/kernel-topics --json reviews

# Check rollback status
gh run list -w "Video Topic Update" -R qualcomm-linux/video-config
```

---

## 🔄 Maintenance & Updates

### Regular Tasks

```
Daily:
  - Monitor workflow execution
  - Review failed validations
  - Check escalations

Weekly:
  - Review metrics dashboard
  - Analyze rejection patterns
  - Update documentation

Monthly:
  - Audit log review
  - Security assessment
  - Team feedback session

Quarterly:
  - Template review & updates
  - Performance optimization
  - Access control review
  - Secrets rotation
```

### Updating Workflows

```bash
# Update main template
cp coral-video-upstream-pr-template.yaml \
   coral-workflows/templates/

# Update API config
curl -X PUT https://qswat.qualcomm.com/coral/api/workflows/video-upstream-pr \
  -H "Authorization: Bearer <TOKEN>" \
  -d @coral-video-upstream-pr-api.json

# Notify team
slack-notify "#video-upstream-ci" \
  "🔄 Workflow template updated. See PR #XXX for changes"
```

---

## 📞 Support & Escalation

### Contact Points

```
Issue Type               → Contact
─────────────────────────────────────────
Workflow failures       → @video-team (Slack)
Security concerns      → @security-team
Build issues           → @build-team
Approval blockers      → @video-admins
Rollback incidents     → @video-admins + escalate
General questions      → Docs / Wiki
```

### Escalation Path

```
1. Auto-escalation: 24 hours timeout → video-admins notified
2. Manual escalation: PR author can request escalation
3. Emergency: Critical issues → immediate escalation
4. Post-incident: Root cause analysis required
```

---

## 📚 Additional Resources

- **Coral Documentation:** https://qswat.qualcomm.com/coral/docs
- **GitHub Workflows Guide:** https://docs.github.com/en/actions
- **Kernel Topics PR:** https://github.com/qualcomm-linux/kernel-topics
- **Video Config Repository:** https://github.com/qualcomm-linux/video-config

---

## ✅ Implementation Checklist

- [ ] Deploy main template to Coral system
- [ ] Configure GitHub secrets in both repos
- [ ] Set up Slack webhook integration
- [ ] Create approval teams (video-team, video-qa-team, video-admins)
- [ ] Configure email notifications
- [ ] Deploy rollback procedures
- [ ] Set up metrics dashboard
- [ ] Create runbook for incident response
- [ ] Train team members
- [ ] Run test validation
- [ ] Go-live and monitor

---

**Last Updated:** 2026-12-22  
**Maintained By:** Mani Gurr (manigurr@qualcomm.com)  
**Repository:** https://github.qualcomm.com/manigurr
