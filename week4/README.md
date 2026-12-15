# CampusFix – Week 4: Use Case Model

## Use Case Diagram

![CampusFix Use Case Diagram](use-case-diagram.png)

The diagram is showing the four main actors who interact with CampusFix: Student, University Staff, Maintenance Staff and University Management. It shows how students and university staff report facilities problems and track their requests, while maintenance staff update and resolve assigned requests. University Management views requests, prioritises them, assigns staff, closes completed requests and identifies recurring problems. Drawing the diagram clarified that recording a maintenance request happens as part of the Report Problem process, rather than being a separate goal started by an actor. It also made the responsibilities of the different actors clearer and allowed the twelve functional requirements carried forward from Week 3 to be linked to use cases.

## Changes and clarifications made to Week 3

- The functional requirements are identified consistently as FR1 to FR12 for traceability.
- FR3 (Record Maintenance Request) is shown as a system response within the Report Problem use case.
- FR11 (Maintain Request History) is represented by the actor goal View Request History.
- The actors' responsibilities are clarified: students and university staff report and track faults; maintenance staff update and resolve assigned requests; university management prioritises, assigns and monitors requests.
- Before submission, the wording and numbering in `traceability.md` must be checked against the final `week3/srs-draft.md`.

## Files in this folder

- `README.md` – this overview and reflection.
- `use-case-diagram.png` – diagram for viewing.
- `use-case-diagram.drawio` – editable diagram source.
- `use-case-descriptions.md` – three full use-case descriptions.
- `traceability.md` – requirements-to-use-cases mapping in both directions.

## Modelling note

The diagram uses plain association lines between actors and use cases. No `include` or `extend` relationships have been added because the direct associations clearly show who participates in each goal, and adding uncertain relationships could make the model less accurate.
