# CampusFix – Week 5: Architecture and Design Rationale

## 1. System Overview

CampusFix is a university facilities maintenance management system designed to improve how students and university staff report maintenance problems. The system allows users to submit facilities problems, while university management prioritizes and assigns requests to maintenance staff. Maintenance staff handle assigned problems, update their progress and indicate when repairs are completed. The system also maintains maintenance request records to support tracking and management. Students, University Staff, Maintenance Staff and University Management are external actors who interact with the CampusFix system.

## 2. Constraints

The architecture of CampusFix is influenced by the following constraints:

1. **Technical constraint:** The system will initially use a web-based application structure, which limits the design to technologies supported by the selected development environment.

2. **Organisational constraint:** CampusFix is an individual academic project with limited development time and resources. Therefore, the architecture should remain simple and manageable.

3. **Budget constraint:** The project has limited financial resources, so the initial design should rely on affordable or freely available development tools and technologies.

4. **Legal and standards constraint:** The system should protect users' personal information and follow applicable data protection requirements. Access to maintenance information should be restricted to authorized users.

5. **Maintenance constraint:** The system should be designed in separate components so that future changes can be made without unnecessarily affecting the entire application.

## 3. Architecture Diagram

The proposed architecture uses a Layered Architecture Pattern. The system is divided into presentation, application and data layers.

![CampusFix Architecture Diagram](architecture-diagram.png)

The presentation layer provides the interface used by students, university staff, maintenance staff and university management.

The application layer processes maintenance requests, prioritizes requests, assigns maintenance staff and manages request status.

The data layer stores and retrieves maintenance request information.

**Diagram key:**
- Solid rectangles represent internal CampusFix components.
- Dashed rectangles represent external actors or systems.
- Arrows represent the movement of information between components.
- Groups represent the different architectural layers.

## 4. Pattern Choice

### Layered Architecture Pattern

**Pattern:** Layered Architecture.

**How it appears in my design:** CampusFix is organized into three layers: presentation, application and data. Each layer has a separate responsibility and communicates with the layer responsible for the next stage.

**Why it fits my requirements and constraints:** The pattern supports the reporting, assignment, tracking and management of maintenance requests. It also provides a manageable structure for an individual project developed using the Waterfall Model.

**Advantages I am relying on:**
- Separation of responsibilities.
- Easier maintenance and modification.
- Clear organization of system components.
- Easier testing of individual layers.

**Disadvantages I am accepting:**
- Communication between layers can introduce additional processing.
- Changes to shared interfaces may affect multiple layers.
- The architecture may become difficult to scale if the system grows significantly.

**One alternative I considered and why I rejected it:** I considered a Microservices Architecture, where different functions operate as separate services. I rejected it because it introduces additional deployment and management complexity that is unnecessary for the initial size and resources of CampusFix.

## 5. Components

| Component | Its one job | Use cases it supports | Requirements |
|---|---|---|---|
| User Interface | Provides screens for users to interact with CampusFix. | All use cases | FR1–FR10 |
| Request Submission Component | Receives and records reported facilities problems. | Report Facilities Problem | FR1, FR2 |
| Request Viewing Component | Displays maintenance requests to authorized users. | View Maintenance Requests | FR3 |
| Prioritization Component | Assigns priority levels to maintenance requests. | Prioritize Request | FR4 |
| Assignment Component | Assigns maintenance requests to maintenance staff. | Assign Maintenance Staff | FR5 |
| Status Management Component | Updates the progress and resolution status of requests. | Update Request Status, Resolve Maintenance Problem | FR6, FR8 |
| Tracking Component | Allows users to follow maintenance request progress. | Track Request Progress | FR7 |
| Request Closure Component | Records the closure of completed maintenance requests. | Close Completed Request | FR9 |
| Request Database | Stores and retrieves maintenance request records. | Supports all request-related use cases | FR2–FR10 |

## 6. Non-Functional Requirements to Decisions

The architecture supports the non-functional requirements through separation of responsibilities and controlled access to system information.

The specific non-functional requirement identifiers and descriptions must correspond to the six categories recorded in the Week 3 SRS.

For each requirement, the corresponding architectural decision will be documented as follows:

| Week 3 NFR | Architectural decision | How it is supported |
|---|---|---|
| NFR1 | To be matched to the original SRS | Explain the relevant component or design choice. |
| NFR2 | To be matched to the original SRS | Explain the relevant component or design choice. |
| NFR3 | To be matched to the original SRS | Explain the relevant component or design choice. |
| NFR4 | To be matched to the original SRS | Explain the relevant component or design choice. |
| NFR5 | To be matched to the original SRS | Explain the relevant component or design choice. |
| NFR6 | To be matched to the original SRS | Explain the relevant component or design choice. |

## 7. Risks and Limits

The proposed architecture has some limitations:

1. The request database may become a single point of failure because several components depend on stored maintenance information.

2. The initial layered architecture may experience performance limitations if the number of users and maintenance requests increases significantly.

3. The system has not yet included advanced backup, recovery and large-scale deployment arrangements.

These limitations can be addressed through future improvements as the system develops.

## 8. If Things Change

### Situation 1: Increase in the Number of Users

If CampusFix experiences a significant increase in users, the presentation and application layers may require performance improvements. The database may also need improved storage and processing capacity. The main responsibilities of the prioritization, assignment and tracking components would remain the same.

### Situation 2: Introduction of a New User Type

If the university introduces another category of user, the user interface and access control arrangements would need to be modified to support the new role. The existing request submission, prioritization, assignment and tracking components could remain largely unchanged.

## Conclusion

The proposed layered architecture provides a structured foundation for the CampusFix system. It separates user interaction, request processing and information storage into manageable layers. This design supports the system requirements while allowing future improvements as the project progresses through the Waterfall development stages.
