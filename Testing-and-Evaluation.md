## Test Cases and Suites
To guarantee the robustness and correctness of the automated judge system, comprehensive test cases and suites have been developed. These test cases and suites, available in the project's GitHub repository under the path src/test/java/team1project, cover various aspects of the assignment evaluation process. From ensuring adherence to coding conventions to validating the expected behavior of methods and classes, the functionality test cases provide a comprehensive examination of the system's capabilities.
   
## Issue: Test Results Inconsistency with JUnitCore   
(Main Developer: Devon Murray)


Description: 
I observed an unexpected behavior in my testing process where the test results from the initial submission persistently influence subsequent submissions. Initially, I suspected that the state of my submission object wasn't resetting properly during each iteration of the outer loop, which calls the runTests method. Despite attempts to set objects to null, the issue persisted. After further investigation, I hypothesized that the JUnitCore instance might be retaining state across test runs.   

To confirm this hypothesis, I simplified the test scenario by focusing solely on testing the constructor of each Passenger.java file submission. In a three-submission scenario, I intentionally marked the last submission to fail and the first one to pass. Surprisingly, all tests passed. I reversed the scenario, setting the first submission to fail and the remaining two to pass, yet again, all tests failed.   

To validate my findings, I decided to run the code in the IntelliJ IDEA Debugging environment. My aim was to closely monitor the state of all attributes. Despite noticing that different JUnitCore objects were used for each test, the inconsistent test results persisted.   

This unexpected behavior raises concerns about the reliability of the testing process and suggests that there may be an issue with how JUnitCore handles states between test runs. The current state of the results working for one submission at a time defeats the purpose of the entire system. However, due to time constraints with the deadline, I withheld taking any further action on the issue. Additional investigation and potential solutions are needed to ensure accurate and independent test results for each submission.   


## Demo Video Link
For a visual representation of the system's functionality and its behavior during different scenarios, a demo video has been created. To view the demo and gain insights into the system's performance, please follow this [Demo Video Link]. The video serves as a valuable resource to understand how the automated judge system processes assignments, generates reports, and handles diverse use cases