# GPAISA 6.0 — AI risk management (Pengurusan Risiko AI)

Approach: define the system's function and context → identify use-case risks → assess risk level → design mitigation → ongoing monitoring, reporting, periodic reliability/resilience testing, documentation for audit and traceability. Four tiers adapted from the EU AI Act and AIGE.

## 6.1 Prohibited AI
Unacceptable: could cause serious harm to individuals, communities or societal wellbeing (privacy, discrimination, human rights).
**Examples:** untargeted building/expansion of facial-image databases from the internet or CCTV; manipulative or deceptive AI influencing choices without knowledge/consent; biased recruitment systems discriminating against women or minorities. Also named: social scoring, unauthorised biometric recognition.
**Obligations:** comply with local rules (incl. Official Secrets Act 1972, sector AI guidelines); ensure no manipulative AI, social scoring or unauthorised biometrics; align with the seven principles; transparency on functions, data and decisions; regular audits and public reports; Three Lines of Defence (operations, risk oversight, internal audit); strong data governance under PDPA; continuous monitoring.

## 6.2 High-risk AI
Large benefits but significant risk if mismanaged; sensitive areas where errors or bias seriously affect people.
**Examples:** law-enforcement identification/suspect matching (false positives, privacy, racial bias); predictive policing (biased targeting of marginalised communities); public-health AI for diagnosis or treatment (misdiagnosis from biased/incomplete data).
**Mitigation:** (1) periodic internal and external audits, benchmark checks, multi-scenario testing; (2) bias detection and reduction — representative data, fairness metrics, resampling, re-weighting, adversarial debiasing; (3) strict data protection — encryption, anonymisation, role-based access, legal compliance.

## 6.3 Limited-risk AI
Low potential for harm; no significant legal, ethical or safety implications; efficiency or non-critical support.
**Examples:** public-service chatbots with standard answers in a controlled environment; admin automation (data entry, document classification, drafting emails); data analysis for policy insight that makes no autonomous or binding decision.
**Mitigation:** (1) periodic review (quarterly/annual), benchmark comparison, cross-functional teams; (2) transparency — records of purpose, operation and changes, logs of updates, metrics and AI-influenced decisions, transparency reports where needed; (3) operator training — workshops/modules, hands-on, internal error-response guidelines.

## 6.4 Minimal-risk AI
Simplifies operations or service delivery without significant risk to people or critical decisions.
**Examples:** scheduling tools (hearings, staff shifts); AI-assisted public notifications.
**Mitigation:** (1) clear objectives and boundaries, prevent scope creep; (2) automated error detection with threshold alerts; (3) user-feedback design (e.g. "Did this answer help?").

## Classification heuristics (Claude's guidance, not in the guideline)
- Decision affects rights, liberty, benefits eligibility, health or employment of an identifiable person → at least **high**.
- Biometric identification, profiling, manipulation, social scoring → test against **prohibited** first.
- Output is a draft or suggestion always reviewed by an officer and not binding → usually **limited**.
- Internal logistics with easily corrected errors and no personal data → **minimal**.
- A public generative-AI chatbot answering citizens: limited if constrained to vetted answers; higher if it gives eligibility, legal or medical advice.
- When in doubt, assign the higher tier and say why.
