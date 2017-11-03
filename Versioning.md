### Why

One scriptVersion can have many versions.   This is because previously 
started scriptVersion executions still need to run a long time in the 
old version of the scriptVersion while new scriptVersion executions need to 
start in the new version. 

### Name based versioning

For now, the server only stores scriptVersion versions.  This may 
change.  When a scriptVersion is deployed, a scriptVersion version is created 
and the name is used to calculate the version.  The server considers 
all the deployed scriptVersions with the same name and assignes the next 
version number starting from 1.

### Start a scriptVersion execution in the latest version

The [API command to start a scriptVersion execution](https://github.com/RockScript/server/wiki/RockScript-API#start-a-scriptVersion-execution)
can be given a name instead of an id.  In that case scriptVersion execution 
will use the latest deployed version for that name. 

### Fixed scriptVersion version for each execution

Once a scriptVersion is started in a certain version it can't be upgraded 
for now.
