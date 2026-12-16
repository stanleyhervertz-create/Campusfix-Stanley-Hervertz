# CampusFix – Week 5 Traceability

## Introduction

This document establishes the relationship between the CampusFix architecture, the functional requirements from Week 3 and the use cases developed in Week 4.

It checks that every component has a purpose and that every use case is supported by one or more components.

## Part A: Component to Requirements and Use Cases

| Component | Use case supported | Requirements supported |
|---|---|---|
| User Interface | All use cases | FR1–FR10 |
| Request Submission Component | Report Facilities Problem | FR1, FR2 |
| Request Viewing Component | View Maintenance Requests | FR3 |
| Prioritization Component | Prioritize Request | FR4 |
| Assignment Component | Assign Maintenance Staff | FR5 |
| Status Management Component | Update Request Status | FR6 |
| Tracking Component | Track Request Progress | FR7 |
| Status Management Component | Resolve Maintenance Problem | FR8 |
| Request Closure Component | Close Completed Request | FR9 |
| Request Database | Supports all request-related use cases | FR2–FR10 |

## Part B: Use Case to Components

| Week 4 Use Case | Component(s) handling it | Coverage |
|---|---|---|
| Report Facilities Problem | User Interface, Request Submission Component, Request Database | Covered |
| View Maintenance Requests | User Interface, Request Viewing Component, Request Database | Covered |
| Prioritize Request | User Interface, Prioritization Component, Request Database | Covered |
| Assign Maintenance Staff | User Interface, Assignment Component, Request Database | Covered |
| Update Request Status | User Interface, Status Management Component, Request Database | Covered |
| Track Request Progress | User Interface, Tracking Component, Request Database | Covered |
| Resolve Maintenance Problem | User Interface, Status Management Component, Request Database | Covered |
| Close Completed Request | User Interface, Request Closure Component, Request Database | Covered |

## Part C: Traceability Observations

1. Every use case from the Week 4 CampusFix model is assigned to one or more architecture components.

2. The Request Database supports the storage and retrieval of maintenance request information.

3. The User Interface provides the point of interaction between external actors and the system components.

4. The application components are separated according to their responsibilities.

5. The architecture is based on the functional requirements established in Week 3.

## Conclusion

The traceability review shows how the CampusFix architecture supports the functional requirements and use cases from the previous weeks. It also provides a reference for the future implementation and testing stages of the project.

The non-functional requirements are addressed separately in the architecture document and must be checked against the original Week 3 SRS.
