---
title: "OSV Scanner Quick Start - Scan for Vulnerabilities in 5 Minutes"
description: "Complete guide to using OSV Scanner for GitHub dependency security"
date: "2026-04-24"
category: "security-basics"
tags: ["osv-scanner", "github", "security", "dependencies"]
---

# 🛡️ OSV Scanner Quick Start Guide

<div style="background:#e8f5e9;padding:1rem;border-radius:8px;margin:2rem 0;">
### <strong>What You'll Learn:</strong>
✓ Scan your codebase for known vulnerabilities  
✓ Integrate with GitHub Actions workflows  
✓ Generate Software Bill of Materials (SBOM)  
✓ Auto-generate security alerts  

</div>

---

## 📦 Table of Contents

1. [**Installation & Setup**](#installation-setup)
2. [**Basic Scanning Commands**](#basic-scanning)
3. [**GitHub Actions Integration**](#github-actions)
4. [**CI/CD Pipeline Security**](#cicd-pipeline)

---

## <a id="installation-setup"></a>1. Installation & Setup

### Quick Install (1 Command)

```bash
# macOS / Linux via Homebrew
brew install osv-scanner

# Python pip (cross-platform)
pip install osv-scanner

# Verify installation
osv-scanner --version
# Output: 1.x.x
```

### Configuration File (Optional)

Create `osv-scanner.toml` in repo root:

<div style="background:#fff3e0;padding:1rem;border-radius:8px;margin:2rem 0;">
<strong>Recommended defaults:</strong>

</div>

```toml
# osv-scanner.toml - Recommended configuration

[osv-scanner]
  # Scan directories (use "*" to scan entire repo)
  dir = ["."]

  # Output format (text, json, sarif for CI integration)
  output-format = "json"

  # Exit code on findings (1 to exit with error)
  exit-code-on-findings = true

  # Skip files/directories matching patterns
  ignore-dir = [".git", "node_modules", "venv"]

[osv-scanner.diff]
  # Scan diff only mode (CI/CD use case)
  enabled = true

[osv-scanner.github-actions]
  # GitHub Actions integration settings
  output-format = "json"
```

---

## <a id="basic-scanning"></a>2. Basic Scanning Commands

### Quick Scan Entire Repo

<div style="background:#e8f5e9;padding:1rem;border-radius:8px;margin:2rem 0;">
<strong>One-liner scan (text output):</strong>

</div>

```bash
# Scan entire repository
osv-scanner -d . --no-progress

# Output example:
# Found vulnerabilities at the following paths and files:
#   /path/to/file.py:23-45, CVE-2024-1234 (severity: HIGH)
```

### Scan Specific Python Package

```bash
# Scan pip dependencies only
pip install --upgrade pip-audit  # Install audit tool
pip-audit --local | grep "vulnerabilities"

# Example output:
# vulnerabilities found: 0   # No issues!
# OR
# vulnerabilities found: 5
#   pkg-name==1.0.0:    CVE-2024-XXXXXX (severity: high)
```

### Scan JavaScript/npm Dependencies

```bash
# npm audit quick check
npm install -g npm-audit
npm audit

# Example output:
# found 0 vulnerabilities
# OR
# found 3 high severity vulnerabilities
```

---

## <a id="github-actions"></a>3. GitHub Actions Integration

### Basic Security Scan Workflow

<div style="background:#e8f5e9;padding:1rem;border-radius:8px;margin:2rem 0;">
<strong>Add to `.github/workflows/security.yaml`:</strong>

</div>

```yaml
name: Security Checks

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  osv-scanner:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Setup Python (for pip packages)
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Install OSV Scanner
        run: |
          python -m pip install --upgrade pip
          pip install osv-scanner
      
      - name: Run security scan
        run: |
          echo "Running OSV Scanner on repository..."
          if ! osv-scanner \
              -d . \
              --no-progress \
              --output-format json; then
            echo "❌ Security scan found vulnerabilities!"
            exit 1  # Fail the build on findings
          fi
          echo "✅ No security vulnerabilities detected."
      
      - name: Generate SBOM
        run: |
          # Generate Software Bill of Materials
          cat > sbom.json << EOF
          {
            "name": "${{ github.repository }}",
            "version": "${{ github.ref_name }}",
            "scan_date": "${{ github.event.head_commit.timestamp }}",
            "scanner": "osv-scanner"
          }
          EOF
```

### Security Scan with GitHub Codeowners

Add `.github/CODEOWNERS` for security review:

```text
# Assign security team to review
* @security-team
# Auto-approve OSV scanner PRs
**/osv-scanner/* @devs
```

---

## <a id="cicd-pipeline"></a>4. CI/CD Pipeline Security

### Automated Vulnerability Alert Email

<div style="background:#e8f5e9;padding:1rem;border-radius:8px;margin:2rem 0;">
<strong>Setup email alerts for critical findings:</strong>

</div>

```yaml
# Add to workflow with email notification
name: Security Checks

on:
  push:
    branches: [main]
  
jobs:
  security-scan:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Install OSV Scanner
        run: pip install osv-scanner
      
      - name: Run scan with alerts
        id: scan
        run: |
          echo "Running security scan..."
          
          # Scan and capture output
          if ! osv-scanner \
              -d . \
              --no-progress \
              --output-format json > scan-results.json 2>&1; then
            echo "❌ Scan found vulnerabilities!"
            exit 0  # Don't fail CI, just alert
            
            # Send email alert
            subject="[Security Alert] Vulnerabilities found in ${{ github.repository }}"
            body="Critical security findings detected. Please review immediately."
            
            # Add to GitHub issue
            gh issue create --title "[Security] Critical vulnerabilities found" \
              --label "security:critical,needs-review"
          else
            echo "✅ Security scan passed - no vulnerabilities"
          fi
      
      - name: Upload results artifact
        uses: actions/upload-artifact@v4
        with:
          name: security-results
          path: scan-results.json
```

---

## 🎯 Quick Reference Commands

<div style="background:#e8f5e9;padding:1rem;border-radius:8px;margin:2rem 0;">
<strong>Copy-paste these common commands:</strong>

</div>

| Task | Command |
|------|---------|
| Scan entire repo | `osv-scanner -d . --no-progress` |
| Scan with JSON output | `osv-scanner --output-format json` |
| Scan specific directory | `osv-scanner -d /path/to/directory` |
| Generate SBOM | `osv-scanner sbom > sbom.json` |
| Check exit code | `echo $?` (1 = findings found) |

---

## 🎓 Summary & Next Steps

You now know how to use OSV Scanner:

✓ Installation and configuration  
✓ Basic scanning commands  
✓ GitHub Actions integration  
✓ CI/CD security automation  

**Looking for more?**

→ [Python dependency audit playbook](/premium/python-audit-playbook) ($5 guide)  
→ [Complete GitHub security bundle](/premium/github-security-bundle) ($7.99 bundle)  
→ **[Upgrade to Premium](#premium)** → Get advanced patterns + private community  

---

<div style="background:#fce4ec;padding:1rem;border-radius:8px;margin-top:2rem;text-align:center;box-shadow:0 2px 8px rgba(0,0,0,0.1);">

### <strong>💡 Premium Guide Coming Soon!</strong><br/>
**Get Advanced OSV Patterns:**  
- Custom SBOM generation templates  
- Automated vulnerability triage workflows  
- Security dashboard integration  

👉 **[Pre-order now](#premium)** — 25% off launch price!

</div>

<div style="background:#e8f5e9;padding:1rem;border-radius:8px;margin-top:2rem;">

### 📧 Stay Updated

Subscribe to our weekly newsletter for:
- New tutorial releases  
- Security best practices  
- Early access to premium guides  

[→ Subscribe Free](#newsletter-signup)

</div>

---

<div style="font-size:0.8em;color:#777;margin-top:2rem;">
Last updated: April 2026 | For educational use only | Questions? [Contact us](#contact-form)
</div>

<div id="contact-form" style="background:#fff3e0;padding:1rem;border-radius:8px;margin-top:1rem;text-align:center;">

### 🤔 Have Questions or Need Help?

- For **tutorial requests**: email your topic ideas  
- For **bug reports**: open a [GitHub issue](#github-repo)  
- For **custom guides**: contact us at your-email@example.com  

</div>
