The simplest way to add activities to the RockScript engine is over HTTP.

All you have to do is to create a service that is able to serve HTTP POST requests with the following pattern:

```
http://server:port/path/{activityName}
```

Once you have that running, you can import activities from this serviceFunction worker like this

```
var yourService = system.import('server:port/path');
```

Further in the script you can invoke activities like a normal function:
```
yourService.yourActivity(arg0, 'arg1', localVar.arg2());
```

Each time an serviceFunction is started, your serviceFunction worker will be called with the following HTTP command that looks like this:
```
POST http://server:port/path/{activityName}
Content-Type: application/json
{ scriptExecutionId: "se98237",
  executionId: "e9",
  args: [5.0, 'arg1', 'some text']
}
```

Your serviceFunction worker can respond to this command in 1 of 2 ways: 

**1) I have received the notification to start the serviceFunction, I'll call you back when it's done.**

Then the response should look like this:

```
200 OK
```
Later, then the serviceFunction is completed, the serviceFunction worker should call back to the server with a command that looks like this:
```
POST http://RockScriptServer:port/endActivity
Content-Type: application/json
{ scriptExecutionId: "se98237",
  executionId: "e9",
  result: {
    examplePropertyOne: "hello",
    examplePropertyTwo: "world",
  }
}
```

The result is optional and can be any value.  
If the `Content-Type` is set to `application/json`, then the result is parsed as JSON and the JSON value will be made available as a JSON object.
For any other `Content-Type`, a string is returned as the return value of the serviceFunction.

**2) The serviceFunction is done, please continue the script.**

Then the response should look like this:

```
200 OK
Content-Type: application/json
{ ended: true,
  result: "any JSON value" 
}
```

The serviceFunction completes, the result is passed as the return value and the script continues.