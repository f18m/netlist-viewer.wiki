Steps:

1. update in src/app.cpp macro constants the version of the software and its copyright year.
1. update in distrib/setup.nsi the version of the software.
1. commit the changes to master.
1. verify the CI pipeline is green, then download the Windows installer and Linux binary attached as artifact to the last run. 
1. create a new GH release, provide a changelog and attach the Windows installer and Linux binary.