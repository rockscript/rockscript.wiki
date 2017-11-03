[![RockScript](img/logo.png)](http://rockscript.io)

## Contents of this page

* [What is it?](#what-is-it)
* [Use cases](#user-cases)
* [Why use it?](#why-use-it)
* [Project status](#project-status)
* [License](#license)
* [Thanks](#thanks)

## What is it?

RockScript creates a new category of programming languages.  Most programming 
languages differ in their syntax or style.  RockScript offers a different 
execution engine that enables non-blocking waiting which is resilient and 
resumable.  Read on to learn more.

#### RockScript is based on JavaScript syntax

The syntax of RockScript is JavaScript, so it will be very familiar to you.

#### RockScript adds the concept of activities

RockScript adds the notion of an *Activity*.  An activity is any interaction 
with an external service, which presents itself as a simple function call in the scriptVersion.    

Any operation of any API can be wrapped as an activity. Those activities are typically 
relatively fast.  But on top of those, activities can potentially be *long running*.  
For example user tasks approval, getting paid, That's because activities are executed asynchronous by the engine. 

While an activity is being executed externally, the engine 
persists the runtime state.  When the activity completes, the runtime state of the 
scriptVersion is restored and the scriptVersion continues.  Long running means it doesn't matter 
if activities take microseconds or months to complete.  No resources like threads 
or memory are consumed while the engine is waiting.  

So you can write reactive code without the typical callback hell or other 
synchronization hassles as in other programming languages.

Learn more about [Activities](https://github.com/RockScript/server/wiki/Activities).   

#### It's like...

RockScript is like [AWS step functions](https://aws.amazon.com/step-functions/) 
but for any cloud platform.

RockScript is like [Netflix conductor](https://github.com/Netflix/conductor) 
but based on more common components and database.

RockScript is like [Microsoft logic apps](https://azure.microsoft.com/en-us/services/logic-apps/)
but free and less complicated.

RockScript is like BPM and workflow but with a better developer experience.

## Use cases

#### Resilient microservice integration

RockScript offers resilient microservice integration in an easy, familiar 
scripting language.

Interactions with microservices are mostly done in JSON over HTTP.
These interactions therefor can not participate in a transaction.
At any point during an interaction, your server or the called 
microservice may crash.  In order to keep consistency when combining 
multiple microservice interactions you need to keep very good track of 
which service you started calling, which already completed.  And how will 
you recover?  That is exactly what RockScript will do for you.

#### Event driven architectures

APIs are composed of the following 3 fundamental constructs: 

 * Commands
 * Queries 
 * Events
 
RockScripts are ideal to implement what has to happen when an event 
occurs.  Typically you want to use the event as input data, send some 
commands to other microservice APIs and do some data transformations 
inbetween.    

RockScript is designed to be connected with both an HTTP API as well as 
message exchanges. (This is still planned, not yet implemented).

The vision is to make it easy to write small scriptVersions are are connected 
to events being fired in enterprise systems.  We want to make it easy to 
establish those type of trigger connections to scriptVersions.  This is similar to 
the concept of triggers in [IFTTT](https://ifttt.com/) or [Zapier](https://zapier.com/)

#### Consistency in microservice interactions 

In a microservice environment, multiple integration activities need to be performed 
in response to one incoming event.  Often these integrations happen over HTTP and 
cannot participate in a transaction. If you code these integrations in other programming 
languages, execution is not crash-proof.  So the overall system may get inconsistent if 
your server crashes half way during the integration activities.  You also don't have a way  
to know which scriptVersions have crashed and at which point they stopped.  

RockScript ensures that scriptVersion executions recover from server crashes and from 
the stored runtime scriptVersion execution state you can analyse what has happened.
This capabilities make RockScripts a viable alternative for transactions.

## Why use it?

#### Resilient scriptVersion execution

But the cool part is that executions are resilient.  The runtime state of 
each scriptVersion execution is stored with event sourcing as the scriptVersion executes.
So scriptVersion executions don't consume resources like threads and memory when 
they are waiting for asynchronous activities to complete.  Also because 
the scriptVersion executions are stored, you can fully inspect what happened when 
something goes wrong like a server crash and even recover from the last 
saved execution position.  It's designed so that a group of RockScript 
servers can form a cluster.

#### Juggle with JSON

When combining multiple microservices interactions, you often need to 
transform the data between those interactions.  Most of the microservices 
interactions are based on JSON. There is no better language to deal with 
JSON manipulation than JavaScript.  That's why RockScript is based on 
JavaScript.  So that coding your data transformations between microservice 
interactions becomes super easy. 

#### Improved readability

Even though activities look like normal function calls, they are executed 
asynchronous.  This means that with RockScript, you do not require any of 
the complex synchronization constructs like callbacks, futures, promises
to get asynchronous execution.  Those asynchronous constructs 
in traditional programming languages make reactive code a lot harder to 
read. 

#### Full stack JavaScript

There are already solutions for writing JavaScript frontend and backend.
  
RockScript adds a crucial integration component so that developers can deliver 
complete applications in one language.  Because JavaScript is the most 
common language, it will be easy to train and find developers so it's a 
safe technology choice.

## Project status

**RockScript does not offer any stability guarantees at this point.**
 
RockScript is proof-of-concept stage and the implementation is very volatile.

At this point we have a good start on the developer experience. You -as a 
curious, badass, rock star developer- can already try it as intended to get 
a good idea of what RockScript can do.  You can help us with your feedback.  
[Let us know](https://github.com/RockScript/server/issues/new) what you 
think of the RockScript concepts and goals.  Any question, suggestion or other 
other form of feedback is really appreciated.

Persistence is still only in-memory.  We plan to build persistence to 
a datastore (SQL or Kafka) once the developer experience is sufficiently done.

Also at this stage the 
[coverage of the JavaScript language](https://github.com/RockScript/server/wiki/RockScript-language) 
is still super super minimal.

I'm planning to build a business model on top of RockScript.  I'm looking for
a cofounder so if you think you have what it takes email me: mail @ tombaeyens . be  
 
The plan is to provide following commercial offerings on top of the 
open source engine:

**RockScript Consulting** gets you in depth expertise to help you use RockScript 
in the best way for your project.  

**RockScript Service** is a serverless platform to deploy, test, monitor and 
administer RockScripts.

**RockScript On-Premise** is an on-premise version of the SaaS product UI that can 
be installed on your own servers.

## License

The full RockScript runtime server and command line interface is Apache License V2.  

The commercial web UI and SaaS version of RockScript will not be open source, even 
though some parts of the SaaS UI might be free.

## Thanks

Thanks to [GitHub](https://github.com) for hosting the code, community and website.

Thanks to JetBrains for their support to open source and the free [Intellij IDEA Ultimate](https://www.jetbrains.com/idea/) license.

Thanks to [Travis CI](https://travis-ci.org/) for their continuous integration
