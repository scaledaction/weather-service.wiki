###reference.conf values must also appear under the project bin dir. 
You many need to perform any or all of the following steps:

* (Eclipse, right click on project) Make sure that the resources dir appears in -> properties -> Java Build Path -> source 

* (shell, in project) sbt "eclipse with-source-true"

* (Eclipse, right click on project) -> refresh

* (Eclipse, top menu) -> Project -> clean 