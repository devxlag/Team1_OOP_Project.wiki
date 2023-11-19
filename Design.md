Design patterns used, Conformance to SOLID, Class Diagram

# The Design Patterns used are the Composite, Facade, and Observer patterns.
Composite Pattern:   
The Composite pattern allows treating individual objects (leaves) and compositions of objects (composites) uniformly. This allows clients to treat both composites and individual objects identically. 
In the code, ZipFile represents a composite that contains JavaFiles (leaves). Both ZipFile and JavaFile implement the AbstractFile interface, allowing clients to treat them uniformly.
Benefits:
* 	Enables treating individual objects and compositions of objects uniformly. 
* 	Simple and flexible object structure 
* 	Simplifies the client code that interacts with objects uniformly, whether they are composites or leaves.
* 	Reduces complexity by composing objects recursively

Facade Pattern:   
The Facade pattern provides a simple interface to a complex subsystem. It decouples clients from the internal components of the subsystem.
In the code, Evaluator represents a facade that provides simple access to the subsystem comprising ScoreCalculator, Feedback, PDFBaseDecorator, ZipSubmissionProcessor, DummyFileGenerator, TestRunner, JavaFileCompiler, Submission, TestResult, ZipFile, JavaFile, and AbstractFile. 
Benefits: 
* 	Decouples the client from the complexities of the subsystem, promoting flexibility and maintainability.   
* 	Provides a unified and simplified interface to a set of interfaces in a subsystem.   
* 	Promotes weak coupling between subsystem and client.   
* 	More readable, maintainable client code.   
* 	Reduces the complexity and dependencies for the client code.   

Observer Pattern:   
The Observer pattern defines one-to-many dependencies between objects to allow one object (subject) to notify other objects (observers) about state changes.
In the code, Evaluator implements the EvaluatorSubject interface. ScoreCalculator, Feedback, PDFBaseDecorator and ZipSubmissionProcessor implement the EvaluatorObserver interface. This allows the Evaluator to notify the other objects about state changes.
Benefits:
* 	Promotes loose coupling between the subject (Evaluator) and its observers (ScoreCalculator, Feedback, PDFBaseDecorator, ZipSubmissionProcessor). *       Flexible notification mechanism
* 	Facilitates distribution of event handling
* 	Allows real-time updates to multiple objects based on changes in the subject

Decorator Pattern:   
The Decorator pattern dynamically adds responsibilities to an object without modifying its code. It provides flexibility to enhance functionality.
In the code, FeedbackFormatDecorator extends the PDFBaseDecorator which contains the PDFPrinter concrete component. This dynamically enhances the PDFPrinter with new data formatting functionality.
Benefits: 
* 	Allows the dynamic addition of new functionalities to objects.
* 	Supports flexible combinations of functionalities through the use of decorators.
* 	Avoids subclassing complexity.
* 	Enhances flexibility and subclassing.
* 	Conforms to the open/closed principle by allowing the addition of new decorators without modifying existing code.
	
By applying the Composite, Facade, Observer, and Decorator design patterns, the code achieves increased flexibility, maintainability, extensibility, and a clear separation of concerns.
