# Decision-Episode Coding Rules (working draft)

## Status and purpose

This is a proposed coding procedure, not a validated scale or a completed theory. The manuscript states concepts and principles; the versioned Japanese [coding guide v0.2](coding_guide_v0.2.md) supplies operational rules. If they conflict, record the discrepancy and revise the guide rather than silently privileging either text. The basic coding record is episode × actor × right or activity × time. Labels are non-exclusive: one record may carry multiple function codes.

## Unit and episode boundaries

An episode begins at the earliest recordable point when a specific choice, authorization, binding rejection, or deferral is identifiable. Earlier informal activity can be linked as prehistory if it is traceably related to that request. If implementation and feedback are in scope, the decision alone does not close the episode; close it when implementation ends and its outcome is recorded. If implementation is out of scope, close it when the decision record is closed. Withdrawal, a deferral that closes consideration, or termination/replacement of implementation also closes the episode.

Keep implementation and feedback in the original episode while they concern the authorized decision. Create a linked episode when a change requires new authorization, and record whether the earlier episode continues or has ended. Split choices with different decision objects, authority bases, or independent revocability, even if they occur in one meeting. If interdependent choices cannot be evaluated independently, record a composite episode and its components. Each coder records boundary evidence, alternatives, dependencies, and confidence; report boundary agreement separately from dimension coding.

## Coding dimensions

| Dimension | Operational rule | Evidence examples |
|---|---|---|
| Formal decision authority | A documented rule or delegation grants a right to select, finally approve, conditionally approve, reject, return, grant an exception, approve a budget, set priorities, or change scope within a stated remit. Record the authority basis and exercise separately. | Delegation or governance documents; approval, rejection, and decision records |
| Substantive influence | An actor's activity is traceably connected to a change in the agenda, information set, options, evaluation criteria, or recorded decision rationale, without treating that connection as proof of causal effect. Code mechanism and direction separately. | Agenda/option histories; information-access or selection records; minutes; corroborated accounts |
| Decision support | Before or during the decision, an actor frames the question, gathers or integrates evidence, represents uncertainty, develops or compares options, connects expertise, facilitates agreement, or advises/recommends. | Analysis, option comparison, risk/dependency records, recommendations |
| Execution and feedback | After authorization, an actor implements the decision within its approved scope and reports feasibility, progress, outcomes, or changed conditions. | Implementation plans and outputs; progress, outcome, constraint, and change records |

### Substantive-influence fields

Record one or more mechanisms: agenda/problem framing; information access/provision; information selection/presentation; option formation/exclusion; criteria formation; gatekeeping or deterrence; expert dependence; other. Mere attendance, speaking, or preparing material is not sufficient. Record direction as supports, opposes, neutral/no direction, mixed, or unknown. Do not assign a numeric influence magnitude. Use these evidence classes, which are neither an influence magnitude nor an ordered measure of evidence quality. In particular, explicit attribution (class 3) is not necessarily stronger evidence than a traceable process association (class 2):

| Class | Evidence | Coding treatment |
|---|---|---|
| 0 | No traceable support for an influence claim in reviewed sources, or insufficient evidence | Record the source coverage and code influence as unknown; do not conclude that influence was absent |
| 1 | Participation or input is documented, but no link to the decision process is traceable | Record involvement only; influence is not established |
| 2 | A subsequent change in agenda, information set, options, criteria, or rationale is traceable after the actor's activity | Record a process association, not a causal effect |
| 3 | The decision-maker or official record explicitly attributes a change or confirmation to the input | Record source, timing, and corroboration status; this is a documented attribution, not a counterfactual causal conclusion |

Structural or technical gates and deterrence are mechanisms, not evidence classes. Record a formal veto separately under authority. If a constraint cannot be linked to a particular actor's activity, record it as episode context rather than that actor's substantive influence.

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
| Coding record | Coder, guide version, date, influence evidence class |

## Proposed pilot

Use at least two independent coders with the same source corpus. Before coding, specify the unit, fields, scales, multiple-label treatment, unknown/missing distinction, training, calibration and test cases, metrics, rule-revision criteria, adjudication, and re-evaluation. Calibrate on cases excluded from the independent agreement sample and retain initial ratings. Report boundary matching separately; use nominal agreement for single nominal fields, per-label and set-level agreement for multi-select fields, and categorical agreement for evidence classes. Include unknown as a defined code if prespecified, report its frequency, and exclude missing and not-assessed fields from their denominators with reasons. Keep unresolved contradictions as disputed rather than merging them with unknown. Use raw agreement and suitable chance-corrected measures (for example, Krippendorff's alpha) as appropriate. Do not use adjudicated consensus to calculate independent agreement. Determine sample size and thresholds after defining the corpus and reviewing methods literature, but before independent coding. No pilot, threshold, or reliability result is claimed here.
