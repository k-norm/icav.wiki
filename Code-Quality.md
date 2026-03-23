### Technical Dept: 

### Issue 1: Long function  
**Category:** Code Quality  


### Location in project:  
**Code:**  
[`ca.uoguelph.socs.cis3760.icav.service.FacilityConditionService`](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/blob/4bb4488889f6145df2e9f732ce8c81284f57daae/backend/src/main/java/ca/uoguelph/socs/cis3760/icav/service/FacilityConditionService.java)  
Function of interest: `getFacilityScatterData()`  

### Current behaviour / design (what it is now):  
The `getFacilityScatterData()` method retrieves facility condition and accessibility data from two repositories, converts both datasets into maps, filters matching provinces, calculates accessibility and condition percentages, and constructs `FacilityScatterData` objects for each province. All of this logic is implemented within a single method using stream operations and inline calculations.

### Why this is technical debt:  
This issue corresponds to the **“long function”** and **lack of modularization** examples from the Technical Debt document. The method violates the **Single Responsibility Principle (SRP)** from SOLID design, as it performs multiple distinct tasks (data retrieval, transformation, calculation, and object construction) instead of focusing on one responsibility.  

---

### Impact if we leave it as-is:  
Leaving this as-is increases maintenance difficulty and the likelihood of bugs. Any future changes, such as modifying how percentages are calculated or adding new data fields, will require editing a large, complex method, increasing the risk of introducing errors. It also makes testing more difficult, since individual pieces of logic cannot be easily isolated. Over time, this will slow down development.

---

### Proposed high-level remediation:  
Refactor the method into smaller, well-defined helper functions that each handle a single responsibility. For instance:
- Separate data retrieval from transformation logic 
- Move object construction into a helper function  

The refactored design should result in shorter, more readable methods where each function has a clear purpose. 

Link to one or more tech tasks that would implement the fix:

Related tech tasks: [TO DO: once tech tasks have been implemented from this]

- **2: Team & Process Debt Category**

Issue:
Reason:
Fix:

- **3:** 

Issue:
Reason:
Fix:

- **4:**

Issue:
Reason:
Fix: