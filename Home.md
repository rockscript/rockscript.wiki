[![RockScript](img/logo.png)](http://rockscript.io)

## Contents of this page

* [What is it?](#what-is-it)
* [Why RockScript?](#why-rockscript)
* [Project status](#project-status)
* [License](#license)
* [Thanks](#thanks)

## What is it?

RockScript is an execution engine that lets you write blocking JavaScript 
and get non-blocking, resilient execution.

#### RockScript is based on JavaScript

RockScript is based on JavaScript syntax, so it will be very familiar and 
easy to learn by you and your team members.

#### RockScript adds the *serviceFunction* concept

The *Activity* is a key concept that simplifies non-blocking execution.
An serviceFunction is an interaction with an external service, which presents itself 
as a simple function call in the script.  But the RockScript engine will execute 
the serviceFunction non-blocking.

Any RPC style request from a REST API, public SaaS service API or microservice 
is a good candidate for being exposed as an serviceFunction. Other examples can be: 

* Approvals
* Creating a report
* Adding a row to a spreadsheet

An *Activity worker* is responsible for executing the serviceFunction.  An serviceFunction worker 
is a separate component that is responsible for executing certain activities.  When 
an serviceFunction is invoked, the engine asks the serviceFunction worker to execute the serviceFunction.
Then engine will then wait for a callback from the serviceFunction worker before to continue
executing the script.

You can write serviceFunction workers in any language and it's really easy to use them 
from within a script.  We'll build up a library of serviceFunction workers so 
that you can use most common API's without writing your own serviceFunction worker. 

Details like authentication, error handling, retries, timeouts, monitoring are 
handled inside the serviceFunction worker.  The goal is that RockScript scripts contain 
readable business logic: Invocations to external services and the data transformations 
between them.  While the serviceFunction worker contains all the non functional code related 
to the communication with the external service.  

Activities can potentially be *long running*.  Because activities are non-blocking and 
RockScript persists script executions with event sourcing, it doesn't matter if activities 
take milliseconds, hours, days or even months.  So the scope of an serviceFunction is flexible.
It can be as small as eg a single HTTP request. Or it can be as large as eg booking a trip, 
which can include requests, human approvals and multiple interactions with backend systems
which are all executed by the serviceFunction worker as part of one serviceFunction.  The resulting 
advantage is that you have great freedom in how small or large you want to define your 
activities.  

Learn more about [Activities](https://github.com/RockScript/server/wiki/Activities).   

#### Alternatives

The most used alternative is message queues.  This is a lower level solution that requires 
you to cut your code into pieces and tie your code-pieces together with with message 
queues and configuration of that infrastructure.  It gets really hard to distill the 
business logic from all those fragments and configurations.  RockScript let's you 
write scripts at a higher business logic level and serviceFunction workers are a more elegant 
approach to breaking down the lower level communication details. 

Other solutions on the same level as RockScript are  
[AWS step functions](https://aws.amazon.com/step-functions/), 
[Uber Cadence](https://github.com/uber/cadence) and 
[Netflix conductor](https://github.com/Netflix/conductor).

All these alternatives are based on tasks, which are similar to our activities. But there 
is an important difference related to coding the execution flow between these activities.  
In RockScript, the control flow is defined in the script itself.  This means constructs 
like `if (condition) {...} else {...}`, `for (loop) {...}` and blocks implying sequential 
execution.  The script, written in JavaScript syntax contains the serviceFunction invocations as 
well as the control flow logic between the activities.

In AWS Step Functions and Uber Cadence the logic between the activities has to be 
implemented in the form of callbacks.  Each time an serviceFunction is finished, those engines will 
call out to a workflow callback that has to calculate the next serviceFunction.  So in these 
solutions you don't have an overview.  While you can code that logic in any language as well,
you have to cut up your code in pieces.  This way it's harder to see the overview of 
how tasks are connected and what transformation logic is done inbetween.

Other similar alternative technologies are 
[Microsoft logic apps](https://azure.microsoft.com/en-us/services/logic-apps/), 
BPM and workflow.

## Why RockScript

#### Write blocking code, get non-blocking execution

With asynchronous messaging, you're forced to cut up your code in pieces and 
connect the code-pieces with message queues, configuration and infrastructure. 
It can be a real challenge to read or debug code like that.

Activities package an interaction with an external system as a simple function 
invocation. Activity invocations look like normal function invocations.  They are 
familiar and simple to read.  But unlike other programming languages, the RockScript 
engine can execute those serviceFunction invocations non-blocking.

With RockScript, it's much easier to keep the overview.  The script contains the 
essence of the business logic.  All the communication details are 
handled by the serviceFunction workers.  Because those details are extracted from the 
script, it's orders of magnitude easier to read, write and maintain compared to 
messages and message handlers.  

RockScript lets you use a style of coding that is familiar to all developers.
So it's a safe choice in larger teams or teams where churn can be expected. 

#### Resilient script execution 

RockScript is ideal to combine multiple HTTP interactions in a script.
Script execution is persisted with event sourcing.  RockScript keeps 
track of which interactions have started and which have completed.  
Even if the RockScript server crashes, the engine can recover from 
where the execution stops.  So RockScript can be an alternative for 
transactions and ensure that once a script is started, it 
eventually completes and ensures that all interactions are performed.  
 
Interactions with microservices are mostly done in JSON over HTTP.
These interactions therefor can not participate in a transaction.
At any point during an interaction, your server or the called 
microservice may crash.  In order to keep consistency when combining 
multiple microservice interactions you need to keep very good track of 
which service you started calling, which already completed.  And how will 
you recover?  That is exactly what RockScript will do for you.

Even when your own RockScript server crashes, the RockScript engine is able to 
recover from its persisted execution state it can resume from where the crashed 
execution stopped. 

Because the script executions are stored with event sourcing, you can really inspect 
what happened after the script execution was finished.  So event on production
you get [a debugger like inspection tool](http://rockscript.io/products/#webui) 
to see exactly what happened. 
 

#### Juggle with JSON

When combining multiple microservices interactions, you often need to 
transform the data between those interactions.  Most of the microservices 
interactions are based on JSON. There is no better language to deal with 
JSON manipulation than JavaScript.  That's why RockScript is based on 
JavaScript.  So that coding your data transformations between microservice 
interactions becomes super easy. 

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
