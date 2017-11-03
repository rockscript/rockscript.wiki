Here's a scriptVersion that we'll create a test for:

```javascript
var http = system.import('rockscript.io/http'); 
var country = http 
  .get({url: 'http://localhost:4000/ole'}) 
  .body.country;
```

We deploy this scriptVersion and give it the name `The Script.rs` with a HTTP POST like this:

```
POST localhost:3652/command
Content-Type:application/json
{ "saveScript": { 
    "scriptName": "The Script.rs",
    "scriptText": "var http = system.import('rockscript.io/http'); \nvar country = http\n  .get({url: 'http://localhost:4000/ole'})\n  .body.country;",
    "activate": true
}
```

Here's a test for the scriptVersion:

```javascript
var test = system.import('rockscript.io/test'); 
var scriptExecution = test.start({ 
  scriptName: 'The Script.rs', 
  skipActivities: true}); 
test.assertEquals(scriptExecution.variables.country, 'The Netherlands');
```

We deploy this test scriptVersion and give it the name `The Test.rst` with a HTTP POST like this:

```
POST localhost:3652/command
Content-Type:application/json
{ "deployScript": { 
    "scriptName": "The Test.rs",
    "scriptText": "var test = system.import('rockscript.io/test');\nvar scriptExecution = test.start({\n  scriptName: 'The Script.rs',\n  skipActivities: true});\ntest.assertEquals(scriptExecution.variables.country, 'The Netherlands');"
}}
```

We can then run a test suite like this

```
POST localhost:3652/command
Content-Type:application/json
{ "runTests": {
    "tests": "*.rst"
}}
```

Here's the curl command to run the test suite.
 
```
curl -X POST -H Content-Type:application/json -d {runTests:{test:"*.rst"}} localhost:3652/command
```

Running the test suite will return the test results in JSON.  
The test results JSON is an array.  Each element has an 
`events` array which can be considered the logs.  And 
also if something went wrong with the test assertion or 
with the scriptVersion that was executed, there is at the end 
an `error` field.   

```json
[
  {
    "events": [
      {
        "scriptStarted": {
          "scriptExecutionId": "se1",
          "scriptId": "s2",
          "scriptName": "The Script Test.rst"
        }
      },
      {
        "variableCreated": {
          "scriptExecutionId": "se1",
          "executionId": "e1",
          "variableName": "test",
          "valueJson": {
            "start": "rockscript.io/test/start",
            "assertEquals": "rockscript.io/test/assertEquals"
          }
        }
      },
      {
        "activityStarted": {
          "scriptExecutionId": "se1",
          "executionId": "e7",
          "activityName": "rockscript.io/test/start",
          "args": [
            {
              "scriptName": "The Script.rs",
              "skipActivities": true
            }
          ]
        }
      },
      {
        "scriptStarted": {
          "scriptExecutionId": "se2",
          "scriptId": "s1",
          "scriptName": "The Script.rs"
        }
      },
      {
        "variableCreated": {
          "scriptExecutionId": "se2",
          "executionId": "e1",
          "variableName": "http",
          "valueJson": {
            "get": "rockscript.io/http/get"
          }
        }
      },
      {
        "activityStarted": {
          "scriptExecutionId": "se2",
          "executionId": "e9",
          "activityName": "rockscript.io/http/get",
          "args": [
            {
              "url": "http://localhost:4000/ole"
            }
          ]
        }
      },
      {
        "activityWaiting": {
          "scriptExecutionId": "se2",
          "executionId": "e9"
        }
      },
      {
        "activityEnd": {
          "scriptExecutionId": "se2",
          "executionId": "e9",
          "activityName": "rockscript.io/http/get",
          "result": {
            "status": 200,
            "headers": {
              "Transfer-Encoding": [
                "chunked"
              ],
              "null": [
                "HTTP/1.1 200 OK"
              ],
              "Server": [
                "Jetty(9.4.6.v20170531)"
              ],
              "Date": [
                "Sat, 02 Sep 2017 12:38:43 GMT"
              ],
              "Content-Type": [
                "application/json"
              ]
            },
            "body": {
              "country": "Belgium",
              "currency": "EUR"
            }
          }
        }
      },
      {
        "variableCreated": {
          "scriptExecutionId": "se2",
          "executionId": "e6",
          "variableName": "country",
          "valueJson": "Belgium"
        }
      },
      {
        "scriptEnded": {
          "scriptExecutionId": "se2"
        }
      },
      {
        "activityEnd": {
          "scriptExecutionId": "se1",
          "executionId": "e7",
          "activityName": "rockscript.io/test/start",
          "result": {
            "id": "se2",
            "scriptVersion": {
              "id": "s1",
              "name": "The Script.rs",
              "text": "var http = system.import('rockscript.io/http'); \nvar country = http \n  .get({url: 'http://localhost:4000/ole'}) \n  .body.country;",
              "version": 0
            },
            "variables": {
              "country": "Belgium",
              "system": {
                "import": "io.rockscript.engine.SystemImportActivity"
              },
              "http": {
                "get": "rockscript.io/http/get"
              }
            },
            "ended": true
          }
        }
      },
      {
        "variableCreated": {
          "scriptExecutionId": "se1",
          "executionId": "e6",
          "variableName": "scriptExecution",
          "valueJson": {
            "id": "se2",
            "scriptVersion": {
              "id": "s1",
              "name": "The Script.rs",
              "text": "var http = system.import('rockscript.io/http'); \nvar country = http \n  .get({url: 'http://localhost:4000/ole'}) \n  .body.country;",
              "version": 0
            },
            "variables": {
              "country": "Belgium",
              "system": {
                "import": "io.rockscript.engine.SystemImportActivity"
              },
              "http": {
                "get": "rockscript.io/http/get"
              }
            },
            "ended": true
          }
        }
      },
      {
        "activityStarted": {
          "scriptExecutionId": "se1",
          "executionId": "e14",
          "activityName": "rockscript.io/test/assertEquals",
          "args": [
            "Belgium",
            "The Netherlands"
          ]
        }
      }
    ],
    "error": {
      "message": "Expected The Netherlands, but was Belgium",
      "location": {
        "line": 5,
        "start": 144,
        "end": 214
      },
      "scriptId": "s2"
    }
  }
]
``` 