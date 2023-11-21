# The Design Patterns used are the Composite, Facade, Observer and Decorator patterns.
**Composite Pattern:**   
The Composite pattern allows treating individual objects (leaves) and compositions of objects (composites) uniformly. This allows clients to treat both composites and individual objects identically. 
In the code, ZipFile represents a composite that contains JavaFiles (leaves). Both ZipFile and JavaFile implement the AbstractFile interface, allowing clients to treat them uniformly.
Benefits:
* 	Enables treating individual objects and compositions of objects uniformly. 
* 	Simple and flexible object structure 
* 	Simplifies the client code that interacts with objects uniformly, whether they are composites or leaves.
* 	Reduces complexity by composing objects recursively

**Facade Pattern:**  
The Facade pattern provides a simple interface to a complex subsystem. It decouples clients from the internal components of the subsystem.
In the code, Evaluator represents a facade that provides simple access to the subsystem comprising ScoreCalculator, Feedback, PDFBaseDecorator, ZipSubmissionProcessor, DummyFileGenerator, TestRunner, JavaFileCompiler, Submission, TestResult, ZipFile, JavaFile, and AbstractFile. 
Benefits: 
* 	Decouples the client from the complexities of the subsystem, promoting flexibility and maintainability.   
* 	Provides a unified and simplified interface to a set of interfaces in a subsystem.   
* 	Promotes weak coupling between subsystem and client.   
* 	More readable, maintainable client code.   
* 	Reduces the complexity and dependencies for the client code.   

**Observer Pattern:**  
The Observer pattern defines one-to-many dependencies between objects to allow one object (subject) to notify other objects (observers) about state changes.
In the code, Evaluator implements the EvaluatorSubject interface. ScoreCalculator, Feedback, PDFBaseDecorator and ZipSubmissionProcessor implement the EvaluatorObserver interface. This allows the Evaluator to notify the other objects about state changes.
Benefits:
* 	Promotes loose coupling between the subject (Evaluator) and its observers (ScoreCalculator, Feedback, PDFBaseDecorator, ZipSubmissionProcessor). *       Flexible notification mechanism
* 	Facilitates distribution of event handling
* 	Allows real-time updates to multiple objects based on changes in the subject

**Decorator Pattern:**   
The Decorator pattern dynamically adds responsibilities to an object without modifying its code. It provides flexibility to enhance functionality.
In the code, FeedbackFormatDecorator extends the PDFBaseDecorator which contains the PDFPrinter concrete component. This dynamically enhances the PDFPrinter with new data formatting functionality.
Benefits: 
* 	Allows the dynamic addition of new functionalities to objects.
* 	Supports flexible combinations of functionalities through the use of decorators.
* 	Avoids subclassing complexity.
* 	Enhances flexibility and subclassing.
* 	Conforms to the open/closed principle by allowing the addition of new decorators without modifying existing code.
	
By applying the Composite, Facade, Observer, and Decorator design patterns, the code achieves increased flexibility, maintainability, extensibility, and a clear separation of concerns.

## Conformance to SOLID
The design of our automated judge system reflects a commitment to SOLID principles.   
   
**Single Responsibility Principle (SRP):**   
Each class within the system adheres to the SRP by having a well-defined responsibility:   
For example:   
   
* The AbstractFile class represents the individual files within a submission, adhering to SRP by encapsulating file-related functionality.   
* Evaluator acts as a facade, offering a simplified interface for evaluating student submissions. This aligns with SRP by abstracting the complexity of the underlying subsystem.   
* The Feedback class generates feedback for student submissions based on evaluation results, maintaining SRP by focusing solely on feedback generation.
   
**Open/Closed Principle (OCP):**   
The design facilitates extension without modification:   
   
* ZipFile and JavaFile:     
New file types or file processing strategies can be added without modifying existing ZipFile and JavaFile classes.   

* Evaluator(EvaluatorObserver, EvaluatorSubject):   
Permits the integration of new evaluation functionalities, and enables the addition of new observers or components within the observer pattern without altering existing classes supporting the open/closed principle.   
   
* FeedbackFormatDecorator, PDFBaseDecorator:      
Supports the dynamic addition of new decorators without modifying the existing code.   



**Liskov Substitution Principle (LSP):**   
The design enables the substitution of instances without affecting system correctness:   
   
* ZipFile and JavaFile:   
Instances of ZipFile and JavaFile can be substituted for the common interface AbstractFile without issues.   
   
* FeedbackFormatDecorator and PDFBaseDecorator:   
Decorators can be substituted for the PDFBaseDecorator without affecting the overall functionality of the system.

* EvaluatorObserver and EvaluatorSubject:   
Objects conforming to EvaluatorSubject and EvaluatorObserver interfaces can be substituted within the observer pattern.   


**Interface Segregation Principle (ISP):**   
_In the code, all interfaces are tailored to specific needs, promoting a clear separation of concerns:_   
   
* The AbstractFile interface includes only methods that are relevant to file representation, adhering to ISP by avoiding unnecessary responsibilities.   

* The Evaluator interface provides a unified facade tailored to the needs of clients, avoiding unnecessary methods or dependencies.   

* The EvaluatorSubject and EvaluatorObserver interfaces are specific to their respective roles, adhering to the ISP.   

* Decorator interfaces are designed with specific responsibilities, ensuring that implementing classes only include methods relevant to their roles.   
   

**Dependency Inversion Principle (DIP):**   
_Abstractions are favored over concrete details:_   
   
* High-level modules, like the Evaluator facade, depend on abstractions rather than specific details. This strategic dependency on abstractions, such as subsystem components and interfaces, enhances flexibility and reduces dependencies.

* In the Observer pattern, seen in the Evaluator, this principle ensures that high-level modules rely on abstract observer interfaces, facilitating easier adaptation to changes.

# Class Diagram
![OOP2_Team1_Project drawio (1)](https://github.com/[Class Diagram](https://drive.google.com/file/d/1TcAOzeEbTuRqyQJR5enE3cMxVjAyq90R/view?usp=sharing)devxlag/Team1_OOP_Project/assets/133901698/93d12969-ec06-472a-addb-239c8b6a37a6)