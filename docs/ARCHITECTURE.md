# Multi-Agent Architecture — Mobile Clinic Broker (A4I 2026 Challenge 5)

Interactive standalone diagram: [`docs/architecture.html`](./architecture.html)

## System Flow (`google-adk==2.7.0` · `gemini-3.6-flash` · Cloud Run)

```mermaid
flowchart LR
    U["1. Nurse / Outreach Lead\n(Spreadsheet + 4 Saturdays)"] --> R["root_agent\n(LlmAgent Coordinator)"]

    subgraph PF["2. Parallel Fan-Out (BigQuery MCP)"]
        direction TB
        GB["gather_burden\n(burden_tracts + van_need_v1)"]
        GA["gather_access\n(tract_access + care_sites + HPSA)"]
        GC["gather_context\n(12km PM2.5 + HSA disease_weekly)"]
    end

    R --> GB
    R --> GA
    R --> GC

    GB --> P["3. siting_planner\n(LlmAgent + score_and_schedule_tracts)\nBlind to Race / SVI Theme 3"]
    GA --> P
    GC --> P

    P -->|"state['candidate_plan']"| A["4. equity_auditor\n(Isolated Critic + run_equity_and_scale_audit)\nSees SVI-3 + care_sites_state"]

    A --> RT{"route_after_audit\n(No-Leakage Firewall)"}
    RT -.->|"REVISE (structural fixes only, max 2x)"| P

    subgraph OUT["5. Conflicting Output Writers (Parallel)"]
        direction TB
        W1["accountability_writer\n(Formal, hedged, 4 scales + equity table)"]
        W2["outreach_writer\n(Warm, 6th-grade EN/ES flyer · final_plan only)"]
    end

    RT -->|"APPROVE -> state['final_plan']"| W1
    RT -->|"APPROVE -> state['final_plan']"| W2
```

## Agent Roster (5 LLM Agents + 5 Deterministic `@node` Helpers)

| Component | Type | `session.state` Output Key | Role & Guardrail |
|---|---|---|---|
| `root_agent` | `LlmAgent` | `PlanRequest` JSON | Handles outreach questions & spreadsheet hunches; invokes `clinic_plan` `Workflow(timeout=120.0)` in-process (no A2A needed). |
| `gather_burden` / `gather_access` / `gather_context` | 3 parallel `@node`s | `burden_evidence`, `access_evidence`, `regional_context` | Distinct keys prevent parallel state clobbering; tags all 4 data resolutions before any LLM sees them. |
| `siting_planner` | `LlmAgent` + Python tool | `candidate_plan` | Ranks 4 Saturday stops for the van's kit (BP cuff, glucometer, NP, ~40 people/day) using `a4i_health.van_need_v1`. Blind to race/SVI-3. |
| `equity_auditor` | Isolated `LlmAgent` + Python tool | `audit_report` | Zero planner history. Catches `<3 km` clustering (e.g., adjacent Fulton tracts `13121011430` & `13121011431`), checks `care_sites_state` border clinics & PLACES 95% CIs, and runs the post-hoc SVI-3 equity audit. |
| `route_after_audit` | `@node` | `audit_history`, `audit_feedback` / `final_plan` | **No-Leakage Firewall:** strips all demographic/race metrics before sending structural fixes back to `siting_planner`. |
| `accountability_writer` | `LlmAgent` | `accountability_brief` | Formal, hedged brief covering calendar, 4-resolution limitations, and full equity audit. |
| `outreach_writer` | `LlmAgent` | `community_flyer` | Conflicting prompt (Judge Probe #3): warm 6th-grade EN/ES preventive screening flyer & SMS, blind to `audit_report`. |
