RockScript is based on JavaScript. 

More precise, it's based on ECMAScript 5.1, parsed by [this Antlr grammar](https://github.com/antlr/grammars-v4/tree/master/ecmascript).

At the moment, only a very limited subset is supported.

## system
The `system` variable is made available to every script.  It provides a mechanism to import activities, access the script input and (over time) other interactions with the runtime server environment.

#### import
E.g.
```javascript
var http = system.import('rockscript.io/http');
```

`system.import(url)` returns a script object that exposes activities as functions.

To learn about how to add activities to the engine, see

 * [[Adding activities over HTTP]]
 * [[Adding activities in Java]]

#### input

`var countryCode = system.input.countryCode;`

## Supported language constructs

This section explains which parts of JavaScript are supported in RockScript

#### Script

Just like in JavaScript environments, the full script text itself is considered a block and 
the list of statements are executed sequential.

#### Variable declaration statement
Examples
```javascript
var variableName;
var variableName = 'initial value';
var variableName = system.import('rockscript.io/http');
```
#### Expressions
Examples
```javascript
variableName.propertName;
variableName.propertyName(arg0, arg1);
variableName[propertyName];
```
Or a combination of the above
```
variableName.propertyName(arg0, arg1)['field'].anotherPropertyName;
```
Note that for function/activity invocations, any number of args is allowed.