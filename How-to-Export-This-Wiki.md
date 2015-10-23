# Purpose
To provide a simple process to generate portable documentation.

# Prerequisites
* [Gradle](https://gradle.org/) (using 2.2.1 at the time of this writing, 1/26/15)

# Build Instructions
1. Open the Windows command prompt
2. Set your working directory to the main folder for the wiki's repo

  [[img/gradle_1.png]]

3. Execute the command _gradle run_ to execute the _run_ task in build.gradle. This will compile the markdown files and generate the PDFs.

  [[img/gradle_2.png]]

4. Find the PDF files in the _docgen_ folder

  [[img/gradle_3.png]]

# java.lang.StackOverFlowError
For an unknown reason, the Gradle script will sometimes abort with a stack overflow error. This does not seem to happen consistently. If it does happen, just rerun the script and it should succeed. 

[[img/gradle_4.png]]