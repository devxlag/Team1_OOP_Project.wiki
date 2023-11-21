# Major Requirements and Use Cases   

## Functional Requirements   
* Acceptance of Student Submissions   
One of the most important functional needs is the ability to accept student submissions in zipped files quickly. This main feature makes sure that students have an easy way to turn in their assignments, which sets the stage for further processing and assessment.   
   
* Extraction and Processing   
The capacity to process zero or more Java files in a student submission is essential to the system's operation. This is a crucial step in the evaluation process, where the system goes over the given code and evaluates different areas of programming.   
   
* Comprehensive Evaluation   
One essential functional requirement is to thoroughly test Java classes. Important components including naming standards, types, method behavior, and inheritance hierarchies are covered in this comprehensive evaluation. Through close examination of these elements, the system guarantees a comprehensive and detailed assessment of the code that is turned in.   
   
* Report Generation   
Not only is the system's ability to produce a well-formatted PDF report useful, but it is also an essential output. The physical result of the evaluation is this report, which lists the test results and provides feedback for failed tests. The report is conveniently kept in the same directory as the student's Java files, complete with the student ID for easy access.   
   
* Overall Score Calculation   
The system's ability to use the assignment rubric to determine an overall score for each submission is a crucial functional need. In addition to a single score, a thorough analysis of the marks awarded for each class's tests is considered essential. This aspect adds to more complex analysis by providing insightful information about how well each component performs on its own.   
   
* Test Suite for Performance Evaluation   
The system's scalability and resilience are guaranteed via a specific test suite intended for performance assessment. The purpose of this functional criterion is to verify the system's scalability and efficiency, which are essential for managing fluctuating workloads.   
   
## Non-Functional Requirements   
The system must fulfill non-functional requirements that highlight its overall functionality and user experience in addition to its functional needs.   
   
The non-functional needs are highlighted by the system's dedication to correctness as the top evaluation priority and its capacity to manage zero or more submissions with ease. All these aspects work together to make the Automated Judge System dependable, accurate, and easy to use.   
   
  
## Use Case: Assignment Submission Processing   

**Actors:**   
* Student
* Automated Judge System   
   
**Type:** Primary    

### Description:   
The student submits a zipped file containing Java program files for Assignment 1. The Automated Judge System extracts and processes the files, and conducts a thorough evaluation of naming conventions, data types, method behavior, and inheritance hierarchies. A well-structured PDF report is then generated, presenting detailed test results and constructive feedback. The system calculates an overall score using the assignment rubric and stores the report in the same directory, tagged with the student ID for easy identification. If the student submits a corrupted or unsupported zipped file, the Automated Judge System detects the issue, notifies the student, and refrains from further processing or evaluation.
  
   
## Target students   
Primary users are students enrolled in Object-Oriented Programming 1 courses. The system caters to users with varying levels of programming expertise, ensuring a valuable learning experience.   