# Hosting plan: therackesgroup.com

This repo holds the one-page static site for The Rackes Group (`index.html`, `images/`, `.nojekyll`). It is plain HTML with no build step. This plan covers where the site is hosted, how `therackesgroup.com` is pointed at it from GoDaddy DNS, and how the hosting ends up in the site owner's own account.

Two paths are compared:

- **Path A: GitHub Pages** (the current setup; Pages is already turned on for this repo)
- **Path B: Railway Websites** (Railway's new static hosting, announced December 10, 2026)

## Ground rules for the handoff

- The site owner holds the hosting account and the GoDaddy account in their own name. Nothing stays in the maintainer's name after handoff.
- No recurring charges and no ongoing service from the maintainer. Work is billed one time.
- The owner is not technical, so the finished setup should need no routine care.

Both paths below can meet these rules at $0 a month. They differ in how much setup each needs at GoDaddy and how the account gets into the owner's name.

## At a glance

| | Path A: GitHub Pages | Path B: Railway Websites |
|---|---|---|
| Monthly cost | $0 from a public repo on GitHub Free | $0; static websites are free on every Railway plan, with unmetered bandwidth and requests |
| Card needed | No | No for Trial or Free; Hobby ($5/mo) and Pro need a card |
| Account the owner needs | A free GitHub account (repo transferred to it) | A free Railway account |
| Root domain (`therackesgroup.com`) at GoDaddy | Works natively with four `A` records | Can't be attached at GoDaddy; Railway needs CNAME flattening or ALIAS, which GoDaddy doesn't offer. Use GoDaddy forwarding to `www`, or move DNS to Cloudflare |
| `www` | `CNAME` to `<owner>.github.io` | `CNAME` plus a required `TXT` verification record |
| Custom domains included | Apex and `www` together, with automatic redirect between them | Free plan: one custom domain per Website. Trial: one custom domain. Hobby: two per service |
| HTTPS | Free certificate; tick **Enforce HTTPS** (can take up to 24 hours to appear) | Automatic Let's Encrypt certificate, usually within an hour of DNS |
| Deploys | Every push to `main` republishes | Connect a GitHub repo (redeploys on push) or run `railway up --website` from the CLI |
| Sleeping | No | Static websites run no container, so nothing sleeps (the sleep rule applies to Free-plan container services) |
| Limits | 1 GB site, 100 GB/month soft bandwidth, 10 builds/hour soft | 25 MiB per file, 1 GiB per release, 2,048 routing rules |
| Commercial use | GitHub says Pages is not meant as free hosting for an online business, e-commerce or SaaS | No such restriction stated in the launch post or pricing docs (Railway's terms of service not reviewed) |
| Handoff to owner | Transfer the repo to the owner's GitHub account (free), then update the `www` CNAME | Owner creates the project in their own account. Moving a project between accounts requires a paid Hobby or Pro plan on both sides, so don't build it in the maintainer's account first |
| Maturity | Long-established | Two days old at the time of writing |

## Path A: GitHub Pages

### Pros

- Already set up. Pages is enabled on this repo and the site is published, so no new platform is needed.
- GoDaddy's ordinary DNS records handle both the root domain and `www`. No forwarding or nameserver change.
- Apex and `www` redirect to each other automatically once both are set up.
- Free with no card, ever, as long as the repo stays public.

### Cons

- GitHub's terms say Pages isn't meant as free hosting for an online business. A brochure page for a consulting firm is a gray area rather than a clear violation, but it's worth knowing.
- The repo has to be public on the free plan, so everything in it (including this file) is publicly readable. With `.nojekyll` in place, Pages also serves this file at `/HOSTING.md`.
- The owner needs a GitHub account to hold the repo after handoff, which may feel unfamiliar to a non-technical owner.
- The `www` CNAME points at the GitHub account name, so it has to change when the repo moves to the owner.

### Steps

1. **Verify the domain (recommended).** In the owner's GitHub account: Settings → Pages → Add a domain. GitHub gives a `TXT` record; add it in GoDaddy DNS. This blocks domain takeover if the site is ever disabled.
2. **Transfer the repo to the owner's GitHub account** (Settings → General → Transfer ownership). Do this before the DNS cutover so the `www` CNAME only has to be set once.
3. **Add the custom domain first.** In the repo: Settings → Pages → Custom domain → `www.therackesgroup.com` → Save. GitHub commits a `CNAME` file to `main`. Pull it before the next local push.
4. **Set GoDaddy DNS** (Domain → DNS → DNS Records):

   | Type | Name | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | `<owner-github-username>.github.io` |

   Optional IPv6 (`AAAA`, name `@`): `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.

5. **Clean up GoDaddy defaults.** Delete the "Parked" `@` A record and the default `www` → `@` CNAME. Turn off domain forwarding if it's on.
6. **Turn on HTTPS.** Once DNS resolves (`dig +noall +answer therackesgroup.com`), tick **Enforce HTTPS** in Pages settings.
7. **Check** `https://therackesgroup.com` and `https://www.therackesgroup.com` both load and one redirects to the other.

## Path B: Railway Websites

### Pros

- Static sites are free on every plan, with no metering on bandwidth or requests, and no card needed on the Free plan.
- Railway's build step sees plain HTML and serves it from its CDN with no container, so there's nothing to keep awake and nothing to bill.
- The repo can stay private if the owner prefers, because the site isn't tied to GitHub's public-repo rule.
- One-click rollback to any earlier release, plus always-on DDoS protection.
- No commercial-use caveat like GitHub's.

### Cons

- **GoDaddy can't point the root domain at Railway.** Railway needs CNAME flattening or ALIAS for the apex, and its docs list GoDaddy among providers that don't support them. The workarounds are GoDaddy forwarding (below) or moving nameservers to Cloudflare, which adds a third account.
- **One custom domain per Website on the Free plan.** That means `www` only, with the root domain forwarded to it by GoDaddy.
- **Trial first.** New accounts start on a 30-day, $5 Trial. Railway's trial page says services stop when the trial ends and the owner can switch to the Free plan. Railway's pricing page says static websites are free on all plans, but it's unconfirmed whether a static Website keeps serving through that switch without the owner doing anything. Test this before relying on it.
- **New accounts may need verification.** Railway verifies accounts automatically (connecting GitHub starts it) and doesn't take verification requests.
- **Brand new.** Announced December 10, 2026, so expect changes and few community answers.
- Projects can't be moved between accounts on the Free plan, so the owner's account has to be the one that creates the project.

### Steps

1. **Owner creates a Railway account** with their own email (Free plan, no card).
2. **Deploy into the owner's account.** Either connect this GitHub repo in the Railway dashboard (redeploys on every push), or from a local copy of the repo run `railway up --website` after `railway login` as the owner. For a page that rarely changes, the CLI route avoids linking GitHub at all.
3. **Add the custom domain** `www.therackesgroup.com` to the Website in Railway. Railway shows a `CNAME` value and a `TXT` value.
4. **Set GoDaddy DNS:**

   | Type | Name | Value |
   |---|---|---|
   | CNAME | www | the value Railway shows |
   | TXT | the name Railway shows | the value Railway shows |

   Both records are required. Without the `TXT` record the domain won't verify and returns a 404.

5. **Forward the root domain.** In GoDaddy: Domain → Forwarding → forward `therackesgroup.com` to `https://www.therackesgroup.com` (permanent, 301). GoDaddy applies HTTPS to forwarding automatically, and it locks the `@` A record while forwarding is on.
6. **Wait for the certificate.** Railway issues a Let's Encrypt certificate, usually within an hour of the DNS change.
7. **Check** both `https://www.therackesgroup.com` and `https://therackesgroup.com` (which should forward).

**Alternative to step 5:** move the domain's nameservers from GoDaddy to a free Cloudflare account, which allows the root domain to point at Railway directly. This adds another account for the owner to hold, so it's only worth it if forwarding misbehaves. If Cloudflare proxying is on, set SSL/TLS to **Full** (not Full Strict).

## Recommendation

**Lowest friction: stay on GitHub Pages (Path A).**

- It's already built and published. The remaining work is a repo transfer and six DNS records that GoDaddy supports natively.
- It handles the root domain and `www` together with HTTPS and an automatic redirect. Railway at GoDaddy needs forwarding for the root domain and allows only one custom domain on the Free plan.
- It has no trial-to-free transition to watch. Railway's 30-day Trial and its possible effect on the site is the one open question that could leave a non-technical owner with a site that stops.

**When Railway is the better pick:** if the owner would rather not have a GitHub account, if the repo needs to be private, or if GitHub's commercial-use wording is a concern. In those cases, deploy with `railway up --website` from the owner's own Railway account, attach `www`, forward the root domain at GoDaddy, and confirm the site survives the end of the 30-day Trial before calling the handoff done.

## Sources

Read December 11–12, 2026.

- Railway, "Railway Websites" launch post: https://blog.railway.com/p/railway-websites
- Railway pricing plans: https://docs.railway.com/pricing/plans
- Railway free trial and Free plan: https://docs.railway.com/pricing/free-trial
- Railway custom domains: https://docs.railway.com/networking/domains/working-with-domains
- Railway project transfers: https://docs.railway.com/projects
- GitHub Pages limits and prohibited uses: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
- GitHub Pages custom domains: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages
- GitHub Pages apex and `www` records: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
- GoDaddy domain forwarding: https://www.godaddy.com/help/forward-my-domain-12123
