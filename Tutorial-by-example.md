#### Prerequisites

 * Java 8 (to run the RockScript server)
 * Maven 3.3.9 (to build the engine)
 * NodeJS 7.7.1 (to run the example)

#### The approval example setup

![RockScript](img/approval-setup.png)


#### Installing RockScript

**`rock`** is the command line tool to work with RockScript.

The `rock` file is located in the root of the rockscript sources. 
It is a bash file that starts the Java archive 
`rockscript/target/rockscript.jar`.

1) Build the `rockscript/target/rockscript.jar` with 

```
mvn -Pizza clean install
```

Now you can invoke the command line tool with `./rock`.  

2) Add `rock` to your PATH 

But it's more convenient if you add `rock` to your PATH.
That way you don't have to type the `./` in front of `rock`. 

Either add a symbolic link like this: 

```
ln -s `pwd`/rockscript/rock /usr/local/bin/rock
```

Or add the project root directory to your PATH environment 
variable like this:

```
PATH=$PATH:`pwd`
``` 

#### Starting the RockScript server

Start the RockScript server with 

```
rock server
```

You should see output like this

```
59,868 INFO Server -  ____            _     ____            _       _    
59,868 INFO Server - |  _ \ ___   ___| | __/ ___|  ___ _ __(_)_ __ | |_  
59,869 INFO Server - | |_) / _ \ / __| |/ /\___ \ / __| '__| | '_ \| __| 
59,869 INFO Server - |  _ < (_) | (__|   <  ___) | (__| |  | | |_) | |_  
59,869 INFO Server - |_| \_\___/ \___|_|\_\|____/ \___|_|  |_| .__/ \__| 
59,869 INFO Server -                                         |_|         
00,021 INFO Server - Server started on 3652
```

_**Limitation**: Bear in mind that for now, this only has an in-memory event store.
So each time you reboot the server, it looses all it's scripts and script executions._

#### The create-approval.rs script

In the directory `docs/examples/approvals`, look at the contents of the `create-approval.rs` script

```javascript
var http = system.import('rockscript.io/http');
var approvalService = system.import('localhost:3000');

var chuckResponse = http.get({url:'http://api.icndb.com/jokes/random'});

approvalService.approve(chuckResponse.body.value.joke);
```

`http.get(...);` in line 4 will perform a HTTP request and makes 
a HTTP response object available in the script.  For this particular URL,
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

The script ends after the approval is given in the approval service.  Adding approval 
return data and doing something with it afterwards is left as a challenge for the 
reader :)

### Deploying the script

Before we can run the script, we have to deploy it into the RockScript server.
Deploy `create-approval.rs` with the following command

```
curl -X POST --data-binary @create-approval.rs localhost:3652/scripts
```

The output on the console shown by curl contains the script id.  It looks something 
like this:

```
{"id":"s1"}
```

#### The http activity worker

The `http` activity worker is built into the engine itself.  It uses a separate 
threadpool to perform the HTTP requests.  But when executing the example script, 
it's quite fast so you might not notice it's being executed asynchronous.

#### The approval service

`approval-service.js` is an activity worker and a simple webapp at the same time. 
The webapp allows a user to approve statements.  

The approval service demonstrates:  

  1) That you can make activity worker available over http
  2) That activities can take a long time to complete

The script adds a statement to the service for approval.  And the approval ends when 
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

#### Running the script 

Running the `create-approval.rs` that we deployed earlier can be done with the following command: 

```
curl -X POST -H Content-Type:application/json -d {startScript:{scriptId:"s1"}} localhost:3652/command
```

This assumes that the id of the deployed script was `s1`.  In case you redeploy or deploy 
other scripts, use the script id as returned from the script deployment.

You will see in the logs of the server that the script will be executed up till the approval
activity is started.  The last line will show that the approval activity is waiting.

On the approval webapp, you will now see a new statement appear with an 'Approve' button 
next to it.
  
You can rerun the same command and start a few times the same scripts.  Each script 
execution will lead to a statement being added.

Each time you click on the 'Approve' button next to a statement, you will see in the 
logs of the RockScript server that the corresponding script executions ends. 