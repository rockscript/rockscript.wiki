**An activity** is a function that is executed by an activity worker. When an activity 
starts, the engine notifies the activity worker that a new activity has to be started. 
After that notification, the RockScript engine will wait for a callback from the activity 
worker.  During this time, the RockScript engine will not block a thread or memory.

An **activity worker** is the component responsible for executing activities.  
It's really easy to add activity workers to an engine via an activity script object.

An **activity script object** is a script object that is imported into the script and 
exposes one or more activities in the script.  The activity script object will 
get a notification when an activity has to be started.  The activity script object 
passes the activity start message on to the activity worker.  The activity worker 
is then responsible for invoking the callback to indicate when an activity ends.  

Example script:

```javascript
var http = system.import('rockscript.io/http');
var chuckResponse = http.get({url:'http://api.icndb.com/jokes/random'});
```

In this script, `http` is the activity script object.
In this case, the activity worker is class 
[`HttpActivity`](https://github.com/RockScript/server/blob/master/engine/src/main/java/io/rockscript/activity/http/HttpActivity.java),
but users will most often use the [[Activities over HTTP]] API

![Activity worker sequence](img/activity-worker-sequence.png)