To learn about script deployment and how script executions get persisted, see [[Introduction]]

## Deploy script text
```
POST /scripts
The script text is passed in the body of the request
```
Example
```
POST http://localhost:3652/scripts
var http = system.import('rockscript.io/http');
var chuckResponse = http.get({url:'http://api.icndb.com/jokes/random'});
```
Using the command line.
```
curl -X POST --data-binary @create-approval.rs localhost:3652/scripts
```
## Deploy script JSON request
Deploying a script can also be done with a JSON based HTTP POST request. 
The effect is just the same as when deploying with the text based request 
[described above](#deploy-script-text).

```
POST localhost:3652/command
Content-Type: application/json
{ "deployScript" {
    "script": "script text"
}}
```

On the command line it is less practical compared to the [deploy script text](#deploy-script-text) because the script text can't be loaded from a file and quotes may have to be encoded.

```
curl -X POST -H Content-Type:application/json -d {deployScript:{script:"script text"}} localhost:3652/command
```

## Start a script execution

```
POST localhost:3652/command
Content-Type: application/json
{ "startScript" {
    "scriptId": "s347",
    "input": "optional. any json value can be provided"
}}
```

For more about `input`, see also [system.input](https://github.com/RockScript/server/wiki/RockScript-language#system-import)

On the command line this looks like:
```
curl -X POST -H Content-Type:application/json -d {startScript:{scriptId:"s1"}} localhost:3652/command
```

## End an activity
```
POST localhost:3652/command
Content-Type: application/json
{ "endActivity" {
    "scriptExecutionId": "se7834",
    "executionId": "e897",
    "result": "optional. any json value can be provided"
}}
```

```
curl -X POST -H Content-Type:application/json -d {endActivity:{scriptId:"s1": executionId:"e98"}} localhost:3652/command
```
