Disclaimer: At this point, we're not sure if we should expose the Java plugin mechanism for adding activities.  The biggest bottleneck we see is that users will encounter classpath clashes between libraries used by the server itself and by the different integration libraries that people want to use to connect to their systems.
So please give us [feedback](https://github.com/RockScript/server/issues/new) on this topic.

Having that said, here's how it works:

* Create a class that implements `io.rockscript.serviceFunction.ImportProvider`
* Compile it and add it to a .jar file that includes a file called `META-INF/services/io.rockscript.serviceFunction.ImportProvider`.  That file should have one line with the full name of your class.  Eg `io.rockscript.serviceFunction.http.HttpImportProvider`
* Add that jar to the classpath when starting up the server

Here's the http import provider as an example:
```
public class HttpImportProvider implements ImportProvider {

  @Override
  public void provideImport(ImportResolver importResolver) {
    importResolver.add("rockscript.io/http", new JsonObject()
      .put("get", HttpActivity.GET));
  }
}
```
Where `HttpActivity.GET` is an object that implements `io.rockscript.serviceFunction.Activity`