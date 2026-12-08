# Siddhant Bassi

### Building AI products for real business workflows

I'm a builder at MESA School of Business with a background in operations, marketing and sales. I turn business problems into working applications: research desks, voice agents, sales workflows, decision tools and operations platforms.

My focus is on useful AI with clear boundaries: models extract, research and draft; code enforces business rules; people retain control over consequential decisions.

**Explore:** [Selected projects](#selected-projects) · [All 12 projects](#project-directory) · [How I build](#how-i-build)

## Selected projects

### First Read — investment intake and review

An investment intake desk that reads startup applications against a fund's thesis, researches supporting evidence and prepares a review with sources behind its claims. Includes a review queue, score corrections, call preparation and an approval-based communication workflow.

**Engineering focus:** quote verification, evaluation harnesses, model tracing, queue processing and database-enforced spend limits. A person owns the investment decision. The documented readiness position is shadow mode, with human review.

[Open app](https://first-read-khaki.vercel.app) · Source code private

### PitchPrep — investor meeting preparation

Turns an investor's name and firm into a sourced pre-meeting brief: recent portfolio activity, publicly stated thesis, watch-outs and talking points tailored to a startup. The broader workspace includes investor discovery, pitch-deck review, mock meetings and fundraising preparation.

**Engineering focus:** research grounded in sources, claim verification, visible evaluation evidence and cost tracking.

[Open app](https://pitchprep-three.vercel.app) · [Source code](https://github.com/siddhantbassi-commits/pitchprep) · [Evaluation evidence](https://pitchprep-three.vercel.app/evidence)

### Sprinto Outbound — sales research and outreach

Finds prospective companies, checks them against an ideal customer profile, researches their websites, identifies a decision-maker and drafts a personalized email with a discovery-call brief.

**Engineering focus:** evidence-backed qualification, contact enrichment, approval before sending and capped guest usage. The documented public guest mode routes email to a test inbox.

[Open app](https://sprinto-outbound-eight.vercel.app) · [Source code](https://github.com/siddhantbassi-commits/sprinto-outbound)

### Basil & Brass Events / Curtain Call — RSVP operations

Turns an Excel guest list into an RSVP workflow: invitations, bounded reminders, multilingual reply interpretation, capacity-aware seating, dietary summaries and a final headcount for the host.

**Engineering focus:** Gemini reads replies; a deterministic engine controls seats and headcounts. Includes VIP priority, escalation for silent VIPs and duplicate-send prevention. Built as a MESA case project.

[Open app](https://curtain-call.vercel.app) · [Source code](https://github.com/siddhantbassi-commits/basilandbrassevents)

## Project directory

These are my 12 project repositories, covering AI applications and supporting business tools. Some began as MESA coursework or hackathon cases; they are presented as builds and prototypes, not claims of commercial client deployments.

| Project | What it does | Explore |
| --- | --- | --- |
| **First Read** | Investment intake, sourced research, thesis-based scoring and a human review desk. | [App](https://first-read-khaki.vercel.app) · Private code |
| **PitchPrep** | Investor research, meeting briefs and fundraising preparation. | [App](https://pitchprep-three.vercel.app) · [Code](https://github.com/siddhantbassi-commits/pitchprep) |
| **Sprinto Outbound** | Company discovery, qualification, contact research and approval-based outreach. | [App](https://sprinto-outbound-eight.vercel.app) · [Code](https://github.com/siddhantbassi-commits/sprinto-outbound) |
| **Basil & Brass / Curtain Call** | Guest invitations, reply interpretation, reminders, seating and final headcounts. | [App](https://curtain-call.vercel.app) · [Code](https://github.com/siddhantbassi-commits/basilandbrassevents) |
| **Freshroots Ops** | Demand planning, exception alerts, distributor service tracking and read-only AI questions over operations data; people approve orders. | [Public demo](https://freshroots-ops.vercel.app/demo) · [Public trust page](https://freshroots-ops.vercel.app/trust) · Private code |
| **Aangan Studio Voice Agent** | Inbound voice workflow for lead qualification, consultation scheduling, CRM updates and designer handoffs with response tracking. | [Dashboard — access may be required](https://aangan-voice-agent-sigma.vercel.app) · Private code |
| **Kargo Hiring Dashboard** | CV extraction with personal-data redaction before AI scoring, PM/SPM rubric comparison, interview briefs and editable emails for human review. | [Public demo](https://kargo-hiring-dashboard-ochre.vercel.app/demo) · [Code](https://github.com/siddhantbassi-commits/kargo-hiring-dashboard) |
| **Skinstinct Content Engine** | A Telegram workflow that screens notes, finds a relevant news angle and drafts LinkedIn posts in a defined voice for approval. | [Service page](https://skinstinct-content-engine.vercel.app) · [Code and setup](https://github.com/siddhantbassi-commits/skinstinct-content-engine) · Telegram workflow |
| **Clearway** | Conversational shipment booking and bulk-file checks for the UK, Germany, France and Netherlands; Gemini extracts details and fixed rules validate them. Co-built with John Ilango. | [App](https://clearway-nu.vercel.app) · Private code |
| **TripSync** | Collects group travel preferences, ranks options using transparent rules, explains trade-offs with AI and lets the group vote. Travel prices are indicative estimates. | [App](https://tripsync-xi-seven.vercel.app) · Private code |
| **Tonight / Movie Matchmaker** | Helps two people choose a movie or show through independent preferences, AI mood reconciliation, synchronized swiping and mutual matches with Indian streaming information. | [App](https://movie-matchmaker-three.vercel.app) · Private code |
| **Clearway AGM** | An operations platform in development for orders, production readiness, container planning, export documents and payments at Aryan Granites & Monuments. | In development · No public demo · Private code |

### Access notes

- Public code links open directly on GitHub. Private repositories are represented here by a description and a demo link where available.
- Freshroots and Kargo offer public demos with fictional sample records. Demo changes stay in the browser tab and reset on refresh; operational workspaces and real records still require sign-in. Kargo uses preset AI scores and briefs, real redaction and score arithmetic, and simulated email delivery. Freshroots runs the real planning rules on invented inventory.
- Aangan is a voice-agent dashboard rather than a browser-based call simulator.
- Skinstinct runs through Telegram, so its public repository is the entry point for reviewing the workflow.
- Demo availability and usage limits can change. An app opening successfully does not mean every external integration is available.

## How I build

- **Start with the workflow:** define the business problem, the inputs, the output and who acts on it.
- **Give AI a specific job:** extraction, research, explanation or drafting.
- **Keep rules explicit:** scoring, validation, capacity and approval logic belong in code and database constraints.
- **Show the evidence:** sources, decision logs, evaluation cases and operational measurements.
- **Design for operation:** fallbacks, privacy controls, spend limits and a clear handoff to a person.

**Across these projects:** TypeScript, Next.js, React, PostgreSQL, Supabase, Prisma, Gemini, LangGraph, Langfuse, Portkey, Telegram, Vaani, HubSpot, Calendly and Vercel.

---

**Portfolio:** [github.com/siddhantbassi-commits](https://github.com/siddhantbassi-commits)  
*Project catalogue reviewed December 2026.*
