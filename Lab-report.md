Welcome to the lab5-maven-5930-f21-Connor618 wiki!

Results of Maven Clean:

Maven-Clean took a snapshot of the current lab & downloaded a copy of the lab from our repository. It then deleted this repository & confirmed that the build was successful with a total time of 1.008 seconds, finishing on today's date & time. 

Results of Maven Build:

a. The Build was successful

b. According to the output, the Maven file has been saved in the repository file under a file named "target" & then under a file named "class." After looking in my file explorer, I noticed I also needed to go into edu/studio/sample to get to the *.class file. 

c. There is 1 Compiled Source Class & 0 compiled test classes so far.

d. Output from Eclipse:

[INFO] Scanning for projects... 
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
[INFO] Deleting C:\Users\conno\OneDrive\Documents\GitHub\CSC 5930 Fall 2021\lab5-maven-5930-f21-Connor618\target
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory C:\Users\conno\OneDrive\Documents\GitHub\CSC 5930 Fall 2021\lab5-maven-5930-f21-Connor618\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to C:\Users\conno\OneDrive\Documents\GitHub\CSC 5930 Fall 2021\lab5-maven-5930-f21-Connor618\target\classes
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  1.557 s
[INFO] Finished at: 2021-10-21T15:05:20-04:00
[INFO] ------------------------------------------------------------------------

4. Now, there is a Classes & a test-classes folder in the target folder.

5. 

a. After recompiling twice, there is now a number of new folders in the Target folder including: "generated-sources", "genereated-test-sources", "maven-status", & "surefire-report".

b. The output says that the test was run & says that there were no failures, errors or skips. I'm not sure if this 'confirms' that the test was a success but it does mean that it didn't cause any obvious issues. 

c. Only one test called "edu.studio.sample.SampleTest" was run.

d. 4 plugins were found: maven-surefire-plugin, maven-compiler-plugin, maven-clean-plugin, & maven-resources-plugin

6.

a. The final output is a JAR file containing a snapshot of the lab.

b. The maven-jar-plugin is used to perform this final 

c. The JAR file contains the *.class file for the tests. This includes all of the files and items within the edu file.

7. Output: Hello Maven

8. In this lab, I was able to learn how to run unit tests in & create .class files from Maven.


