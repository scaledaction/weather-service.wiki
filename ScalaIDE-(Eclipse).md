###reference.conf values must also appear under the project bin dir. 
You many need to perform any or all of the following steps:

* Make sure that the resources dir appears in Eclipse project -> properties -> Java Build Path -> source (right click on project)

* sbt "eclipse with-source-true" (shell)

* Project -> refresh (right click on project)

* Eclipse -> Project -> clean (top menu)