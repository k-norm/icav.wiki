### Technical Debt Analysis: 

##### Issue 1: Long function (Code Quality)

- **Category:** Code Quality  

- **Location in project:**  
  - Code: [FacilityConditionService.java](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/blob/4bb4488889f6145df2e9f732ce8c81284f57daae/backend/src/main/java/ca/uoguelph/socs/cis3760/icav/service/FacilityConditionService.java)  
  - Function: `getFacilityScatterData()`  

- **Current behaviour / design (what it is now):**  
  The `getFacilityScatterData()` method retrieves facility condition and accessibility data from two repositories, converts both datasets into maps, filters matching provinces, calculates accessibility and condition percentages, and constructs `FacilityScatterData` objects. All of this logic is handled within a single method using stream operations and inline calculations.

- **Why this is technical debt:**  
  This issue matches the “long function” and lack of modularization examples from the Technical Debt document. The method violates the Single Responsibility Principle (SRP), as it performs multiple responsibilities including data retrieval, transformation, calculation, and object construction. Additionally, embedding complex logic within stream lambdas reduces readability and makes the code harder to test and maintain.

- **Impact if we leave it as-is:**  
  This increases maintenance difficulty and the likelihood of bugs. Future changes (e.g., modifying calculations or adding new data fields) will require editing a large, complex method, increasing the risk of errors. It also makes testing more difficult since logic cannot be easily isolated, slowing development and making debugging more time-consuming.

- **Proposed high-level remediation:**  
  Refactor the method into smaller, modular helper functions that each handle a single responsibility. For example, separate data retrieval, map creation, percentage calculations, and object construction into distinct methods. This would improve readability, reusability, and testability. Completion would be indicated by shorter, clearer methods and preserved functionality.  
  - Related tech tasks: **TO-DO**

##### Issue 2: Duplicate issues on issue board (Team & Process Debt Category)

- **Category:** Team & Process Debt Category: Ambiguous tasks

- **Location in project:**  
  - Process: Duplicate issues created for tests on issue board: [Unit Tests](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/5) issue and the linked children in the issue for the [Stacked Bar Chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) user story.   

- **Current behaviour / design (what it is now):**    
The current process reflects two conflicting issues on our sprint 5 issue board that essentially references the same thing: unit tests. One issue is dedicated to unit tests, while additional overlapping tasks appear within a user story. This creates redundancy, where the same work is being tracked in more than one place without a clear single source of truth. The Unit Tests issue contains the information on unit testing provided during one of the first sprints. And since the following sprints, including sprint 5, required testing as well, while maintaining the same standards as a minimum grading expectation, the requirements were copied so the team could keep stay on top of what needed to be implemented and how. However, this was added in the wrong issue, and if you go to view the linked child issues (e.g. [backend tests](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/work_items/6)), you will see little to no documentation explaining how the tests should be implemented.  

- **Why this is technical debt:**  
This reflects process-related technical debt, specifically poor task organization and lack of clear issue tracking practices. In the technical debt doc, this can fall under ambiguous tasks. This indicates a breakdown in agile project management practices, where issues should be well-scoped, non-duplicative, and clearly linked. Without proper structure, the team loses traceability and clarity in its development process. 

- **Impact if we leave it as-is:**  
This creates confusion about task ownership and progress tracking. Team members may duplicate work, miss required testing, or update only one of the issues, leading to inconsistent project documentation. Over time, this can slow down development and raise the risk of incomplete or improperly tested features. 

- **Proposed high-level remediation:**  
  
  - Consolidating duplicate issues into one primary issue with properly linked sub-tasks  
  - Defining clear guidelines for when to create standalone issues vs. sub-issues  
  - Regularly reviewing and cleaning up the issue board during sprint meetings  
 
  - Related tech tasks: **TO-DO**

##### Issue 3: 

- **Category:** 

- **Location in project:**  
     

- **Current behaviour / design (what it is now):**    


- **Why this is technical debt:**  


- **Impact if we leave it as-is:**  


- **Proposed high-level remediation:**  
 
  - Related tech tasks: **TO-DO**


##### Issue 4: 

- **Category:** 

- **Location in project:**  
     

- **Current behaviour / design (what it is now):**    


- **Why this is technical debt:**  


- **Impact if we leave it as-is:**  


- **Proposed high-level remediation:**  
 
  - Related tech tasks: **TO-DO**