The class [`uk.ac.gate.cloud.online.OnlineApiManager`][1] is the main entry point if you want to annotate documents online sending requests and immediately receiving results.

## Creating a client

To create a client instance you need your API key ID and password - if you do not have an API key you can generate one from [your account page][2] on the GATE Cloud website.

    OnlineApiManager mgr = new OnlineApiManager("<key id>", "<password>");

## Using the OnlineApi client

To call the online API you need to know the endpoint URL of the pipeline you want to call.  This is available from the shop page on the GATE Cloud website, and programatically via the `onlineUrl` property of any `Item` obtained from the shop API.  Given an endpoint URL, you can obtain an `ApiEndpoint` from the manager

    ApiEndpoint endpoint = mgr.getEndpoint(url);

`ApiEndpoint` provides a variety of `call` methods to call the target service.  They can take the document to be annotated from an `InputStream`, or as an instance of the functional interface `StreamWritable`, which specifies a method that receives an `OutputStream` and should write the document content to that.  Other required parameters are the MIME type identifying the input document format, and the required response format (JSON, GATE XML or FastInfoset).  Optionally, a comma-separated list of annotation selectors can be provided to customise the annotation types returned from the service.  If the selector parameter is `null` the service's default selectors are used.

The `call` methods return an `InputStream` from which the response can be read.

```java
ObjectMapper mapper = new ObjectMapper();
String str = "The text to process";
try(InputStream stream = endpoint.call((out) -> out.write(str.getBytes("UTF-8")), "text/plain", ResponseType.JSON, null)) {
  ObjectNode response = (ObjectNode)mapper.readTree(stream);
  // process the response JSON appropriately
} catch(IOException e) {
  // exception handling omitted for clarity
}
```


  [1]: http://gatenlp.github.io/cloud-client/javadoc/uk/ac/gate/cloud/online/OnlineApiManager.html
  [2]: https://cloud.gate.ac.uk/yourAccount/index
