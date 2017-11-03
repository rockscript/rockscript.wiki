### Prerequisites

 * A running RockScript server.  See [[Getting started]] 
 * NodeJS 7.7.1

### The approval example setup

![RockScript](img/approval-setup.png)

### The create-approval.rs scriptVersion

In the directory `docs/examples/approvals`, look at the contents of the `create-approval.rs` scriptVersion

```javascript
var http = system.import('rockscript.io/http');
var approvalService = system.import('localhost:3000');

var chuckResponse = http.get({url:'http://api.icndb.com/jokes/random'});

approvalService.approve(chuckResponse.body.value.joke);
```

`http.get(...);` in line 4 will perform a HTTP command and makes 
a HTTP response object available in the scriptVersion.  For this particular URL,
the response object looks like this:

```json
{ "status": 200,
  "headers": { 
    "Transfer-Encoding": ["chunked"],
    "other": "irrelevant properties"
  },
  "body": {
    "type": "success",
    "value": {
      "joke":"When God said, &quot;let there be light&quot;, Chuck Norris said, &quot;say 'please'.&quot;",
      "other": "irrelevant properties"
    }
  }
}
```

`approvalService.approve` in line 6 will wait till a user confirms the approval 
of the given statement in the approval service.  There's more on the approval service 
below.

The scriptVersion ends after the approval is given in the approval service.  Adding approval 
return data and doing something with it afterwards is left as a challenge for the 
reader :)

### Deploying the scriptVersion

Before we can run the scriptVersion, we have to deploy it into the RockScript server.
Deploy `create-approval.rs` with the following command

```
rock deploy -r .
```

The output on the console shown by curl contains the scriptVersion id.  It looks something 
like this:

```
{"id":"s1"}
```

### The http activity worker

The `http` activity worker is built into the engine itself.  It uses a separate 
threadpool to perform the HTTP requests.  But when executing the example scriptVersion, 
it's quite fast so you might not notice it's being executed asynchronous.

### The approval service

`approval-service.js` is an activity worker and a simple webapp at the same time. 
The webapp allows a user to approve statements.  

The approval service demonstrates:  

  1) That you can make activity worker available over http
  2) That activities can take a long time to complete

The scriptVersion adds a statement to the service for approval.  And the approval ends when 
someone clicks on the Approve button next to the statement.

Start the approval service with the command 

```
node approval-service.js
```  

You should see

```
Approval service listening on port 3000.  Point your browser to http://localhost:3000
```

Open [http://localhost:3000](http://localhost:3000)  That page refreshes itself every 
second and shows all the approvals.  

### Running the scriptVersion 

Running the `create-approval.rs` that we deployed earlier can be done with the following command: 

```
curl -X POST -H Content-Type:application/json -d {startScript:{scriptId:"s1"}} localhost:3652/command
```

This assumes that the id of the deployed scriptVersion was `s1`.  In case you redeploy or deploy 
other scriptVersions, use the scriptVersion id as returned from the scriptVersion deployment.

You will see in the logs of the server that the scriptVersion will be executed up till the approval
activity is started.  The last line will show that the approval activity is waiting.

On the approval webapp, you will now see a new statement appear with an 'Approve' button 
next to it.
  
You can rerun the same command and start a few times the same scriptVersions.  Each scriptVersion 
execution will lead to a statement being added.

Each time you click on the 'Approve' button next to a statement, you will see in the 
logs of the RockScript server that the corresponding scriptVersion executions ends. 