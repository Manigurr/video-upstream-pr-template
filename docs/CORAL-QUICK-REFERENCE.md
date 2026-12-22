# Coral Video Workflow - Quick Reference Card

## 📦 Deliverables Summary

| File | Purpose | Type |
|------|---------|------|
| `coral-video-upstream-pr-template.yaml` | Main workflow orchestration | YAML Template |
| `coral-video-upstream-pr-api.json` | REST API configuration | JSON Config |
| `coral-approval-workflow.yaml` | Multi-stage approval process | YAML Workflow |
| `coral-rollback-revert-strategy.yaml` | Automated rollback procedures | YAML Strategy |
| `CORAL-WORKFLOW-IMPLEMENTATION-GUIDE.md` | Complete implementation docs | Documentation |
| `CORAL-QUICK-REFERENCE.md` | This quick reference | Cheat Sheet |

**Repository:** https://github.qualcomm.com/manigurr

---

## 🚀 Workflow at a Glance

```
PR on tech/mm/video → Coral Trigger → Validation Pipeline → Approval Gate → Merge
```

### Jobs Executed

```
1. Pre-Validation Lint
   ⏱️  ~5 min | ✓ Optional | 🎯 Format & syntax checks

2. Video Topic Validation  
   ⏱️  ~20 min | ✓ Required | 🎯 Merge & validate topics

3. Security Scan
   ⏱️  ~15 min | ✓ Optional | 🎯 Vulnerability detection

4. Compatibility Check
   ⏱️  ~10 min | ✓ Optional | 🎯 Kernel ABI validation

5. Post Status
   ⏱️  ~2 min | ✓ Required | 🎯 Report results to PR

6. Approval Gate (Manual)
   ⏱️  variable | ✓ Required | 🎯 Review & approve

7. Merge to video-config
   ⏱️  ~5 min | ✓ Conditional | 🎯 Execute merge
```

---

## 📋 Configuration Checklist

```bash
# 1. Environment Variables
✓ GITHUB_WORKFLOW_REPOSITORY_OWNER=qualcomm-linux
✓ GITHUB_WORKFLOW_REPOSITORY=video-config
✓ TOPICS_REPO=qualcomm-linux/kernel-topics
✓ KERNEL_STG_REPO=qualcomm-linux-stg/video-kernel

# 2. GitHub Secrets
✓ PAT (Personal Access Token)
✓ SLACK_WEBHOOK
✓ GITHUB_TOKEN

# 3. Approval Teams
✓ video-team (technical review)
✓ video-qa-team (quality assurance)
✓ video-admins (final approval)

# 4. Notifications
✓ Slack: #video-upstream-ci
✓ Email: video-team@qualcomm.com
✓ GitHub: Status checks & PR comments
```

---

## 🔄 Approval Stages

```
┌──────────────────────────────────────────────┐
│ Stage 1: Initial Technical Review            │
│ Approver: video-team (1 min member)          │
│ Timeout: 24 hours                            │
│ Approval: Merge + validate checks            │
└──────────────┬───────────────────────────────┘
               │ ✅ Approved
               ▼
┌──────────────────────────────────────────────┐
│ Stage 2: Quality Assurance Review            │
│ Approver: video-qa-team (1 member)           │
│ Timeout: 24 hours                            │
│ Approval: Tests pass + no regressions        │
└──────────────┬───────────────────────────────┘
               │ ✅ Approved
               ▼
┌──────────────────────────────────────────────┐
│ Stage 3: Final Approval & Merge              │
│ Approver: video-admins (1 member)            │
│ Timeout: 24 hours                            │
│ Action: Merge + release notes                │
└──────────────────────────────────────────────┘
```

---

## 🚨 Auto-Rollback Triggers

| Trigger | Grace Period | Action | Escalate |
|---------|--------------|--------|----------|
| Post-merge test fail | 0 min | Auto-revert | Yes |
| Security vulnerability | 0 min | Revert + block | Yes |
| Build failure | 10 min | Auto-revert | Yes |
| Regression detected | 30 min | Auto-revert | Yes |
| Deployment failure | 0 min | Auto-revert | Yes |

---

## 🔐 Security & Secrets

```yaml
Secrets:
  - PAT: Rotation quarterly
  - SLACK_WEBHOOK: On team change
  - GITHUB_TOKEN: Automatic (GitHub)

Access Control:
  - video-team: Initial review
  - video-qa-team: Quality review
  - video-admins: Final approval
  
Audit:
  - Logs: 365 days retention
  - Review: Monthly audit
  - Admin: All actions logged
```

---

## 📊 Key Metrics

```
Execution Time:
  Average: ~60 minutes (validation only)
  With approvals: ~2-5 hours
  Max: 72 hours (3 day timeout)

Success Rate:
  Target: > 90%
  Alert if: < 85%

Approval Time:
  Target: < 24 hours per stage
  Alert if: > 24 hours

Rollback Rate:
  Target: < 5% of merges
  Alert if: > 10%
```

---

## 🆘 Emergency Procedures

### Quick Rollback
```bash
# Manual trigger rollback (video-admins only)
1. Go to Coral dashboard
2. Find PR in question
3. Click "Rollback" button
4. Confirm reason
5. Workflow executes git revert
6. Incident created automatically
```

### Emergency Merge Override
```bash
# For critical production fixes (video-admins only)
1. Request approval from 2+ video-admins
2. Provide justification
3. Approve with reason: "EMERGENCY"
4. Skip stages and merge directly
5. Create post-incident report
```

### Manual Fix
```bash
# If workflow stuck
1. Check error logs in Coral dashboard
2. Contact @video-team on Slack
3. If blocking, escalate to @video-admins
4. Manual intervention if needed
5. Update documentation for future prevention
```

---

## 🔗 Integration Points

```
GitHub Events ──→ Coral Webhook Trigger
                       ↓
                  Validation Pipeline
                       ↓
        ┌──────────────┬──────────────┐
        ↓              ↓              ↓
     Slack      Email Notify    GitHub Status
     
        ↓
  Approval Gate
        ↓
   Merge to video-config
        ↓
   Post-Merge Tests
        ↓
   Auto-Rollback (if fail) → Incident Creation
```

---

## 📱 Slack Commands

```bash
# Monitor workflow
/coral list-workflows video-upstream

# Check PR validation
/coral validate-pr #<number>

# Manual rollback request
/coral rollback-pr #<number> --reason "critical bug"

# View metrics
/coral metrics-report video-upstream --period weekly
```

---

## 🎯 Common Tasks

### Monitor PR Status
```bash
gh pr view <PR_NUMBER> -R qualcomm-linux/kernel-topics \
  --json status,reviews,checks
```

### Trigger Manual Validation
```bash
# In video-config repository
gh workflow run video-topic-update.yml \
  -f pr_number=123 \
  -f pr_branch=tech/mm/video
```

### View Rollback History
```bash
gh run list -w "Video Topic Update" \
  -R qualcomm-linux/video-config \
  --status failure --limit 10
```

### Check Approval Status
```bash
gh pr view <PR_NUMBER> -R qualcomm-linux/kernel-topics \
  --json reviews,reviewDecision
```

---

## 📞 Contact Info

```
Team Lead:        Mani Gurr (manigurr@qualcomm.com)
Video Team:       video-team@qualcomm.com
QA Team:          video-qa-team@qualcomm.com
Admins:           video-admins@qualcomm.com
Slack Channel:    #video-upstream-ci
On-Call:          Rotate weekly
```

---

## ✅ Pre-Launch Checklist

```
□ Deploy main template to Coral
□ Configure GitHub secrets
□ Set up Slack integration
□ Create approval teams
□ Configure email notifications
□ Test workflow with mock PR
□ Verify rollback procedures
□ Document runbooks
□ Train team members
□ Enable monitoring
□ Set up alerts
□ Go-live!
```

---

## 🔗 Important Links

| Resource | URL |
|----------|-----|
| Main Repo | https://github.com/qualcomm-linux/kernel-topics |
| Video Config | https://github.com/qualcomm-linux/video-config |
| Coral Dashboard | https://qswat.qualcomm.com/coral/workflows/video-upstream-pr |
| Coral Docs | https://qswat.qualcomm.com/coral/docs |
| GitHub Actions | https://docs.github.com/en/actions |
| Implementation Repo | https://github.qualcomm.com/manigurr |

---

## 📝 Notes

- **Last Updated:** 2026-12-22
- **Template Version:** 1.0
- **Maintained By:** Mani Gurr
- **Review Frequency:** Monthly
- **Next Review:** 2027-01-22

---

## Quick Deploy Command

```bash
# Single command deployment (requires Coral CLI)
coral deploy \
  --template coral-video-upstream-pr-api.json \
  --approval-workflow coral-approval-workflow.yaml \
  --rollback-strategy coral-rollback-revert-strategy.yaml \
  --config coral-video-upstream-pr-template.yaml
```

---

**For detailed information, see:** `CORAL-WORKFLOW-IMPLEMENTATION-GUIDE.md`
