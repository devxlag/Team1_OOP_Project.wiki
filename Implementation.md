# Implementation
In this section, we explore the real-world applications of putting into practice the automated judge system.   
   
## How to Run the Automated Judge System

1. Launch Visual Studio Code.
Access the Source Control tab.
Clone the GitHub repository using the URL: https://github.com/devxlag/Team1_OOP_Project.git.
Install Extensions:

2. Verify the installation of necessary extensions, such as the Java Extension Pack, from the Extensions view (Ctrl+Shift+X).
Ensure Java and Maven are Installed:   
   
3. Confirm that Java and Maven are installed by running the following commands in the integrated terminal:
bash: java -version, mvn -version

4. Run the Automated Judge System:
Navigate to the AutomatedJudgedSystem class.
Left-click on the file and select "Run Code" from the context menu.
Follow the Prompt:

5. The system will prompt you to select the assignment zipped file to be submitted.
Interact with the prompts by providing the necessary input assignment from your directory. 

6. Review Output:
Examine the generated PDF report in the same file location where the zipped file was located.


## Setup requirements

1. Visual Studio Code:
Ensure that Visual Studio Code is installed on your system.

2. GitHub Repository Access:
Ensure access to the GitHub repository (https://github.com/devxlag/Team1_OOP_Project.git) for cloning the project.
   
3. Java Development Kit (JDK):
Install the Java Development Kit. The system is implemented in Java, and the JDK is necessary for compiling and running Java code. 

4. Maven:
Install Maven for managing project dependencies and building the project. 

5. Visual Studio Code Extensions:
Check for the presence of essential extensions, particularly the Java Extension Pack, in Visual Studio Code. Install them from the Extensions view if needed.

6. Assignment Files:
Prepare assignment files in a zipped format. The automated judge system will prompt you to select the assignment to be submitted during runtime.

### Minor Issue:
There is a spelling error in the Evaluator constructor that will cause a submitted "LuggageManagementSystem.java" file to not be extracted by the ZipSubmissionProcessor
````java

public Evaluator() {       
        requiredFiles = new ArrayList<>();
        requiredFiles.add("Passenger.java");
        requiredFiles.add("Flight.java");
        requiredFiles.add("LuggageSlip.java");
        requiredFiles.add("LuggageManifest.java");
        requiredFiles.add("LuggageManagmentSystem.java"); //add an 'e' to this word eg. LuggageManagementSystem.java

        javaFileCompiler = new JavaFileCompiler();
        testRunner = new TestRunner();
        dummyJavaFileGenerator = new DummyJavaFileGenerator();

    }
````