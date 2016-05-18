1. Download and install Git - https://git-scm.com/downloads (64 bit - https://github.com/git-for-windows/git/releases/download/v2.8.1.windows.1/Git-2.8.1-64-bit.exe) Used all default install options 
2. Download and install Java JDK - (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (64 bit - http://download.oracle.com/otn-pub/java/jdk/8u91-b14/jdk-8u91-windows-x64.exe) Used all default install options 
3. Download and install Scala (http://www.scala-lang.org/download/)
4. Download winutils.exe and setup HADOOP_HOME (https://slack-redir.net/link?url=https%3A%2F%2Fblogs.msdn.microsoft.com%2Farsen%2F2016%2F02%2F09%2Fresolving-spark-1-6-0-java-lang-nullpointerexception-not-found-value-sqlcontext-error-when-running-spark-shell-on-windows-10-64-bit%2F&v=3)
5. Download and install community edition of IntelliJ - https://www.jetbrains.com/idea/download/index.html#section=windowsUsed all default install options 
6. On first launch:
  1. Selected "I do not have a previous version of IntelliJ..."
  2. No changes to default plugins
  3. On featured plugins, Install Scala
  4. On start/splash screen select Check out from Version Control -> GitHub
  5. Enter login credentials, enter master password, and check off Encrypt with OS user credentials
  6. Select nextgendata repository
  7. Create the missing IdeaProjects folder under your home directory
  8. Click clone, then yes to open project
  9. Click yes for prompt to create project from imported files
  10. Your project root directory should be selected by default, click OK
  11. Select Import module from external model, and then select SBT
  12. On next screen you may have to define the JDK (on my system C:\Program Files\Java\jdk1.8.0_91)
  13. Click finish
  14. Please wait while dependencies are downloaded and project is built
  15. Error/warning message will pop-up in top right, click add root
  16. On next screen when asked which modules to import, leave both nextgendata and nextgendata-build checked and click OK
  17. Hit Alt-1 to open the project navigator window
  18. Wait for indexing and rest of modules to finish downloading (see status bar at bottom)

Try executing the unit tests or test job

If you are having difficulties with your setup, I suggest deleting the root project directory then try again, starting from step 6iv