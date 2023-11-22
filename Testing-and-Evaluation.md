## Test Cases and Suites
To ensure that our automated judge system is functional, comprehensive test cases and suites have been developed. These test cases and suites, available in the project's GitHub repository under the path src/test/java/team1project, cover various aspects of the assignment evaluation process. From ensuring adherence to coding conventions to validating the expected behavior of methods and classes, the functionality test cases provide a comprehensive examination of the system's capabilities.                        
   
1. In the first test case, a successful submission and evaluation are simulated. A student submits a well-formed, zipped file containing properly formatted Java files. The automated judge system then extracts and processes the files, conducting a thorough evaluation of Java classes based on coding conventions, method behavior, and inheritance hierarchies. The system generates a detailed PDF report listing both passed and failed test cases, along with assigned marks per Java class. The overall score is calculated, and the report is stored in the same directory as the student's Java files, tagged with their ID.

2. The second test case involves a partially correct assignment submission. The student submits a zipped file with a partially correct assignment, including a naming convention error and multiple code issues. The automated judge system will attempt to process the code However, it encounters multiple errors during evaluation. The student will receive feedback on code errors. Due to the assignment's incomplete nature, a lower grade is calculated. In terms of the zip file naming convention inconsistency, the system will tag the PDF with the feedback, stating 'invalid name format'; the report will not be customized to the student (Student ID, Name, Assignment#).

3. In the third test case, an invalid assignment submission is simulated. The student submits a zipped file containing TXT files instead of Java program files. The automated judge system cannot identify the file format mismatch, hence evaluation cannot be completed because of the absence of Java files. Consequently, no report is produced as the system relies on the submission of specific Java files.

## Test Suite

In our project, we have a comprehensive test suite named `TestSuite`. This suite is designed to thoroughly test various components of our codebase. Below is the code for our test suite:

```java
package team1project;

import org.junit.runner.RunWith;
import org.junit.runners.Suite;

/**
 * TestSuite class serves as a holder for various JUnit test classes, creating a comprehensive test suite
 * to verify the functionality and correctness of different components in the team1project package.
 * This class doesn't require any code as it acts as a container for test classes.
 *
 *
 */
@RunWith(Suite.class)
@Suite.SuiteClasses({
    ZipFIleTest.class,
    FeedbackFormatDecoratorTest.class,
    ZipSubmissionProcessorTest.class,
    JavaFileTest.class,
    ScoreCalculatorTest.class,
    FeedBackTest.class,
    CleanCodeCheckerTest.class,
    DummyJavaFileGeneratorTest.class,
    JavaFileCompilerTest.class,
    PDFPrinterTest.class,
    JavaFileTest.class,
    SubmissionTest.class,
    TestResultTest.class,
})
public class TestSuite {
    // This class doesn't need to have any code; it serves as a holder for the test classes.
}

```
Integration Status: 
Unfortunately, due to time constraints, the `TestSuite` couldn't be integrated into the codebase by the project's due date. Despite this limitation, we have diligently documented each test class's purpose. This documentation ensures that future development can seamlessly incorporate these tests to maintain and enhance code quality.

However, to comprehensively test all JUnit tests included in the `TestSuite`, you can navigate to the root directory of the project in the terminal and run the following command:

```bash
mvn test
```

## Issue: Test Results Inconsistency with JUnitCore   
(Main Developer: Devon Murray)

Description: 
I observed an unexpected behavior in my testing process where the test results from the initial submission persistently influence subsequent submissions. Initially, I suspected that the state of my submission object wasn't resetting properly during each iteration of the outer loop, which calls the runTests method. Despite attempts to set objects to null, the issue persisted. After further investigation, I hypothesized that the JUnitCore instance might be retaining state across test runs.   

To confirm this hypothesis, I simplified the test scenario by focusing solely on testing the constructor of each Passenger.java file submission. In a three-submission scenario, I intentionally marked the last submission to fail and the first one to pass. Surprisingly, all tests passed. I reversed the scenario, setting the first submission to fail and the remaining two to pass, yet again, all tests failed.   

To validate my findings, I decided to run the code in the IntelliJ IDEA Debugging environment. My aim was to closely monitor the state of all attributes. Despite noticing that different JUnitCore objects were used for each test, the inconsistent test results persisted.   

This unexpected behavior raises concerns about the reliability of the testing process and suggests that there may be an issue with how JUnitCore handles states between test runs. The current state of the results working for one submission at a time defeats the purpose of the entire system. However, due to time constraints with the deadline, I withheld taking any further action on the issue. Additional investigation and potential solutions are needed to ensure accurate and independent test results for each submission.   


## Demo Video Link   
https://youtu.be/h_yqrHXFdTU


