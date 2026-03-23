### Technical Debt Analysis: 

##### Issue 1: Long function (Code Quality)

- **Category:** Code Quality  

- **Location in project:**  
  - Code: [FacilityConditionService.java](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/blob/4bb4488889f6145df2e9f732ce8c81284f57daae/backend/src/main/java/ca/uoguelph/socs/cis3760/icav/service/FacilityConditionService.java)  
  - Function: `getFacilityScatterData()`  

- **Current behaviour / design (what it is now):**  
  The `getFacilityScatterData()` method retrieves facility condition and accessibility data from two repositories, converts both datasets into maps, filters matching provinces, calculates accessibility and condition percentages, and constructs `FacilityScatterData` objects. All of this logic is handled within a single method using stream operations and inline calculations.

- **Why this is technical debt:**  
  This issue matches the **“long function”** and **lack of modularization** examples from the Technical Debt document. The method violates the **Single Responsibility Principle (SRP)**, as it performs multiple responsibilities including data retrieval, transformation, calculation, and object construction. Additionally, embedding complex logic within stream lambdas reduces readability and makes the code harder to test and maintain.

- **Impact if we leave it as-is:**  
  This increases maintenance difficulty and the likelihood of bugs. Future changes (e.g., modifying calculations or adding new data fields) will require editing a large, complex method, increasing the risk of errors. It also makes testing more difficult since logic cannot be easily isolated, slowing development and making debugging more time-consuming.

- **Proposed high-level remediation:**  
  Refactor the method into smaller, modular helper functions that each handle a single responsibility. For example, separate data retrieval, map creation, percentage calculations, and object construction into distinct methods. This would improve readability, reusability, and testability. Completion would be indicated by shorter, clearer methods and preserved functionality.  
  - Related tech tasks: **TO-DO**

##### Issue 2:  (Team & Process Debt Category)

- **Category:** Team & Process Debt Category 

- **Location in project:**  
  - Duplicate issues created for tests on issue board: [Unit Tests] issue (https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/5) and the linked children in the issue for the [Stacked Bar Chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) user story.   

- **Current behaviour / design (what it is now):**  
  

- **Why this is technical debt:**  
  

- **Impact if we leave it as-is:**  
  

- **Proposed high-level remediation:**  
  
  - Related tech tasks: **TO-DO**


- **3:** 

TO-DO

- **4:**

TO-DO