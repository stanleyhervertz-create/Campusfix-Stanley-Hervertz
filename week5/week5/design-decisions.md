# CampusFix – Week 5 Design Decisions

This document records the main architectural decisions made during the design of CampusFix. Each decision considers the requirements, project constraints, available alternatives and trade-offs.

## Decision Record 1: Selection of Layered Architecture

**Decision:**

Use a Layered Architecture Pattern to organize CampusFix into presentation, application and data layers.

**Driven by:**

The organisational constraint of limited development time and the need to maintain a manageable project structure.

**Options considered:**

1. Layered Architecture.
2. Microservices Architecture.

**Chosen option and reasons:**

Layered Architecture was selected because it separates system responsibilities into clear sections. It is easier to understand, develop and maintain within the available project resources.

**Trade-off accepted:**

The architecture may require additional processing when information moves between layers. It may also be less flexible for independent scaling than Microservices Architecture.

**Requirements it supports:**

FR1–FR10 through the organization of the system functions.

## Decision Record 2: Centralized Request Database

**Decision:**

Use a centralized database to store and retrieve CampusFix maintenance request information.

**Driven by:**

The requirement to record, track, update and maintain maintenance request information consistently.

**Options considered:**

1. A centralized database.
2. Separate databases for different system functions.

**Chosen option and reasons:**

A centralized database was selected because the different CampusFix components need access to consistent maintenance request information. It also simplifies the management of request records.

**Trade-off accepted:**

The database can become a single point of failure. Increased user activity may also affect its performance.

**Requirements it supports:**

FR2, FR3, FR4, FR5, FR6, FR7, FR8, FR9 and FR10.

## Decision Record 3: Controlled Access to Maintenance Information

**Decision:**

Restrict maintenance request viewing and management activities according to the responsibilities of authorized users.

**Driven by:**

The non-functional requirement concerning security and the functional requirement that only authorized users should view maintenance requests.

**Options considered:**

1. Role-based access control.
2. Unrestricted access to maintenance information.

**Chosen option and reasons:**

Role-based access control was selected because students, university staff, maintenance staff and university management have different responsibilities within CampusFix. Restricting access helps protect maintenance information.

**Trade-off accepted:**

Access control introduces additional design and implementation work. User roles and permissions must also be maintained correctly.

**Requirements it supports:**

FR3 and the security-related non-functional requirement in the Week 3 SRS.

## Conclusion

These decisions establish the architectural foundation of CampusFix. They provide a manageable system structure, centralized maintenance request information and controlled access to system functions. The decisions will guide the implementation and testing stages of the Waterfall Model.
