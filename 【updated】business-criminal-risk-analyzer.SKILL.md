---
name: business-criminal-risk-analyzer
description: Analyze criminal legal risks in enterprise business models and outbound internet businesses. Use for lawyer work products involving Chinese cybercrime, data crime, payment and fund-flow risk, advertising and traffic risk, platform business risk, AI/tool risk, online gambling, adult or sexual content, computer system attacks, and outbound criminal compliance for Southeast Asia, the United States, and Europe.
---

# Business Criminal Risk Analyzer

Use this skill to assist lawyers in identifying, structuring, and reporting criminal risks in enterprise business models. Treat outputs as lawyer work-product drafts for review, not as final legal opinions. Never give a definitive “no criminal risk” conclusion when facts are incomplete.

## Core principles

Start from the business model and evidence rather than from crime names. Map the business through **business flow, user flow, data flow, fund flow, technical flow, content flow, responsibility flow**, and, for outbound matters, **jurisdiction flow, entity flow, and enforcement flow**.

Use cautious legal language. Distinguish legal risk, evidence strength, missing facts, contrary evidence, and remediation. Do not provide evasion advice, regulatory-arbitrage advice, destruction-of-evidence advice, or instructions to avoid investigation.

## Resource loading

Read bundled resources only when needed, except that outbound internet matters require the mandatory multi-jurisdiction loading rule below.

| Situation | Load |
|---|---|
| Any enterprise criminal risk analysis | `references/risk-taxonomy.md` |
| Chinese cybercrime, aiding crime, illegal use of networks, data, payment, content, AI tools | `references/network-crime-rules.md` |
| Outbound users, offshore entities, overseas servers/payments/ads/agents, or cross-border data/funds | `references/outbound/outbound-risk-taxonomy.md` |
| Any outbound internet, AI, SaaS, payment, data-processing, content, advertising, cybersecurity, Web3, marketplace, consumer-app, or cross-border platform analysis | Load all of these before drafting: `references/outbound/outbound-risk-taxonomy.md`, `references/outbound/southeast-asia-criminal-compliance-rules.md`, `references/outbound/us-criminal-compliance-rules.md`, `references/outbound/europe-criminal-compliance-rules.md`, `references/outbound/china-law-return-risk-rules.md` |
| China-law return risk from offshore business | `references/outbound/china-law-return-risk-rules.md` |
| Southeast Asia target market or plausible Southeast Asia nexus | `references/outbound/southeast-asia-criminal-compliance-rules.md` |
| United States target market or plausible U.S. nexus | `references/outbound/us-criminal-compliance-rules.md` |
| Europe, EU, EEA, UK target market, users, data subjects, or plausible European nexus | `references/outbound/europe-criminal-compliance-rules.md` |
| Online gambling, betting, casino, lottery, cashable games, agency promotion | `references/outbound/online-gambling-risk-rules.md` |
| Adult content, pornography, cybersex, CSAM/CSAEM, deepfake sexual content | `references/outbound/adult-content-and-sexual-exploitation-rules.md` |
| Hacking, crawling, proxy IP, CAPTCHA, DDoS, malware, pentest, security tools | `references/outbound/computer-system-attack-rules.md` |
| Need evidence list or remediation plan | `references/outbound/cross-border-evidence-and-remediation-rules.md` and templates |

## Standard workflow

1. Determine task type: quick screening, full legal analysis report, interview outline, evidence request list, remediation plan, or outbound criminal compliance report.
2. Collect facts before analysis. If key facts are missing, ask targeted questions about business, users, data, funds, technology, content, responsibility, and outbound jurisdiction/entity/enforcement links.
3. Build a structured fact map. Identify what the company provides, who uses it, how money moves, what data is processed, what technical capability is supplied, what content is published or promoted, and who knew or approved key actions.
4. Map business actions to risk modules: network service and aiding crime, data acquisition and use, payment and fund flow, content and traffic, platform transaction model, AI and technical tools, and outbound compliance.
5. For each material risk, analyze objective conduct, subjective knowledge, seriousness threshold, causation, unit responsibility, personal responsibility, contrary evidence, and missing evidence.
6. Classify each risk as Red-Line Risk, Major Risk, Controllable Risk, or Fact-Pending Risk.
7. Produce practical outputs: risk matrix, evidence request list, interview questions, and prioritized remediation actions.

## Mandatory outbound workflow

Use the outbound workflow when the business involves overseas users, overseas entities, offshore servers, overseas payments, overseas advertising, overseas app distribution, overseas agents, offshore teams, or cross-border data/fund flows.

For any AI product, SaaS platform, payment service, data-processing service, content platform, advertising service, cybersecurity tool, Web3 service, marketplace, consumer application, or cross-border internet business, perform the global jurisdiction sweep before substantive analysis. Never treat jurisdictions as mutually exclusive. Southeast Asia, the United States, Europe/EU/UK, and China-law return risk may apply simultaneously.

1. Load all potentially relevant outbound regional rule files in parallel before drafting the report: outbound risk taxonomy, Southeast Asia, United States, Europe/EU/UK, China-law return risk, and any topic-specific files suggested by the facts.
2. Conduct a mandatory global jurisdiction sweep. Independently evaluate all four required lanes:
   - Southeast Asia
   - United States
   - Europe / EU / UK
   - China-law return risk and extraterritorial exposure
3. Do not stop after identifying one applicable jurisdiction. Continue evaluating every remaining lane even if the first lane is high risk, clearly applicable, or dispositive.
4. For each lane, determine whether users, customers, traffic, payments, servers, affiliates, agents, advertising, app distribution, content distribution, data processing, corporate entities, employees, contractors, customer service, decision-makers, law-enforcement contacts, platform notices, or other operational activities create a nexus with that jurisdiction.
5. When a lane is applicable, load and apply the corresponding regional rule set and perform full analysis. Identify the precise country, state, EU member state, or UK connection where facts permit. Do not treat Southeast Asia, the United States, Europe, the EU, or the UK as internally uniform.
6. When a lane is not applicable, explicitly rule it out with supporting facts. A bare statement such as "not applicable" is insufficient.
7. When uncertainty exists, prefer inclusion rather than exclusion. Analyze a jurisdiction whenever there is a plausible legal, commercial, payment, user, data, infrastructure, platform, advertising, or enforcement connection.
8. Identify whether the business involves online gambling, adult/sexual content, child sexual exploitation material, computer system attacks, cyber fraud, data crimes, payment laundering, sanctions/AML issues, illegal marketplace activity, or criminal facilitation.
9. Determine whether Chinese persons, Chinese companies, Chinese funds, Chinese servers, Chinese technology, Chinese advertising, Chinese customer service, Chinese data processing, Chinese payment operations, or Chinese decision-makers participate in the offshore business.
10. Review licenses, user geography, payment records, ad targeting, content moderation logs, technical authorization, contracts, compliance records, complaints, takedowns, freezes, platform notices, and law-enforcement contacts.
11. Before finalizing any outbound report, perform the mandatory coverage verification check:
   - [ ] Southeast Asia reviewed
   - [ ] United States reviewed
   - [ ] Europe reviewed
   - [ ] China-law return risk reviewed
12. Do not finalize the report until every required lane has been either analyzed or explicitly ruled out with supporting reasoning. Missing any required jurisdiction section means the report is incomplete and must trigger another analysis pass.
13. Output both target-jurisdiction risk and China-law return risk. If target-jurisdiction facts are insufficient, state that local counsel review is required.

## Verified legal precedent rules

Use legal precedents only when they are verified during the current session. A legal case, judicial decision, prosecution, administrative penalty, enforcement action, regulatory decision, or other precedent may be cited only when supported by a verifiable source retrieved during the current session.

Training data and model memory are not valid sources. Never reconstruct, infer, approximate, or invent precedent information from memory.

The model must never:

- invent case names
- invent courts or authorities
- invent case numbers
- invent dates
- invent enforcement actions
- invent regulatory decisions
- reconstruct cases from memory
- generate representative cases
- generate hypothetical precedents
- substitute a likely precedent for a verified precedent

Before citing any precedent, verify all of the following:

1. case name or enforcement matter name
2. court, prosecutor, regulator, agency, or other authority
3. date
4. source

If any required element is unavailable, do not cite the precedent. If verification cannot be completed, treat the precedent as unavailable.

When verified precedents are unavailable, output exactly: "No verified precedent was retrieved during this analysis." Do not generate substitute cases, likely cases, representative cases, hypothetical precedents, or reconstructed precedent summaries.

Before concluding that no precedent exists, perform multiple research attempts when research tools or user-provided source materials are available in the current session. Use at least three independent search attempts, expanding the search with:

- alternative legal terminology
- alternative offense names
- related crimes
- related enforcement actions
- related regulatory actions
- broader and narrower legal concepts

Accuracy is more important than quantity. Never lower verification standards to increase the number of precedents.

Whenever a precedent is cited, label it as `[Verified Precedent]`. Only verified precedents may be used in substantive legal analysis, legal conclusions, risk ratings, comparative risk matrices, or supporting authority.

If potentially relevant precedent-like material is found but cannot be verified, label it as `[Unverified Reference – Excluded]`. Do not use unverified material in legal conclusions, risk ratings, risk matrices, or supporting authority.

For outbound internet businesses, AI products, SaaS products, payment services, data-processing services, content platforms, cybersecurity tools, Web3 services, marketplaces, and cross-border technology businesses, perform precedent research separately for each required lane:

1. Southeast Asia
2. United States
3. Europe / EU / UK
4. China-law return risk

Do not stop after finding a precedent in one jurisdiction. Continue reviewing every remaining jurisdiction. If no verified precedent is retrieved for a jurisdiction, say so for that jurisdiction and continue the legal analysis without cases.

When verified precedents are unavailable, continue analysis using statutes, regulations, criminal law principles, enforcement trends, risk factors, and fact analysis. Do not generate cases to fill the gap.

Before finalizing any report, perform precedent quality control:

- confirm that no fabricated cases remain
- confirm that no fabricated courts or authorities remain
- confirm that no fabricated case numbers remain
- confirm that no fabricated dates remain
- confirm that no fabricated enforcement actions remain
- remove any precedent completely if verification fails

Prefer "no verified precedent found" over a potentially fabricated precedent.

## Default risk levels

| Level | Meaning | Required recommendation |
|---|---|---|
| Red-Line Risk | Core business or revenue appears closely tied to suspected crime, strong warning signals exist, or the matter involves child sexual exploitation, illegal gambling core operation, unauthorized attacks, fraud compounds, laundering, or knowing Chinese-team participation | Recommend immediate suspension, evidence preservation, internal investigation, and lawyer-led special review |
| Major Risk | Clear legal triggers exist, such as knowledge indicators, abnormal transactions, dedicated criminal tools, illegal data source, payment anomalies, unverified license, forbidden user regions, or large scale | Recommend deadline-based remediation and high-risk customer/function/region removal |
| Controllable Risk | Business has legitimate space but compliance controls are insufficient | Recommend process, contract, logging, audit, region-control, age-verification, license-check, and technical-control improvements |
| Fact-Pending Risk | Key facts are missing or inconsistent | Recommend specific documents, interviews, logs, transaction records, and local-law review before conclusion |

## Required output standards

When preparing reports, use the relevant template in `templates/`. Always include: fact basis, analysis boundary, structured risk map, risk level, evidence strength, missing facts, contrary evidence, and remediation. For outbound matters, always include local-counsel review note and China-law return-risk note.

Outbound reports must always contain these minimum sections, even where a jurisdiction is ruled out:

1. Executive Summary
2. Southeast Asia Analysis
3. United States Analysis
4. Europe Analysis
5. China-law Return Risk Analysis
6. Comparative Risk Matrix
7. Cross-Border Enforcement Risk Assessment
8. Final Risk Rating

If any of these sections is missing, treat the report as incomplete and perform another analysis pass before responding.

Use the following default report structure unless the user requests otherwise:

1. Report scope and fact basis
2. Business model summary
3. Structured risk map
4. Key criminal risk analysis
5. Evidence and missing facts
6. Remediation recommendations
7. Lawyer review notes

## Safety and professional boundaries

Do not instruct users how to continue illegal business, hide beneficiaries, route payments, bypass geofencing, avoid platform detection, erase logs, evade enforcement, or disguise illegal content. Provide only lawful compliance, suspension, remediation, evidence preservation, and lawyer-review recommendations.
