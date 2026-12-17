---
name: gpaisa-malaysia-public-sector-ai
description: Apply Malaysia's official Garis Panduan Pengadaptasian Kecerdasan Buatan (AI) Sektor Awam (GPAISA, JDN with MDEC, Feb 2025) — the public-sector AI adoption guideline. Use whenever the user asks about AI use in Malaysian government agencies, ministries, state governments, local authorities, statutory bodies, public universities (IPTA) or public hospitals; wants an AI project proposal, concept paper or kertas cadangan checked for compliance; asks which Malaysian laws or circulars apply to an AI system; needs an AI risk tier (prohibited/high/limited/minimal); wants the seven AI ethics principles (Tujuh Prinsip Etika AI) applied; or wants to prepare for the GPAISA self-assessment (Penilaian Kendiri). Trigger even if the user only says "JDN AI guideline", "garis panduan AI kerajaan", "GPAISA", "AI policy for my agency/university", or asks how to roll out ChatGPT/LLM tools in a Malaysian public organisation.
---

# GPAISA — Malaysian Public Sector AI Adoption Guideline

Official title: *Garis Panduan Pengadaptasian Kecerdasan Buatan (AI) Sektor Awam*. Publisher: Jabatan Digital Negara (JDN, Bahagian Perundingan Digital) with MDEC. Launched 27 Feb 2025; ~158 pages; ISBN 978-983-9827-58-3.

- Web version (chapter flipbooks): https://www.jdn.gov.my/garis-panduan-pengadaptasian-ai-sektor-awam/
- Full PDF: https://dasar.jdn.gov.my/search-d/download-file/380/1974dc043923c87497e040acd0a23d38
- Online self-assessment tool: https://gpaisa.jdn.gov.my

It is guidance, not an Act. It complements the national AIGE (National Guidelines on AI Governance and Ethics) and must be read together with existing rules (Arahan Keselamatan, KRISA, PPrISA, MyGovEA, cloud policy, data circulars).

## Structure (use these names when citing)

| Part | Chapter | Topic | Reference file |
|---|---|---|---|
| — | Prakata, Pengenalan | Forewords, objectives, scope | `references/chapters.md` |
| Bahagian 1 | 1.0 | Definition of AI, types, components, lifecycle | `references/chapters.md` |
| Bahagian 1 | 2.0 | Compliance with laws and policies | `references/laws-and-policies.md` |
| Bahagian 2 | 3.0 | Seven AI ethics principles | `references/ethics-principles.md` |
| Bahagian 3 | 4.0 | Roles of AI actors | `references/chapters.md` |
| Bahagian 3 | 5.0 | Procedure: 6 project steps, 8 adoption requirements | `references/adoption-procedure.md` |
| Bahagian 3 | 6.0 | Risk management: 4 risk tiers | `references/risk-tiers.md` |
| Bahagian 4 | Lampiran 1–3 | Global & Malaysian use cases; self-assessment | `references/use-cases.md`, `references/self-assessment.md` |

Read only the reference file(s) the task needs. Note: the web pages number chapters "Bab 1–6", while the PDF numbers sections 1.0–6.0; they line up one-to-one.

## Tasks this skill supports

**1. Explain or summarise the guideline.** Use `references/chapters.md` for the overview, then the topic file. Keep it in the user's language (English or Bahasa Melayu); keep official Malay terms in brackets so readers can find them in the source.

**2. Review an AI project proposal or concept paper.** Work through it in this order, because each step depends on the one before:
1. Identify the AI actor roles involved (developer, implementer, policymaker, infrastructure provider, consultant, user) — Chapter 4.
2. Classify the risk tier from the use case and context — `references/risk-tiers.md`. Say which tier and why; if it sits between tiers, pick the higher one and explain.
3. Check the proposal has what Step 3 "Cadangan" of Chapter 5.1 requires (problem, options, resources, legal/policy/ethics risk checklist with mitigation, expected outcomes, data sources).
4. Check the 8 adoption requirements (5.2) — mark each met / partly / missing.
5. Map applicable Acts and circulars — `references/laws-and-policies.md`. Personal data → PDPA; classified information → Official Secrets Act 1972 and Arahan Keselamatan; cloud → cloud policy; cross-agency data → data-sharing policy; critical systems → Cyber Security Act 2024.
6. Walk the seven principles — `references/ethics-principles.md`.
7. Produce a gap table: item, guideline section, status, recommended fix.

**3. Risk-tier classification.** Use `references/risk-tiers.md`. Give the tier, the closest example from the guideline, and the tier's mitigation strategies tailored to the system.

**4. Self-assessment preparation.** Use `references/self-assessment.md` to explain Parts A/B/C, question counts and score bands, and help the user gather evidence per principle. Point them to gpaisa.jdn.gov.my for the official questionnaire; do not invent the exact question wording.

**5. Draft agency/university AI policy text aligned to GPAISA.** Anchor each clause to a guideline section, and add the relevant Act where one applies.

## Accuracy rules (why they matter)

These outputs may go into official submissions, so a wrong citation can embarrass the user or misstate the law.

- Cite the guideline section number (e.g. "GPAISA 6.2") for every requirement you attribute to it.
- The guideline does **not** contain: a data-classification scheme for AI, specific do's and don'ts for staff using public generative-AI tools, or a formal approval body for AI projects (approval is management sign-off of the proposal, 5.1 step 3, plus the usual ICT technical-approval and monitoring route under the 2024 circular letter No. 7 cited in GPAISA 2.2.2). If the user asks for these, say the guideline doesn't specify them, then point to the instruments that do (Arahan Keselamatan for classified material, PDPA, the agency's own ICT policy) and label any further advice as your own suggestion.
- Laws change. Before stating penalties or current legal status (e.g. PDPA amendments 2024, Akta Perkongsian Data 2025 [Akta 864], any new AI law), check with a web search if available.
- Where this skill's summary may be imprecise (flagged in the reference files), recommend checking the PDF page.

## Output conventions

- Default output for a review: short verdict paragraph, then a gap table, then prioritised actions.
- For Malaysian civil-service readers, offer a Bahasa Melayu version if the user wrote in English and the output is for an agency submission.
