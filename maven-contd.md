Now maven has lifecycles
1. clean
2.default
3.site

** Clean removes all already stored in target folder

*** default has the following phases

1.validate (this checks to see that all parameters are available)
2.compile  (compiles source code and creates dot class files. this dot class files are intermediary files for output)
3.test ( this shows all stages from validate-default compile- default test)
4.package  ( it uses the .class files to produce the jar output files)  mvn clean package is done to generate a new jar file

***  mvn clean install  ( installs from A to Z and moving the output code into a repository for execution with production of .m2 )

now to remove any file here we use: rm -rf "pom_exlfff"

lifecycle

Clean: it cleans all contents of the folders already:

Default lifecycle: ist phase is validate- compile - test - package.

.class files must be created for any implementation to be successful

we did1. mvn validate  : it was a sucess
         mvn compile : this will validate and compile
         mvn test  : will execute all and get to test resources( default resources, default compile, default testResources will all be done)
         mvn verify : here is executes all and we can see no test to run . skipped test.
mvn package  : this generates the jar file. this is just what we want/looking for to enable our output execution. the jar file is the only file we can use to bring application.
          mvn clean install: this is a professional use command. it executes all and creates .m2 repository/folder.

why the java commands default is taking longer at ist instance than later is because it is downloading all pluggins, dependences on ist execution )


GAV
Group, Artifact, Version.  here group Calcualtor, Artifact Addition, Version: 1.0.1




when mvn clean install is executed it copies whatever is in the sample java file to root/.m2/repository(maven local repository)

[INFO] Installing /home/ubuntu/Maven_Examples/sample_java/pom.xml to /root/.m2/repository/calculator/addition/1.0/addition-1.0.pom

you see the sequence
GAV above.

Groupid: or main : calculator
Actifedid: Addition
Version id: addition -1.0.pom