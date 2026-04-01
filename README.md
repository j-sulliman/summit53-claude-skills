# Summit53 Claude Code Skills

Seven AI-powered skills for sales leaders and account executives — built on the Summit53 MCP server. Run pipeline reviews, rep coaching sessions, QBRs, board decks, win/loss analysis, automated deal monitoring, and targeted re-engagement emails directly from Claude Code using live CRM data.

> **Prerequisites:** These skills require the Summit53 MCP server. Set it up first at [summit53.com/docs/mcp-setup-guide](https://www.summit53.com/docs/mcp-setup-guide).

---

## What These Skills Do

Each skill is a slash command you type in Claude Code. It pulls live data from your Summit53 CRM, synthesises it, and produces a polished output — a PPTX deck, an email draft, a coaching report, or a live digest. No copy-pasting from dashboards. No reformatting in PowerPoint. Just type the command and get the output.

---

## Skills

### `/deal-action-engine`
**For:** Account Executives  
**Output:** Gmail drafts + CRM activity logs

Turn your weekly action plan into drafted re-engagement emails in one command. For each at-risk deal, the skill diagnoses the specific blocker — Paper Process stalled, Champion fading, Decision Criteria shifted — using MEDDPIC framework gaps and deal notes. Then it writes a tailored email that addresses the actual obstacle, not a generic check-in. Two variants per deal: direct and softer. Creates Gmail drafts and logs the action back to your CRM.

**Say things like:**
- `Act on my action plan`
- `Draft re-engagement emails for stalled deals`
- `Help me re-engage Acme Corp`
- `What should I actually send to the deals going dark`

---

### `/deal-review-prep`
**For:** Sales Managers, Account Executives  
**Output:** PPTX deck (10 slides)

Generate a coaching-ready deal review deck for any opportunity in seconds. Pulls qualification scores across MEDDPIC, BANT, and SPICED frameworks, risk heatmap data, account execution health, deal narrative from notes, and recent activity. Assembles everything into a polished presentation with specific coaching questions mapped to each gap — everything you need for a 5–10 minute pipeline review conversation.

**Say things like:**
- `Deal review prep for the Acme Corp deal`
- `Prep me for pipeline review on opportunity #138`
- `How healthy is the Southern Bank deal`
- `Should I be worried about the TechCo renewal`

---

### `/qbr-generator`
**For:** Revenue Leaders, Sales Managers  
**Output:** PPTX deck (11 slides) or DOCX document

Build a complete Quarterly Business Review in one command. Pulls live data across revenue performance, ARR growth, pipeline health, risk distribution, account portfolio, engagement gaps, and action plan. Synthesises it into a narrative-driven deck with quarter-over-quarter comparisons, benchmark context, and clear next steps. Supports exec and board audiences.

**Say things like:**
- `Generate my Q1 QBR deck`
- `Pull together the numbers for this quarter`
- `Build my quarterly review presentation`
- `I need a revenue review for the leadership meeting`

---

### `/investor-revenue-report`
**For:** Founders, CROs, Revenue Leaders  
**Output:** PPTX deck (7 slides)

Produce an investor-ready revenue intelligence report directly from your CRM. Covers ARR and growth metrics, revenue mix (new vs expansion vs renewal), pipeline and forecast health, risk summary with concentration analysis, and a forward outlook — all benchmarked against industry standards so investors can contextualise performance at a glance. Shorter and more narrative-driven than a QBR; designed for board meetings and fundraise updates.

**Say things like:**
- `Build my board deck`
- `Investor update with revenue data`
- `Prep the numbers for the board`
- `I need a revenue deck for my board meeting`

---

### `/rep-coaching-report`
**For:** Sales Managers  
**Output:** PPTX deck (10 slides)

Generate a 1:1-ready coaching deck for any sales rep. Pulls their full pipeline, deal risk scores, MEDDPIC framework gaps across all deals, activity patterns, deal drag and staleness data, and deal narratives from notes. Synthesises recurring patterns — which framework elements are consistently weak, which deals are stalled, where engagement has dropped — into 3–5 specific, evidence-backed coaching recommendations. Designed for a 20-minute coaching conversation.

**Say things like:**
- `Coaching report for Sarah`
- `Prep for my 1:1 with Marcus`
- `How is the enterprise team performing`
- `What should I coach Alex on this week`

---

### `/revenue-monitor`
**For:** Revenue Leaders, Sales Operations  
**Output:** Weekly digest + CRM alert notes

A continuous intelligence system that watches your CRM and tells you what changed — before you have to look. Runs weekly snapshots, compares against four weeks prior, and surfaces meaningful changes: deals that went dark, health scores that dropped, forecast confidence shifts, accounts that moved into at-risk. Writes alert notes directly onto affected deals in the CRM so reps see them in context. Pairs with the Claude Code scheduler for fully automated weekly monitoring.

**Say things like:**
- `Monitor my deals`
- `What changed this month in the pipeline`
- `Set up pipeline alerts`
- `Are any deals getting worse`
- `Pipeline drift report`

---

### `/win-loss-analysis`
**For:** Sales Leaders, Enablement  
**Output:** PPTX deck (11 slides)

Analyse your closed deals to find what actually separates wins from losses. Compares framework scores (MEDDPIC, BANT, SPICED) on won vs lost deals, surfaces the specific elements with the largest predictive gaps, identifies recurring risk factor patterns, and mines deal notes for qualitative themes — what language appears in won deal notes, which competitors appear in losses, what objections stalled and killed deals. Produces 5–7 specific, evidence-backed process recommendations.

**Say things like:**
- `Win/loss analysis for last 12 months`
- `Why are we losing deals`
- `What do our wins have in common`
- `Help me understand our win rate`
- `What should we change about our sales process`

---

## Installation

### Step 1: Set Up the Summit53 MCP Server

All seven skills connect to Summit53's MCP server to pull live CRM data. Before installing the skills, configure the MCP server in Claude Desktop:

Follow the setup guide at [summit53.com/docs/mcp-setup-guide](https://www.summit53.com/docs/mcp-setup-guide).

This will add the Summit53 MCP server to your Claude Desktop configuration and authenticate it with your CRM.

### Step 2: Install the Skills

Skills are installed by placing `.skill` files in your Claude Code skills directory.

**On macOS:**
```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.claude/skills

# Copy all skill files
cp *.skill ~/.claude/skills/
```

**On Windows:**
```powershell
# Create the skills directory if it doesn't exist
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills"

# Copy all skill files
Copy-Item *.skill "$env:USERPROFILE\.claude\skills\"
```

### Step 3: Verify Installation

Open Claude Code (desktop app or CLI) and type `/` to see available commands. You should see the Summit53 skills listed:

```
/deal-action-engine
/deal-review-prep
/investor-revenue-report
/qbr-generator
/rep-coaching-report
/revenue-monitor
/win-loss-analysis
```

If they don't appear, restart Claude Code and check that the `.skill` files are in `~/.claude/skills/`.

---

## Usage Tips

**Most skills accept natural language.** You don't need to use the exact slash command — just describe what you want. The trigger phrases listed under each skill are examples of what will activate it automatically.

**Presentation skills output PPTX files.** The QBR, deal review, investor report, rep coaching, and win/loss skills generate PowerPoint files saved to your outputs folder. They use PptxGenJS and are fully editable in PowerPoint after generation.

**Deal Action Engine creates Gmail drafts.** Re-engagement emails are created as drafts in Gmail — review and send them yourself. The skill does not send email automatically.

**Revenue Monitor pairs with scheduling.** For hands-free weekly monitoring, pair the `/revenue-monitor` skill with the `/schedule` skill to run it automatically every Monday morning and email you the digest.

**Framework intelligence requires data.** Skills that analyse MEDDPIC, BANT, and SPICED scores need those frameworks to be populated in your Summit53 CRM. The more deal notes and framework data in your CRM, the richer the output.

---

## Requirements

- [Claude Code](https://claude.ai/code) (desktop app or CLI) — version 1.0 or later
- Summit53 MCP server configured and authenticated ([setup guide](https://www.summit53.com/docs/mcp-setup-guide))
- Gmail MCP configured (required for Deal Action Engine email drafting)
- Node.js 18+ (required for PPTX generation in presentation skills)

---

## About Summit53

Summit53 is revenue intelligence software for B2B sales teams. It connects to your CRM, scores deals using qualification frameworks, monitors pipeline health, and surfaces the insights your team needs to close more revenue.

[summit53.com](https://www.summit53.com) · [Docs](https://www.summit53.com/docs) · [MCP Setup Guide](https://www.summit53.com/docs/mcp-setup-guide)
