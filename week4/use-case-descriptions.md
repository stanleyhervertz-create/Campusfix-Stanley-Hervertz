
# CampusFix Use Case Descriptions

## Use Case 1: Report Facilities Problem

**Actor(s):** Student, University Staff

**Goal:** The student or staff member reports a facilities problem so that it can be handled by the maintenance team.

**Precondition:** The student or staff member can access the CampusFix system.

**Main Flow:**

1. The student or staff member opens the problem reporting section.
2. The system displays the problem reporting form.
3. The actor enters the problem details and location.
4. The system checks that the required information has been provided.
5. The actor submits the report.
6. The system records the maintenance request and confirms that it has been submitted.

**Alternative Flows:**

- **4a. Missing information:** If required information is missing, the system displays an error message and asks the actor to complete the missing fields. The use case continues at Step 3.
- **5a. Submission failure:** If the system cannot record the request, it displays a failure message and informs the actor that the report was not submitted.

**Postcondition:** A valid maintenance request is stored in the system, or the actor is informed that submission failed.

---

## Use Case 2: Assign Maintenance Staff

**Actor(s):** University Management, Maintenance Staff

**Goal:** University management assigns a maintenance staff member to handle a reported facilities problem.

**Precondition:** A maintenance request exists in the system and is available for assignment.

**Main Flow:**

1. University management opens the maintenance requests section.
2. The system displays the available maintenance requests.
3. University management selects a request.
4. The system displays the request details and available maintenance staff.
5. University management selects a suitable maintenance staff member.
6. The system records the assignment and updates the request information.
7. The system displays confirmation of the assignment.

**Alternative Flows:**

- **4a. No maintenance staff available:** If no suitable staff member is available, the system informs management that the request cannot currently be assigned.

**Postcondition:** The request is assigned to the selected maintenance staff member, or it remains unassigned if no suitable staff member is available.

---

## Use Case 3: Resolve Maintenance Problem

**Actor(s):** Maintenance Staff

**Goal:** Maintenance staff resolve an assigned facilities problem and update its status.

**Precondition:** A maintenance request has been assigned to a maintenance staff member.

**Main Flow:**

1. Maintenance staff opens the assigned maintenance requests.
2. The system displays the requests assigned to that staff member.
3. Maintenance staff selects a request to work on.
4. The system displays the request details.
5. Maintenance staff works on the reported facilities problem.
6. Maintenance staff updates the request status to indicate that the problem has been resolved.
7. The system saves the updated status and displays confirmation.

**Alternative Flows:**

- **5a. Problem not resolved:** If the problem cannot be resolved, maintenance staff updates the request status to show that it is still in progress. The system saves the updated status.

**Postcondition:** The request status reflects whether the problem has been resolved or remains in progress.
