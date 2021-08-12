# 1. Scope and Overview <br>
This document aims to expose the testing strategy outlined for the Orb project, a new kind of observability platform that helps operators, developers, and end users understand their networks, distributed applications, and traffic flows in real time. The people involved in the processes described below are the developers, the QAs, the management and the PO. <br>
# 2. Test Approach <br>
### 2.1 Unity test: <br>
 - Automated process; <br>
 - Has to guarantee functionality of the code, with each function tested; <br>
 - Carried by the developers. <br>
### 2.2 Integration test: <br>
 - Automated process; <br>
 - Has to guarantee the correct integration between back and front-end; <br>
 - Carried by the developers. <br>
### 2.3 API test: <br>
 - Automated process; <br>
 - Has to ensure that the APIs requests are correctly working. <br>
 - Carried by the QA. <br>
### 2.4 UI test: <br>
#### - 2.4.1 First step: <br>
 - Manual process; <br>
 - Has to ensure that the UI layer is being correctly displayed and the functionalities are working properly; <br>
 - The artifacts of this process can be used as a base to user guide documentation. <br>
 - Carried by the QA. <br>
#### - 2.4.2 Second step: <br>
 - Automated process <br>
 - This step aims to automate some UI test scenarios in order to in order to expedite and improve the releases quality; <br>
 - Carried by the QA. <br>
 
# 3. Test Environment <br>
At least one test environment is needed for the QA to use. This environment needs an API, a UI and a Pktvisor available to run against the tests. In order to guarantee that the UI is exactly what the PO wants, we need to have access to the figma’s documents, also we need a document on the repository to register the results of the manual tests.<br>

# 4. Testing Tools <br>
#### 4.1 Database validation tool <br>
 - PostgreSQL explorer on VSCode should be used. <br>
#### 4.2 A testing tool for UI automated tests in general. <br>
 - Python should be used with the Behave testing library (selenium, request, etc.) <br>
#### 4.3 The same task tracking tool used by the team will be used for bug tracking and task management. <br>
 - The documentation at the start should be on the Wiki as part of the repository. <br>
 - The bugs and tasks will be on project board on the same repo. <br>

# 5. Risk Analysis <br>
The tests will be done one sprint after the development sprint, so delays during the development phase could propagate  to the testing phase. <br>
 - Using figma to define scenarios <br>
 - Test in local applications based on the developers branches <br>
