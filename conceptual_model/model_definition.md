# Decision-Episode Coding Rules (working draft)

## Status and purpose

This is a proposed coding protocol, not a validated method or a completed theory. The manuscript states the research question and evaluation protocol; the versioned Japanese [coding guide v0.4](coding_guide_v0.4.md) supplies operational rules. If they conflict, record the discrepancy and revise the guide rather than silently privileging either text. The basic coding record is episode × actor × right or activity × time. Labels are non-exclusive: one record may carry multiple function codes.

## Unit and episode boundaries

An episode begins at the earliest recordable point when a specific choice, authorization, binding rejection, or deferral is identifiable. Earlier informal activity can be linked as prehistory if it is traceably related to that request. If implementation and feedback are in scope, the decision alone does not close the episode; close it when implementation ends and its outcome is recorded. If implementation is out of scope, close it when the decision record is closed. Withdrawal, a deferral that closes consideration, or termination/replacement of implementation also closes the episode.

Keep implementation and feedback in the original episode while they concern the authorized decision. Create a linked episode when a change requires new authorization, and record whether the earlier episode continues or has ended. Split choices with different decision objects, authority bases, or independent revocability, even if they occur in one meeting. If interdependent choices cannot be evaluated independently, record a composite episode and its components. Assign child IDs to rights, activities, or evidence that can be attributed independently; retain inseparable information only at the composite level. The parent record contains shared context and dependencies but does not aggregate child labels. Each coder records boundary evidence, alternatives, dependencies, confidence category, and rationale; report boundary agreement separately from dimension coding.

Use the following qualitative boundary-confidence anchors. Confidence is a judgment about clarity of boundary evidence, not a probability or agreement statistic.

| Category | Anchor |
|---|---|
| High | Contemporaneous records clearly identify the decision object and boundary; reasonable alternatives do not materially change the unit or coding |
| Moderate | The main boundary is supported, but a reasonable alternative may change the time span or some classifications |
| Low | Evidence is sparse, ambiguous, or conflicting, and reasonable alternatives may change major classifications or linked IDs |
| Not rateable | The boundary evidence has not been collected or assessed |

## Coding dimensions

| Dimension | Operational rule | Evidence examples |
|---|---|---|
| Formal decision authority | A documented rule or delegation grants a right to select, finally approve, conditionally approve, reject, return, grant an exception, approve a budget, set priorities, or change scope within a stated remit. Record the authority basis and exercise separately. | Delegation or governance documents; approval, rejection, and decision records |
| Substantive influence | An actor's activity is traceably connected to a change in the agenda, information set, options, evaluation criteria, or recorded decision rationale, without treating that connection as proof of causal effect. Code mechanism and direction separately. | Agenda/option histories; information-access or selection records; minutes; corroborated accounts |
| Decision support | Before or during the decision, an actor frames the question, gathers or integrates evidence, represents uncertainty, develops or compares options, connects expertise, facilitates agreement, or advises/recommends. | Analysis, option comparison, risk/dependency records, recommendations |
| Execution and feedback | After authorization, an actor implements the decision within its approved scope and reports feasibility, progress, outcomes, or changed conditions. | Implementation plans and outputs; progress, outcome, constraint, and change records |

### Substantive-influence fields

Record one or more mechanisms: agenda/problem framing; information access/provision; information selection/presentation; option formation/exclusion; criteria formation; gatekeeping or deterrence; expert dependence; other. Mere attendance, speaking, or preparing material is not sufficient to establish influence. Record direction as supports, opposes, neutral/no direction, mixed, or unknown. Do not assign a numeric influence magnitude. Evidence is coded with non-exclusive nominal categories; multiple categories may apply to one influence claim, with no ranking or strength implied:

| Evidence category | Evidence | Coding treatment |
|---|---|---|
| Involvement evidence | Participation or input is documented, but no link to the decision process is traceable | Record involvement only; influence is not established |
| Process-association evidence | A subsequent change in agenda, information set, options, criteria, or rationale is traceable after the actor's activity | Record a process association, not a causal effect |
| Explicit-attribution evidence | The decision-maker or official record explicitly attributes a change or confirmation to the input | Record source, timing, and corroboration status; this is a documented attribution, not a counterfactual causal conclusion |

Structural or technical gates and deterrence are mechanisms, not evidence categories. Record a formal veto separately under authority. If no supporting evidence is found in reviewed materials, do not assign an evidence category; record the source coverage and code the influence claim as unknown, without concluding that influence was absent. If a constraint cannot be linked to a particular actor's activity, record it as episode context rather than that actor's substantive influence.

“Process-association evidence” is a non-causal coding-category label; it does not claim process-tracing inference (the research method) or establish a causal effect. Guide changes follow the change-control rules in guide v0.4, section 9.

## Boundary rules

- A recommendation is support; add formal authority only if a documented rule makes it binding, and add influence only where a traceable change is recorded.
- Drafting a standard is support; adoption or binding exception rights are authority.
- Gate analysis is support; a binding right to stop or pass a gate is authority.
- Dependency information, proposals, and facilitation are support; binding reassignment of resources or deadlines is authority or execution, depending on timing and delegation.
- Implementation planning within the approved decision is execution; a change requiring new authorization is a linked episode.
- A progress report is feedback; code influence separately only if its selection or presentation is traceably connected to the next decision's options or criteria.

These are coding examples, not empirical cases.

## Evidence, accountability, and uncertainty

Attach a source identifier and page, section, timestamp, or record location to every classification. Verify authority against rules, delegation, or decision records. Use logs, minutes, option histories, and artifacts to trace activities; identify retrospective accounts as such and corroborate them where possible. Distinguish not assessed (the field has not yet been reviewed), missing (material not collected or field not entered), unknown (material reviewed but evidence insufficient), and disputed (conflicting evidence). Preserve contradictions; do not silently select one account.

Accountability is not inferred one-to-one from authority. Record its object and evidence separately (for example, procedure, legal compliance, resources, expert judgment, execution, or outcome).

Before calling a configuration problematic, record it descriptively: separation, concentration, overlap, duplication, unclear basis/responsibility, or feedback not documented in available sources. These labels do not imply dysfunction; interpretation requires additional evidence such as formal requirements, intended design, stakeholder accounts, or outcomes.

## Episode record

| Field | Record |
|---|---|
| Episode ID / linked IDs | Unique identifier and relation to preceding or subsequent decisions |
| Decision object / scope | Choice or authorization requested |
| Start / end | Boundary rule, time, and source |
| Formal authority | Actor, type and scope, basis, exercise record |
| Accountability | Object and evidence |
| Substantive influence | Actor, mechanism, direction, traceable change, evidence |
| Support | Actor, activity, timing, artifact |
| Execution / feedback | Actor, authorized activity, progress or outcome |
| Configuration state | Descriptive separation, concentration, overlap, duplication, ambiguity, or unobserved feedback |
| Sources / data status | Source locations and coverage; not assessed, missing, unknown, or disputed status |
| Boundary decision | Coder, rationale, alternative boundary, dependencies, confidence |
| Coding record | Coder, guide version, date, influence evidence categories |

## Ethics, data management, and reflexivity

Before using organizational material, confirm legal and organizational access rights, applicable ethics review, and required approvals. Distinguish public from internal sources in the provenance log; do not collect or reproduce unauthorized or classified information. Obtain informed, voluntary consent for interviews or participant confirmation, explaining purpose, use, storage, and withdrawal. Record how the researcher's organizational role or relationships could affect participation or interpretation.

Minimize data to what the research question requires and assign actor IDs. Remove or generalize identifying details unless their publication is necessary, authorized, and adequately supported. Assess possible reputational, employment, or safety harms from attributing informal influence; do not publish unsupported person-level claims. Store source material in an approved access-controlled location with a retention and deletion plan. Do not send internal documents to unapproved external services. Restrict access to disputed source material and anonymize, aggregate, or omit it in publication when needed to prevent re-identification.

## Proposed pilot

Use at least two independent coders with the same authorized source corpus. Before coding, specify the unit, fields, multiple-label treatment, unknown/missing distinction, boundary-confidence anchors, ethics and data-management procedures, training, calibration and test cases, metrics, rule-revision criteria, adjudication, and re-evaluation. Calibrate on cases excluded from the independent agreement sample and retain initial ratings. Apply the proposed procedure and at least one selected existing method (for example, a responsibility-allocation matrix or decision log) to the same episodes. Compare information captured and omitted, evidence traceability, authority/influence and support/execution distinctions, boundary rules, classification effort, inter-rater reproducibility, and duplicated information. Select the comparator after the structured review and corpus assessment, before independent coding. Report boundary matching separately; use nominal agreement for single nominal fields, per-label and set-level agreement for evidence categories, and descriptive agreement for boundary-confidence assessments. Include unknown as a defined code if prespecified, report its frequency, and exclude missing and not-assessed fields from their denominators with reasons. Keep unresolved contradictions as disputed rather than merging them with unknown. Use raw agreement and suitable chance-corrected measures only after reviewing their assumptions and the method literature. Do not use adjudicated consensus to calculate independent agreement. Determine sample size and thresholds after defining the corpus and reviewing methods literature, but before independent coding. No pilot, threshold, or reliability result is claimed here.
