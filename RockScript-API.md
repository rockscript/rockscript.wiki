To learn about script deployment and how script executions get persisted, see [[Introduction]]

## Deploy a script

Deploy a script using the command line.
```
curl -X POST --data-binary @create-approval.rs localhost:3652/scripts
```

This results in a HTTP request that looks like this
```
POST http://localhost:3652/scripts
var http = system.import('rockscript.io/http');
// the rest of the script content
```

## Start a script execution

```
curl -X POST -H Content-Type:application/json -d {startScript:{scriptId:"s1"}} localhost:3652/command
```

## End an activity

```
curl -X POST -H Content-Type:application/json -d {endActivity:{scriptId:"s1": executionId:"e98"}} localhost:3652/command
```
