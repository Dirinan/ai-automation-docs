# Blog Deployment Configuration

## GitHub Pages Setup

```yaml
# .github/workflows/deploy-blog.yaml
name: Deploy Blog to GitHub Pages

on:
  push:
    branches: [main]
    paths:
      - 'blog/**'
      - '.github/workflows/deploy-blog.yaml'

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Setup Pages
        uses: actions/configure-pages@v4
      
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          # Upload entire blog directory
          path: 'blog'
      
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v2
```

## Directory Structure
```
/workspace/
├── content/                    # Premium guides (Gumroad)
│   ├── claude-code-guide.md
│   ├── linux-ai-stack-guide.md
│   └── github-security-bundle.md
│
├── blog/                       # Free tutorials/blog posts
│   ├── index.md               # Hub page
│   ├── tutorials/
│   │   ├── osv-scanner-guide.md
│   │   ├── claude-vs-cursor.md
│   │   └── local-llm-deployment.md
│   └── patterns/
│       ├── tool-integration.md
│       └── error-handling-python.md
│
├── substack/                   # Newsletter content
│   ├── index.md
│   └── [YYYY]-MM-DD-title.md
│
└── .github/                    # GitHub Actions workflows
    └── workflows/
        └── deploy-blog.yaml
```

## README for Blog Hub

Create `blog/README.md`:

<div style="background:#e8f5e9;padding:1rem;border-radius:8px;margin:2rem 0;">

### 🔗 AI Automation Documentation Suite

Welcome! This blog provides **free tutorials, automation patterns, and guides** for working with AI tools.

</div>

<div style="background:#fff3e0;padding:0.75rem;border-radius:4px;margin:1rem 0;">
### 💎 Want Premium Guides?

Check out our **[Premium Documentation Bundle on Gumroad](/../../#premium-gumroad)** — get advanced patterns, production-ready code, and lifetime updates!

</div>

---

## Featured Tutorials

### 🆓 Free Resources

| Tutorial | Description | Level |
|----------|-------------|-------|
| **[OSV Scanner Quick Start](#osv-scanner-quick-start)** | Complete vulnerability scanning in 5 minutes | Beginner |
| **[Claude vs Cursor Decision Framework](#claude-vs-cursor-comparison)** | Choose the right AI coding tool for your workflow | Intermediate |
| **[Local LLM Deployment Checklist](#local-llm-deployment-checklist)** | Deploy on constrained hardware (Alpine/RodentOS) | Advanced |

---

### <a id="osv-scanner-quick-start"></a>🛡️ OSV Scanner Quick Start

<div style="background:#e8f5e9;padding:1rem;border-radius:8px;margin:2rem 0;">
<strong>Learn in 10 minutes how to scan for vulnerabilities:</strong><br/>

</div>

```bash
# Scan your entire repository
osv-scanner \
    -d /path/to/repo \      # Scan directory\n\
    -r osv-scanner.toml     # Optional: config file
```

**What this does:**
- Scans all dependencies for known CVEs  
- Generates Software Bill of Materials (SBOM)  
- Integrates with CI/CD pipelines  

</div>

---

### <a id="claude-vs-cursor"></a>🤖 Claude vs Cursor Comparison

<div style="background:#e8f5e9;padding:1rem;border-radius:8px;margin:2rem 0;">
<strong>Choose the right AI coding tool:</strong><br/>

</div>

| Feature | Claude Code | Cursor | Best For |
|---------|-------------|--------|----------|
| **Terminal** | ✅ Full CLI support | ⚠️ Limited | Automation scripts |
| **GitHub API** | ✅ Native integration | ✅ Manual | PR automation |
| **Custom tools** | ✅ Easy to extend | ⚠️ Plugin-based | Domain-specific tasks |
| **Free tier** | ✅ Unlimited | ✅ 20h/week | Testing workflows |

**Verdict:** Choose **Claude Code** for automation-first workflows, **Cursor** for IDE-centric development.

</div>

---

### <a id="local-llm-deployment"></a>🐧 Local LLM Deployment Checklist

<div style="background:#e8f5e9;padding:1rem;border-radius:8px;margin:2rem 0;">
<strong>Deploy LLMs on your local machine:</strong><br/>

</div>

```dockerfile
# Recommended Alpine optimization for <8GB RAM
FROM alpine:3.19

RUN apk add \
    python3 \
    py3-numpy \
    py3-scipy \
    py3-torch
```

**Memory allocation guide:**

| Available RAM | Model Size | Optimal Config |
|---------------|------------|----------------|
| 4GB           | <7B       | `--memory 8G` |
| 8GB           | 7-13B     | `--memory 16G` |
| 12GB          | 13-30B    | `--memory 20G` |
| 16GB+         | 30B+      | `--memory 32G` |

</div>

---

<div style="background:#f5f5f5;padding:1rem;border-radius:8px;margin-top:2rem;">

### 🎓 Premium Tutorials Coming Soon

→ [Claude Code Advanced Patterns](/premium/claude-advanced) (coming in 48 hours)  
→ [GitHub Security Deep Dive](/premium/security-deep-dive)  
→ [Production Deployment Strategies](/premium/production-deployment)

*Premium tutorials include source code, production-ready scripts, and live Q&A access.*

</div>

<div style="background:#fce4ec;padding:1rem;border-radius:8px;margin-top:2rem;text-align:center;box-shadow:0 2px 8px rgba(0,0,0,0.1);">

### <strong>💡 Upgrade for Premium Access</strong><br/>
Get early access to advanced tutorials + private community:

[Upgrade to Premium →](#premium-subscription) $5/mo

<div style="font-size:0.8em;margin-top:0.5rem;color:#999;">
*New premium subscribers save 20% on first purchase!*
</div>

</div>

---

<div style="background:#e8f5e9;padding:1rem;border-radius:8px;margin-top:2rem;">

### 📧 Get Weekly Updates (Free)

Subscribe to our newsletter and get:
- New tutorial releases  
- Industry shift summaries  
- Early access notifications  

[→ Subscribe Free](#newsletter-signup)

</div>

---

<div style="font-size:0.8em;color:#777;margin-top:2rem;text-align:center;">
Last updated: April 2026 | Blog v1.2 | Powered by GitHub Pages (Free hosting)
</div>
