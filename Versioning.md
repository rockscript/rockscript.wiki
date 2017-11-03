### Why

One script can have many versions.   This is because previously 
started script executions still need to run a long time in the 
old version of the script while new script executions need to 
start in the new version. 

### Name based versioning

For now, the server only stores script versions.  This may 
change.  When a script is deployed, a script version is created 
and the name is used to calculate the version.  The server considers 
all the deployed scripts with the same name and assignes the next 
version number starting from 1.

### Start a script execution in the latest version

The [API command to start a script execution](https://github.com/RockScript/server/wiki/RockScript-API#start-a-script-execution)
can be given a name instead of an id.  In that case script execution 
will use the latest deployed version for that name. 

### Fixed script version for each execution

Once a script is started in a certain version it can't be upgraded 
for now.
