**An serviceFunction** is a function that is executed by an serviceFunction worker. When an serviceFunction 
starts, the engine notifies the serviceFunction worker that a new serviceFunction has to be started. 
After that notification, the RockScript engine will wait for a callback from the serviceFunction 
worker.  During this time, the RockScript engine will not block a thread or memory.

An **serviceFunction worker** is the component responsible for executing activities.  
It's really easy to add serviceFunction workers to an engine via an serviceFunction script object.

An **serviceFunction script object** is a script object that is imported into the script and 
exposes one or more activities in the script.  The serviceFunction script object will 
get a notification when an serviceFunction has to be started.  The serviceFunction script object 
passes the serviceFunction start message on to the serviceFunction worker.  The serviceFunction worker 
is then responsible for invoking the callback to indicate when an serviceFunction ends.  

Example script:

```javascript
var http = system.import('rockscript.io/http');
var chuckResponse = http.get({url:'http://api.icndb.com/jokes/random'});
```

In this script, `http` is the serviceFunction script object.
In this case, the serviceFunction worker is class 
[`HttpActivity`](https://github.com/RockScript/server/blob/master/engine/src/main/java/io/rockscript/serviceFunction/http/HttpActivity.java),
but users will most often use the [[Activities over HTTP]] API

![Activity worker sequence](img/serviceFunction-worker-sequence.png)