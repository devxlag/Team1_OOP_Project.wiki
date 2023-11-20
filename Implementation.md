# Implementation
In this section, we explore the real-world applications of putting into practice the automated judge system created to assess assignments turned in for Object-Oriented Programming 1. We provide a thorough tutorial that walks you through the process of setting up and using the system efficiently. This documentation tries to make the implementation process as simple as possible, covering tasks like cloning the GitHub source, setting dependencies, and running the automated judge system. The codebase is organized for readability and extensibility by using essential design patterns and SOLID design principles. Users will gain comprehensive understanding of the assignment evaluation procedure, which includes the creation of an orderly PDF report with test results and remedial comments. Incorporating a test suite also guarantees the system's reliable operation. 



## How to Run the Automated Judge System

1. Open Project in Visual Studio Code:
Launch Visual Studio Code.
Access the Source Control tab.
Clone the GitHub repository using the URL: https://github.com/devxlag/Team1_OOP_Project.git.
Install Extensions:

2. Verify the installation of necessary extensions, such as the Java Extension Pack, from the Extensions view (Ctrl+Shift+X).
Ensure Java and Maven are Installed:

3. Confirm that Java and Maven are installed by running the following commands in the integrated terminal:
bash: java -version, mvn -version

4. Run the Automated Judge System:
Navigate to the SubmissionProcessor class.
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

3.Java Development Kit (JDK):
Install the Java Development Kit. The system is implemented in Java, and the JDK is necessary for compiling and running Java code. 

4. Maven:
Install Maven for managing project dependencies and building the project. 

5. Visual Studio Code Extensions:
Check for the presence of essential extensions, particularly the Java Extension Pack, in Visual Studio Code. Install them from the Extensions view if needed.

6. Assignment Files:
Prepare assignment files in a zipped format. The automated judge system will prompt you to select the assignment to be submitted during runtime.

7. 
