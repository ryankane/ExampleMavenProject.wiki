1. In Windows Command Line
 
  * `mkdir C:\dev\code`
  * `cd C:\dev\code`
 
2. In Git Bash
  * `cd /c/dev/code`
  * `git clone git@github.com:ryankane/ExampleMavenProject.git`
  * 'cd ExampleMavenProject'
  * `git checkout -b test`
 
3. In Windows Command Line
 
  * `mvn eclipse:eclipse`
 
4. In Eclipse
 
  * _**Open**_ workspace `C:\dev\code`
  * _**Import**_ new Maven project
  * _**Navigate**_ to `C:\dev\code`
  * _**Select**_ _ExampleMavenProject_
 
5. In Windows Command Line
 
  * `mvn install`
  * `java -jar target\ExampleMavenProject-0.0.1-SNAPSHOT-jar-with-dependencies.jar`
