RockScript is based on JavaScript. 

More precise, it's based on ECMAScript 5.1, parsed by [this Antlr grammar](https://github.com/antlr/grammars-v4/tree/master/ecmascript).

At the moment, only a very limited subset is supported.  The reason is that we first 
want to validate the developer experience.  We want to make sure that we create the 
best possible developer experience. 

### `system` variable
The `system` variable is made available to every scriptVersion.  It provides a mechanism to import activities, access the scriptVersion input and (over time) other interactions with the runtime server environment.

### `system.import`
E.g.
```javascript
var http = system.import('rockscript.io/http');
```

`system.import(url)` returns a scriptVersion object that exposes activities as functions.

To learn about how to add activities to the engine, see

 * [[Activities over HTTP]]
 * [[Activities in Java]]

### `system.input`

When starting a scriptVersion, you can pass in data.  That input data 
is made available in the scriptVersion under the `system.input` property.

An example:

When starting a scriptVersion like this, 
```
POST http://localhost:3652/command 
Content-Type: application/json
{ "startScript" : {
    "scriptId": "s726",
    "input": {
      "orderId": "9sdf8",
      "countryCode": "01" 
    }
}}
```

You can access the countryCode in the scriptVersion like this:

`var countryCode = system.input.countryCode;`

### Script

Just like in JavaScript environments, the full scriptVersion text itself is considered a block and 
the list of statements are executed sequential.

### Variable declaration
Examples
```javascript
var variableName;
var variableName = 'initial value';
var variableName = system.import('rockscript.io/http');
```

### Expression

#### Variable expressions
Examples
```javascript
variableName
variableName.propertName;
variableName.propertyName(arg0, arg1);
variableName[propertyName];
```
Or a combination of the above like eg
```
variableName.propertyName(arg0, arg1)['field'].anotherPropertyName;
```
Note that for function/activity invocations, any number of args is allowed.

#### Literal expressions

Examples

```javascript
'some text'
5.0
true
false
{ country: 'US' }
[ 'a', 'b', 'c']
```