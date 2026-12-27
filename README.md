# Cloud & Developer Account Security Checklist (2026)

A practical, production-tested operational checklist for indie developers and small teams managing Google Workspace, Google Cloud Platform (GCP), Cloudflare edge services, and multi-provider AI API keys across regions.

---

## 1. Google Account & Workspace Hygiene

When provisioning Google accounts for GCP projects, Search Console, or OAuth integrations, unexpected security locks usually come from inconsistent login footprints rather than password leaks.

- **Enable Hardware-Backed 2FA / Passkeys**: Prefer Passkeys or an offline TOTP authenticator (Aegis, 1Password, or hardware FIDO2 keys) over SMS-only verification.
- **Maintain Clean Recovery Channels**: Always configure a separate recovery email on a different domain and store the 10 backup codes offline in an encrypted vault.
- **Consistent Network Footprint**: Avoid jumping across 4+ countries within a single session when first configuring billing, Cloud Console, or Workspace admin settings.
- **Separate Production vs. Testing Identities**: Never attach personal everyday Gmail accounts as sole owners of production GCP billing or Search Console domain properties. Always add at least two verified `siteOwner` identities for failover.

> Further reading & reference specs:
> - [Google Account & GCP Setup Guide (Google996)](https://g.705777.xyz/)
> - [Gmail 2FA & Recovery Best Practices (GmailGo)](https://ggyx.705777.xyz/)
> - [Overseas Developer Account Catalog (AccLab)](https://acc.426222.xyz/)

---

## 2. GCP IAM & Billing Safeguards

```bash
# 1. Create a dedicated service account with least privilege (never use Owner for CI/CD)
gcloud iam service-accounts create seo-indexer-bot \
  --display-name="Read-only SEO & Indexing Automation"

# 2. Restrict API keys by IP or HTTP Referrer
gcloud alpha services api-keys create \
  --display-name="prod-backend-key" \
  --api-target=service=indexing.googleapis.com
```

### Mandatory Day-1 Billing Controls
| Control | Recommended Setting | Why It Matters |
| --- | --- | --- |
| Budget Alerts | 25% / 50% / 90% / 100% | Catch runaway API loops early |
| API Quotas | Explicit per-minute cap | Prevent compromised keys from draining credits |
| Key Rotation | Every 90 days | Limit blast radius of leaked `.env` files |
| Service Account Scope | Single API scope only | Avoid lateral movement across projects |

---

## 3. Multi-Model AI API Key Management

Modern apps rarely rely on a single LLM provider. Standardize your environment variables and fallback routing:

```python
import os
import requests

PROVIDERS = [
    ("primary", os.getenv("OPENAI_BASE_URL"), os.getenv("OPENAI_API_KEY"), "gpt-4o-mini"),
    ("fallback", os.getenv("ANTHROPIC_BASE_URL"), os.getenv("ANTHROPIC_API_KEY"), "claude-3-5-haiku"),
]

def call_with_fallback(messages, timeout=20):
    last_err = None
    for name, url, key, model in PROVIDERS:
        if not (url and key):
            continue
        try:
            r = requests.post(
                f"{url.rstrip('/')}/chat/completions",
                headers={"Authorization": f"Bearer {key}", "Content-Type": "application/json"},
                json={"model": model, "messages": messages, "max_tokens": 800},
                timeout=timeout,
            )
            if r.status_code == 200:
                return r.json()
            last_err = f"{name}: HTTP {r.status_code}"
        except Exception as exc:
            last_err = f"{name}: {exc}"
    raise RuntimeError(f"All providers failed: {last_err}")
```

### Useful Cost & Subscription References
- [Multi-Model API Specs & Pricing Comparison (GPT Model Hub)](https://gpt.452555.xyz/)
- [AI & Streaming Subscription Reference (AIPass)](https://ai.686444.xyz/)
- [Cloudflare R2 & Edge Engineering Notes (CF Toolkit)](https://cf.51usdt.top/)

---

## 4. Cloudflare Edge & SEO Crawlability Checklist

1. **SSL/TLS Mode**: Always use **Full (Strict)** with Origin CA certificates — never `Flexible` (which causes redirect loops and mixed-content SEO penalties).
2. **Verify `robots.txt` vs. Managed Bot Rules**: If you enable Cloudflare AI Crawl Control, always test `curl -A "Googlebot" https://yourdomain.com/robots.txt` to confirm `User-agent: *` still allows Googlebot and includes your `Sitemap:` URL.
3. **Cache Purge on Static SEO Files**: Remember that `.txt` and `.xml` files can be cached at the edge (`CF-Cache-Status: HIT`); purge them whenever you update `robots.txt` or `sitemap.xml`.
4. **Automate Dual-Engine Discovery**: Pair Google Search Console Sitemaps with [IndexNow](https://www.indexnow.org/) so Bing, Yandex, DuckDuckGo, and ChatGPT Search pick up newly published pages within minutes.

---

## License

MIT License — feel free to fork and adapt for your team's internal DevOps runbooks.
