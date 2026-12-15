# Research questions, hypotheses and chapter outline: radio observation services for space weather

2026-12-15 – Antonio Martínez Picar

## Research questions

The thesis asks whether ground-based solar radio observing systems can be run as a sustainable, measurable operational service, and whether that service improves space weather nowcasting. This is a first draft: numeric targets are placeholders (X, Y) to be set with stakeholders and baseline data.

**Main question.** To what extent can heterogeneous ground-based solar radio observing systems be operated as a sustainable, measurable operational service, and does such a service improve space weather nowcasting compared with existing practice?

**SQ1, infrastructure.** Can a common service layer (standardised data model, cross-calibration, automated monitoring) integrate heterogeneous instruments into one product that outperforms any single instrument, at acceptable marginal effort per added instrument?

**SQ2, management.** Does adopting a lightweight, adapted service-management framework (for example ITIL-based) improve the operational reliability and long-term sustainability of a scientific radio observation service compared with ad hoc operation?

**SQ3, performance.**

- (a) Can a defined set of service metrics (availability, latency, completeness, data quality, scientific usefulness) be measured automatically and reliably distinguish healthy from degraded operation?
- (b) Does the resulting product improve detection or early warning of defined event classes relative to baseline sources?

## Hypotheses and evaluation criteria

Each subsidiary question gets a testable hypothesis, named metrics, a baseline and an explicit falsification condition.

| Question | Hypothesis | Metrics | Evidence and baseline | Falsified if |
| --- | --- | --- | --- | --- |
| SQ1 | The integrated service gives higher coverage and detection reliability than the best single instrument, and onboarding effort falls as the layer matures. | Combined vs single duty cycle (%); probability of detection and false-alarm rate on a reference burst catalogue; flux agreement between instruments for common events (%); person-days to onboard each new instrument | Reference catalogue of verified bursts; best single instrument as baseline | Coverage gain below X%, or onboarding effort that does not decrease |
| SQ2 | Defined service levels plus incident and change management reduce unplanned downtime and recovery time. | MTBF; MTTR; data gaps per month; documentation coverage; number of people able to operate each component; cost per operating hour | Historical incident and uptime records as the "before"; the managed period as the "after" | No significant improvement over baseline, or overhead exceeds benefit |
| SQ3a | Automated metrics agree with expert judgement of service health. | Agreement with manual expert labelling (e.g. Cohen's kappa); false alerts per month; metric stability over time | Expert-labelled periods of good and degraded operation | Metrics fail to separate labelled good and degraded periods |
| SQ3b | The service's product detects relevant events earlier or more reliably than the baseline. | Probability of detection; false-alarm rate; detection latency; TSS or similar skill score | Flare, CME and SEP catalogues; existing alerts or X-ray-based detection as baseline | No measurable skill or latency gain, reported as a quantified negative result |

Three design points to settle early:

- **Baselines come first.** SQ2 needs historical uptime and incident data, so start collecting and archiving them now. Without a "before", SQ2 reduces to a description.
- **Confounding in SQ2.** Management changes happen alongside other changes (hardware, staff). State how their effects will be separated, or say plainly that the evidence is observational.
- **Skill depends on event counts.** For SQ3b, check how many qualifying events the period contains before fixing the metrics. Large SEP events are rare, so the scope may need to broaden to radio bursts associated with flares or CMEs.

## Chapter outline

The thesis runs in ten chapters, with chapters 5 to 8 each mapping to one evaluated research question.

1. **Introduction.** Motivation, problem statement, research questions, contributions, thesis structure.
2. **Background and state of the art.** Space weather phenomena observable at radio wavelengths; existing instruments, networks and service providers; service-management frameworks in research infrastructures; the identified gap.
3. **Methodology.** Design-science approach, evaluation plan, data sources, baselines, threats to validity.
4. **Requirements.** Stakeholder analysis (forecasters, researchers, operators), derived service requirements, service levels.
5. **Infrastructure design and implementation (SQ1).** Architecture, data model, cross-calibration, onboarding procedure, evaluation of the integrated product.
6. **Service-management model (SQ2).** Selected framework, adaptation to scientific instruments, deployment, evaluation against the baseline.
7. **Performance framework (SQ3a).** Metric definitions, automatic computation, validation against expert judgement.
8. **Operational and scientific value (SQ3b).** Event-based evaluation against baselines, skill scores, latency.
9. **Discussion.** Sustainability, generalisability to other observing facilities, limitations, lessons learned.
10. **Conclusions and outlook.**

Appendices hold the service catalogue, metric specifications, data formats and software documentation.

**Candidate papers.** Chapters 5, 6, 7 and 8 each map to a journal article. Space weather and space instrumentation journals would suit chapters 5 and 8, and a research-infrastructure or data-management venue would suit chapter 6. Check with supervisors which venues the department favours, since that decides how much each chapter must emphasise science over engineering.

## Open decisions

Three choices shape how the evaluation can be run and should be settled before the methodology is fixed.

- [ ] **Service-management framework.** FitSM is light and suited to federated research infrastructures and remains the lighter fallback, but ITIL is the preferred framework to adapt. The open point is which ITIL practices to take (for example incident, change and service-level management), since the full framework is heavy for a small scientific service.
- [ ] **Event class for SQ3b.** Type III bursts, type II bursts with CME association, or flare-related bursts in general. This sets how much data the evaluation has.
- [ ] **Instrument set for SQ1.** Name the heterogeneous instruments explicitly, since the integration evaluation depends on what can actually be combined.
