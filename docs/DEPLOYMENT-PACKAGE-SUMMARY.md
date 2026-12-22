# Coral Workflow - Deployment Package Summary

**Date Generated:** December 22, 2026  
**Version:** 1.0  
**Target Repository:** https://github.qualcomm.com/manigurr  
**Workflow Name:** Video Upstream PR - Merge & Validate

---

## 📦 Package Contents

### 1. **coral-video-upstream-pr-template.yaml** (4.9 KB)
   - **Purpose:** Primary YAML workflow template for Coral system
   - **Format:** YAML
   - **Target System:** Coral/CI Platform
   - **Key Features:**
     - GitHub webhook trigger configuration
     - Multi-job pipeline orchestration
     - Approval gates and notifications
     - Input parameter definitions
     - Output variable mapping
   - **Deploy Via:** Coral Dashboard → Import Template

### 2. **coral-video-upstream-pr-api.json** (11 KB)
   - **Purpose:** REST API-compatible workflow configuration
   - **Format:** JSON
   - **Target System:** Coral API, CI/CD systems
   - **Key Features:**
     - Complete job definitions (7 jobs)
     - Pre-validation linting
     - Security scanning
     - Compatibility checks
     - Automatic rollback policies
   - **Deploy Via:** REST API → POST /workflows
   - **Endpoints:**
     ```
     POST https://qswat.qualcomm.com/coral/api/workflows
     PUT https://qswat.qualcomm.com/coral/api/workflows/video-upstream-pr
     ```

### 3. **coral-approval-workflow.yaml** (6.1 KB)
   - **Purpose:** Multi-stage approval process configuration
   - **Format:** YAML
   - **Features:**
     - 3-stage approval pipeline
     - Auto-approval rules for trusted maintainers
     - Approval timeouts and escalation
     - Rejection handling
     - Audit logging
   - **Stages:**
     1. Initial Technical Review (video-team)
     2. Quality Assurance Review (video-qa-team)
     3. Final Approval & Merge (video-admins)
   - **Deploy Via:** Import as sub-workflow in main template

### 4. **coral-rollback-revert-strategy.yaml** (9.1 KB)
   - **Purpose:** Automated rollback and recovery procedures
   - **Format:** YAML
   - **Features:**
     - 5 auto-rollback triggers with grace periods
     - Recovery procedures (standard & emergency)
     - Incident automation
     - Root cause analysis
     - Prevention measures
   - **Auto-Triggers:**
     - Post-merge test failures (5 min)
     - Security vulnerabilities (10 min)
     - Build failures (15 min)
     - Regressions (30 min)
     - Deployment failures (5 min)
   - **Deploy Via:** Import as rollback policy in main template

### 5. **CORAL-WORKFLOW-IMPLEMENTATION-GUIDE.md** (17 KB)
   - **Purpose:** Comprehensive implementation documentation
   - **Format:** Markdown
   - **Contents:**
     - Architecture overview
     - Quick start guide
     - Configuration steps
     - Job execution flow
     - Approval stage details
     - Rollback procedures
     - Security considerations
     - Troubleshooting guide
     - Maintenance schedule
     - Support & escalation
   - **Audience:** DevOps engineers, SREs, maintainers
   - **Use For:** Reference, training, onboarding

### 6. **CORAL-QUICK-REFERENCE.md** (8.5 KB)
   - **Purpose:** Quick reference card for operations
   - **Format:** Markdown
   - **Contents:**
     - Workflow overview
     - Configuration checklist
     - Approval stages diagram
     - Auto-rollback triggers table
     - Emergency procedures
     - Common tasks
     - Slack commands
     - Contact information
   - **Audience:** On-call engineers, team leads
   - **Use For:** Daily operations, quick lookup

---

## 🚀 Deployment Instructions

### Phase 1: Pre-Deployment Setup

```bash
# 1. Clone to your repository
git clone https://github.qualcomm.com/manigurr
cd coral-workflows

# 2. Create directory structure
mkdir -p templates scripts ci
mkdir -p templates/pr-comments

# 3. Place files in repository
cp coral-video-upstream-pr-template.yaml templates/
cp coral-video-upstream-pr-api.json templates/
cp coral-approval-workflow.yaml templates/
cp coral-rollback-revert-strategy.yaml templates/
```

### Phase 2: GitHub Configuration

```bash
# 1. Create GitHub organization secrets
# In both: qualcomm-linux/kernel-topics and qualcomm-linux/video-config

# Settings → Secrets and variables → Actions
secrets:
  - PAT (GitHub Personal Access Token)
    Scope: repo, workflow, admin:org_hook
    
  - SLACK_WEBHOOK
    Format: https://hooks.slack.com/services/...
    
  - GITHUB_TOKEN (auto-managed by GitHub)

# 2. Create organization teams
# In qualcomm-linux organization
teams:
  - video-team (5-10 members)
  - video-qa-team (3-5 members)
  - video-admins (2-3 members)
```

### Phase 3: Coral System Deployment

```bash
# Option 1: Deploy via Coral Dashboard
1. Login to https://qswat.qualcomm.com/coral
2. Click "New Workflow"
3. Upload coral-video-upstream-pr-template.yaml
4. Configure triggers
5. Save and enable

# Option 2: Deploy via REST API
curl -X POST https://qswat.qualcomm.com/coral/api/workflows \
  -H "Authorization: Bearer ${CORAL_TOKEN}" \
  -H "Content-Type: application/json" \
  -d @coral-video-upstream-pr-api.json

# Option 3: Deploy via Coral CLI
coral workflow deploy \
  --template coral-video-upstream-pr-template.yaml \
  --approval coral-approval-workflow.yaml \
  --rollback coral-rollback-revert-strategy.yaml
```

### Phase 4: Integration & Testing

```bash
# 1. Enable GitHub webhook
# In qualcomm-linux/kernel-topics repository:
Settings → Webhooks → Add webhook
URL: https://qswat.qualcomm.com/coral/webhooks/github
Events: Pull requests
Active: ✓

# 2. Create test PR
# Create PR on tech/mm/video branch
# Verify workflow triggers automatically

# 3. Test approval workflow
# Wait for validation completion
# Request approval from video-team
# Verify all stages work correctly

# 4. Test rollback (optional/controlled environment)
# Merge PR successfully
# Simulate failure condition
# Verify auto-rollback executes
```

### Phase 5: Go-Live

```bash
# 1. Enable all notifications
Slack: #video-upstream-ci
Email: video-team@qualcomm.com

# 2. Set up monitoring
Coral Dashboard: Configure alerts
GitHub: Configure status checks

# 3. Announce to team
# Post in #video-upstream-ci
# Document in team wiki
# Schedule training session

# 4. Monitor initial runs
# Watch first 5-10 PRs
# Collect feedback
# Adjust as needed
```

---

## 📋 Configuration Checklist

### Environment Variables
```
✓ GITHUB_WORKFLOW_REPOSITORY_OWNER: qualcomm-linux
✓ GITHUB_WORKFLOW_REPOSITORY: video-config
✓ TOPICS_REPO: qualcomm-linux/kernel-topics
✓ TOPICS_CONFIG: ci/video-topics.json
✓ KERNEL_STG_REPO: qualcomm-linux-stg/video-kernel
✓ DOWNLOAD_SITE: Hyderabad
✓ OPERATING_SYSTEM: Ubuntu22.04.3
```

### GitHub Secrets
```
✓ PAT (rotation: quarterly)
✓ SLACK_WEBHOOK (rotation: on team change)
✓ GITHUB_TOKEN (auto-managed)
```

### Approval Teams
```
✓ video-team (members visible in GitHub)
✓ video-qa-team (QA lead + team members)
✓ video-admins (core maintainers only)
```

### Notifications
```
✓ Slack #video-upstream-ci
✓ Email: video-team@qualcomm.com
✓ GitHub: Status checks & PR comments
✓ Jira: Incidents & post-mortems
```

---

## 📊 Workflow Execution Summary

```
Total Jobs: 7
├── Pre-validation Lint (~5 min) [Optional]
├── Video Topic Validation (~20 min) [Required]
├── Security Scan (~15 min) [Optional]
├── Compatibility Check (~10 min) [Optional]
├── Post Status (~2 min) [Required]
├── Approval Gate (variable) [Required]
└── Merge Candidate (~5 min) [Conditional]

Average Total Time: 60 minutes (validation)
                   + 2-5 hours (with approvals)
                   = ~3-6 hours end-to-end

Success Rate Target: > 90%
Auto-Rollback Triggers: 5 (see deployment guide)
```

---

## 🔐 Security & Access Control

### Secrets Rotation Schedule
```
Quarterly: PAT rotation
Monthly: Team member review
Annually: Complete access audit
```

### Access Control Matrix
```
Role                  Permissions
─────────────────────────────────────
video-team           Initial review approval
video-qa-team        QA review approval
video-admins         Final merge + overrides
PR Authors           View status, respond to comments
```

### Audit & Compliance
```
Logs: 365-day retention
Review: Monthly audit reports
Compliance: SOC2 aligned
```

---

## 🆘 Support & Escalation

### Level 1: Self-Service (Documentation)
- Quick Reference: CORAL-QUICK-REFERENCE.md
- Implementation Guide: CORAL-WORKFLOW-IMPLEMENTATION-GUIDE.md
- GitHub Issues: Repository issues tracker

### Level 2: Team Support
- Slack: #video-upstream-ci
- Email: video-team@qualcomm.com
- Wiki: Team documentation

### Level 3: Escalation
- Video Admins: video-admins@qualcomm.com
- Security Team: security@qualcomm.com (for security issues)
- Coral Support: coral-support@qualcomm.com

---

## 📈 Success Metrics

```
Target KPIs:
✓ Workflow success rate: > 90%
✓ Average approval time: < 24 hours per stage
✓ PR processing time: < 6 hours total
✓ Rollback rate: < 5% of merges
✓ Security vulnerability catch rate: > 95%
✓ User satisfaction: > 4/5

Alert Thresholds:
⚠️  Success rate < 85%
⚠️  Average approval time > 24 hours
⚠️  Rollback rate > 10%
⚠️  Critical vulnerabilities missed
```

---

## 🔄 Post-Deployment Tasks

### Week 1: Monitoring & Feedback
```
Day 1: Monitor first 2-3 PRs
Day 2-3: Collect team feedback
Day 4-5: Make quick adjustments
Day 6-7: Review metrics
```

### Week 2-4: Stabilization
```
- Run 10-15 test PRs
- Verify all features work
- Document edge cases
- Create additional runbooks
```

### Month 2+: Optimization
```
- Analyze metrics dashboard
- Optimize timeout values
- Refine approval process
- Update documentation
- Collect lessons learned
```

---

## 📞 Contact Information

| Role | Contact | Availability |
|------|---------|--------------|
| Maintainer | Mani Gurr (manigurr@qualcomm.com) | Business hours |
| Team Lead | video-team@qualcomm.com | Business hours |
| On-Call | Rotates weekly | 24/7 for critical |
| Escalation | video-admins@qualcomm.com | Business hours |

---

## ✅ Deployment Validation Checklist

```
Phase 1: Setup
  ☐ Files placed in repository
  ☐ Directory structure created
  ☐ README files in place

Phase 2: Configuration
  ☐ GitHub secrets configured
  ☐ Teams created
  ☐ Slack webhook tested
  ☐ Email notifications verified

Phase 3: Coral System
  ☐ Workflow template imported
  ☐ GitHub webhook configured
  ☐ Approval workflow enabled
  ☐ Rollback strategy deployed

Phase 4: Testing
  ☐ Test PR triggered workflow
  ☐ Validation jobs executed
  ☐ Approval process worked
  ☐ Notifications received
  ☐ PR comment posted
  ☐ Merge successful

Phase 5: Go-Live
  ☐ Team trained
  ☐ Documentation published
  ☐ On-call rotation assigned
  ☐ Monitoring dashboard active
  ☐ Alert thresholds set
```

---

## 📚 Documentation Index

| Document | Purpose | Audience |
|----------|---------|----------|
| CORAL-WORKFLOW-IMPLEMENTATION-GUIDE.md | Complete reference | Developers, DevOps |
| CORAL-QUICK-REFERENCE.md | Daily operations | On-call, Team leads |
| This file | Deployment package | Implementers |
| coral-video-upstream-pr-template.yaml | Workflow template | Coral system |
| coral-video-upstream-pr-api.json | API config | CI/CD systems |
| coral-approval-workflow.yaml | Approval logic | Coral system |
| coral-rollback-revert-strategy.yaml | Recovery logic | Coral system |

---

## 🎯 Next Steps

1. **Review this package** - Ensure all components understood
2. **Plan deployment timeline** - Coordinate with team
3. **Prepare environments** - Set up GitHub, Coral, notifications
4. **Execute Phase 1-3** - Deploy infrastructure
5. **Execute Phase 4** - Test thoroughly
6. **Execute Phase 5** - Go live!
7. **Monitor closely** - First week is critical
8. **Collect feedback** - Iterate and improve
9. **Document learnings** - Update runbooks
10. **Celebrate success!** - Team recognition

---

**Package Version:** 1.0  
**Generated:** December 22, 2026  
**Last Updated:** December 22, 2026  
**Maintained By:** Mani Gurr (manigurr@qualcomm.com)  
**Repository:** https://github.qualcomm.com/manigurr

---

## 📥 How to Use This Package

1. **Clone/Download all files** from `/tmp/` to your repository
2. **Review the Implementation Guide** for detailed instructions
3. **Use Quick Reference** as an operational guide
4. **Follow deployment instructions** in this document
5. **Execute validation checklist** before go-live
6. **Contact maintainer** for any questions

**Ready to deploy? Start with Phase 1 above! 🚀**
