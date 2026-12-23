# CLAUDE.md — Prince Garg portfolio (GitHub Pages user site)

Purpose: a job-hunting portfolio. Tone: light, minimal, premium, credible — an experienced
enterprise consultant who also builds practical solutions. Not a student template.

## Hard rules (never break)
1. **Never invent** metrics, titles, dates, client names, contact details, URLs or outcomes.
   Use `[BRACKET_PLACEHOLDERS]` and record every one in `PLACEHOLDERS.md`.
2. **No secrets** in the repo or client-side code. Static site only; no API keys, ever.
   If a backend is ever needed: free tier, keys server-side, and ask the user first.
3. **Zero cost.** Ask before adding any paid service.
4. **Do not push, publish or enable GitHub Pages without asking.** Also do not commit
   until the user has previewed locally and said yes.
5. **No client names**, proprietary implementation details or customer data (NDA).

## Positioning
- Page copy (user decision, 2026-12-23, supersedes all earlier positioning): Solution Consultant |
  SaaS Implementation · Integrations · AI-Agent Delivery, with lending and decisioning as depth.
  `<title>`/OG/Twitter: "Prince Garg | Solution Consultant | SaaS Implementation, Integrations and
  AI-Agent Delivery". h1 "I turn complex business policies into working enterprise solutions."
  At-a-glance strip: 10+ enterprise SaaS go-lives / 15+ clients across 7+ countries / 4 client
  projects taken to go-live with an AI agent / 20+ credit scorecards implemented. About section is
  back (user wording). Regions allowed: India, APAC and North America (About only).
  Insurance appears ONLY in the Experience bullet about premium rules for two motor insurers.
  No IFRS 9 / PD / LGD / EAD / ECL text. No GitHub link (profile shows only old student projects).
  Contact line has no location or "open to work" wording (user is employed).
- Never on the page: client names, phone number, salary, notice period, "open to work" wording,
  names of FICO internal tools, before/after delivery times, any claim that Prince built the AI
  agent used at FICO, any claim that RuleLoom is a production system.
- Private, never on the site: compensation, notice period, company shortlist, application history.
- NOT: presales-only, sales, credit-risk manager, ML engineer/researcher, generic developer,
  or "beginner learning AI".
- Employer: FICO (user approved naming). Exact title (user confirmed): "Lead Engineer, Solution Engineering".
- Experience: FICO, Bengaluru, March 2019 – Present. Roles: Lead Engineer, Solution Engineering
  (Dec 2025 – Present); Engineer II (Dec 2022 – Nov 2025); Engineer I, Associate, Intern
  (Mar 2019 – Nov 2022). It must never look as if he has been Lead since 2019.

## Claims to avoid
No ML/data-scientist claims; no statistical credit-risk models; no deep Python claims;
no production-grade GenAI deployment; the AI project is a personal prototype; the only accuracy
figure allowed is RuleLoom's "59 of 60 synthetic test clauses", always with its scope caveat; no Product Manager/Owner experience; don't say user authored Jira stories; no enterprise cloud
architecture claims; no client names; no home address; phone number is allowed (user does not mind it in the resume), but keep it off the web page itself; never name specific
bureaus (say "credit bureau data").
Scorecards: "Implemented 20+ credit scorecards for banks and lenders" (matches the 2026-12 resume).

## Skills (no level labels such as "working knowledge", "integration level", "POC contribution")
Four cards, in order: Solution delivery; Integration & tools; Applied AI; Decisioning & lending
(exact items set by the user on 2026-12-23). No Java, Motor insurance, IFRS 9 ECL, LangChain,
LangGraph or Tableau.

## Projects (curated — do not list everything)
- **Featured: RuleLoom** — heading "RuleLoom: AI policy-to-rules prototype with human approval".
  Labels: Personal project, Live demo. Streamlit app (https://bfsi-workbench-prince.streamlit.app/)
  opens in sample mode with no sign-in; AI features need a passcode (never published). Repo is
  PRIVATE: no source link. FastAPI decision API and two read-only MCP tools exist but run locally
  only, not in the hosted demo. Tested: 59 of 60 synthetic test clauses (own small test set; one
  answer-key entry corrected after the first run). The 124 test count is retired: never show it.
- One line only: "Next: a preview of which decisions would change under new rules, and a check for
  conflicting rules."
- "How I work with AI": two groups (Delivering with AI agents / Building with AI (RuleLoom)),
  user wording only.
- Screenshots: Start and Decide, retaken from the live demo in sample mode on 2026-12-23. The Ask
  the policy image was removed (it cannot be retaken without a passcode).

## Technical decisions
- Static HTML/CSS/vanilla JS. No framework, no build step (free, nothing to leak, fast).
- Fonts self-hosted in assets/fonts (woff2) via css/fonts.css. No Google Fonts requests.
- Screenshots: WebP with PNG fallback, width/height set. OG image: assets/og-image.png (1200x630).
- Resume: assets/Prince_Garg_Resume.pdf. Until it exists the buttons show "coming soon"; script.js
  upgrades them to links automatically. Since 2026-12-23 the PDF is the client-free public version from ~/Desktop/Resume/Portfolio_public/ (it lists a phone number, which is fine in the PDF only). The older PDF that named clients is still in git history (commit cbefb4d); history not rewritten.
- SEO: canonical/OG/Twitter tags, robots.txt, sitemap.xml, base URL https://prince10181.github.io/.
- Accessibility: skip link, :focus-visible, --text-muted #55657A (5.4:1 on #F1F5F9).
- Pages excludes working notes via _config.yml (CLAUDE.md, PLACEHOLDERS.md, README.md, PORTFOLIO_STATUS.md).
- Single page: hero + at-a-glance strip, About, Project, Approach, Experience, Skills, Contact.
- OG image: a simple text card (name, "Solution Consultant", tagline) in the site fonts and colours.
- Contact: "Email me" button + copy button; address is assembled in script.js (not in page source,
  light scraper protection only). LinkedIn alongside (no GitHub for now). No form service.
- Accessibility: contrast, keyboard nav, reduced-motion. Mobile-first.
- Before publishing, no `[PLACEHOLDER]` text may remain on the live page.

## Workflow
Small steps → local preview (`python3 -m http.server 8000`) → user approves → commit.
Explain key decisions briefly. Final deliverable: placeholder checklist + publish steps.
Commits end with the attribution line required by the session reminder.

## Repo notes
Remote: github.com/prince10181/prince10181.github.io (renamed; root Pages URL works).
