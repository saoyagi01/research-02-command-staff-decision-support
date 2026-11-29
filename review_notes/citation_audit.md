# Citation Audit (working)

## Audit status

**Not complete.** The manuscript now cites ten sources: FM 6-0 (bounded doctrinal passages) and nine sources checked in a preliminary review (ledger below; details in `literature_review/preliminary_review.md`). Only claims in the ledger have been checked against the text read; none of these checks is a full-article audit. Core organization-theory sources (e.g., Aghion & Tirole 1997; Galbraith 1974; Malone & Crowston 1994; Mintzberg et al. 1976; Langley 1999) remain unread and uncited. The Army Publishing Directorate catalog record and a final citation-to-reference consistency check remain pending.

## Checks required for each reference

| Check | Status |
|---|---|
| Author, year, title, date, and source URL | FM 6-0 title, base date, changes, and cited source copy checked; APD catalog record pending |
| Primary source examined, not only a secondary citation | FM 6-0 copy examined directly |
| Exact claim and page/section recorded | Paras. 1-3, 1-15, and 1-43 with printed page references recorded below |
| Study type and evidence strength represented accurately | Cited source is identified as Army doctrine; claim is bounded to that doctrine |
| Citation appears in text and reference list consistently | Final consistency pass pending |
| Military source is used only for bounded functional/historical claims | Intended limitation stated; verify after final copyedit |
| PMO / Agile CoE claims distinguish scholarship from practice guidance | Manuscript makes no empirical claims about their functions or effects |

## Candidate-pool metadata / abstract checks (not manuscript citations)

- Crossref returned metadata and abstracts for Hobbs & Aubry (2007), Malone & Crowston (1994), Moe et al. (2021), and Lambert & Newman (2023).
- Crossref returned bibliographic metadata for Aghion & Tirole (1997) and van Manen & van Vliet (2014).
- These checks establish bibliographic records and provide abstract-level context only; none substitutes for full-text, page-level verification.
- An official U.S. Army page for a 2015 Mission Command practitioner article was readable. It is not primary staff doctrine.
- An Army Garrison-hosted FM 6-0 PDF copy was examined. Its base date is 5 May 2014; front matter includes Change 1 dated 11 May 2015 and Change 2 dated 22 April 2016. Direct text supports narrowly bounded claims at paras. 1-3 (p. 1-1), 1-15 (p. 1-3), and 1-43 (p. 1-7); the Army Publishing Directorate catalog record remains unverified.
- Supplied URLs for the NCO Journal article, CJCS Guide 3130 PDF, and PMI Disciplined Agile CoE page returned HTTP 403 in this session; no claims are based on their inaccessible contents.
- Collier (2011), “Understanding Process Tracing”: the first half of the Cambridge article was read (descriptive and causal inference sections); the remainder was not. It is now cited in the manuscript only for the claims in the ledger below.

## Sources requiring immediate full-text review

- Hobbs & Aubry (2007): PMO function heterogeneity and study design.
- Galbraith (1974), Aghion & Tirole (1997), Malone & Crowston (1994), Mintzberg et al. (1976), Langley (1999): unread because of paywalls, CAPTCHA, or rate limiting; needed for design decisions D1, D2, D5, D9 (see `literature_review/preliminary_review.md`). Jensen & Meckling (1995) and van Manen & van Vliet (2014) remain unread leads.
- Core works on decision logs, RAPID-type methods, Costello (2012), SPIRIT 2013, Hayes & Krippendorff (2007), and organizational research ethics: identify through the protocol and review full text before citing.
- Historical and Japanese-language primary sources for commander/staff functions: identify and examine appropriate sources before making historical or cross-national claims.

## Claim-level ledger

| Claim ID | Manuscript section | Claim | Source | Page/section | Support type | Caveat / status |
|---|---|---|---|---|---|---|
| D1 | 2.2 | Army command-post doctrine assigns staff/CP activities that support commander decisionmaking and coordination; one example distinguishes cell recommendation from commander direction/decision | Department of the Army, *FM 6-0* (2014, Changes 1 and 2) | Paras. 1-3 (p. 1-1), 1-15 (p. 1-3), 1-43 (p. 1-7) | Direct primary-doctrine support | Supports only claims about this Army doctrine and example; does not establish corporate PMO/CoE equivalence. Army Publishing Directorate catalog record pending |
| P1 | 2.1 | RACI separates responsibilities into R/A/C/I; one accountable person per task is stated as a rule; a person can hold multiple roles | Gräßler et al. (2022) | Sections 1–2 | Direct, secondary description of RACI | Original RACI sources (e.g., Costello 2012) unread; the paper is a systems-engineering case |
| P2 | 2.1, abstract | Responsibility frameworks carry their own responsibility models and lack a consensual understanding of the concept's components | Feltus et al. (2009) | Section 1 | Direct (author's claim) | Preprint; IT-governance context; not generalized |
| P3 | 2.1 | Large-scale agile raises open questions on responsibility and cross-team decision structures; team authority must be adapted to context | Moe et al. (2021) | Section 1 (Introduction) | Direct (introductory framing) | Context only; rest of the article unread |
| P4 | 4.1 | Process tracing is discussed as finding diagnostic evidence for descriptive and causal inference | Collier (2011) | “Descriptive inference” and “Causal inference” sections | Direct | First half of article only |
| P5 | 6.3 | Agreement should be judged against the study's purposes; high agreement does not ensure validity; “acceptable” levels are debated; the chance-correction method can change values; α with set-valued labels depends on the distance metric | Artstein & Poesio (2008) | Sections 1, 2.1, 2.6.1 | Direct | Computational-linguistics context |
| P6 | 6.3 | Alpha handles any number of observers, nominal and other metrics, and missing data | Krippendorff (2011) | pp. 1–4 | Direct | Technical note; later sections only partly read |
| P7 | 2.4, 7, 9 | A protocol records planned methods, promotes consistency and transparency, and makes deviations detectable; registration publicizes the plan | Moher et al. (2015) | Abstract, Background, Scope | Direct | Health-care systematic-review guideline; applicability is a design decision |
| P8 | 2.4, 7 | Preregistration defines research questions and analysis plan before outcomes; separates prediction from postdiction; addresses hindsight bias | Nosek et al. (2018) | Abstract; beginning of main text | Direct | Later sections unread; do not cite operational details |
| P9 | 2.4, 7 | Registered Reports peer-review protocols before data collection; accepted Stage 1 protocols can be registered on OSF | Center for Open Science (web page) | Page body | Direct (web resource) | Does not establish any journal's policy |
| P10 | 5.1, 5.3 | PEP governance distinguishes proposal, sponsorship, delegation, review, revision, and final authority; PEP 13 assigns final authority to a Steering Council | Python Software Foundation, PEP 1 and PEP 13 | PEP workflow and council mandate | Direct (primary public process documents) | Candidate corpus/context only; not evidence for the general episode unit or formal/informal influence constructs |
| P11 | 1.3, 3, 7 | F1000Research accepts Study Protocols and provisional study designs and lists reporting, ethics, consent, data/software, authorship, funding, and supplementary-material requirements | F1000Research Study Protocol guidelines | Article guidelines: Criteria, Main sections, Reporting, Ethics | Direct (publisher guidance) | Candidate venue only; no final venue/Article Type selection or submission |
| P12 | 7 | OSF preregistration supports timestamped read-only plans before data collection/analysis, with drafts, updates, privacy/embargo, and persistent links | Center for Open Science, OSF help | Overview and preregistration guidance | Direct (platform guidance) | Candidate registration procedure only; no registration created |
| P13 | 5.1, 5.3 | PEP 572, 621, and 8107 retain proposal, discussion, competing alternatives, final resolution, or election records in different forms | Python Software Foundation, PEP 572/621/8107 | PEP abstracts, post-history, resolution/election sections | Direct (primary public PEP records) | Candidate corpus evidence only; eligibility, source completeness, and influence traceability remain unverified |
