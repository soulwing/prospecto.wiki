This section describes how to use the [Java JSON-P](https://javadoc.io/doc/javax.json/javax.json-api/latest/overview-summary.html) types to directly embed JSON in your views. The JSON-P types `JsonObject` and `JsonArray` are convenient mechanism to represent structures consisting of map-like _objects_ and _arrays_ whose elements are strings, numbers, booleans, nulls, as well as nested objects and arrays.

Prospecto's mechanisms for embedded JSON includes support in all of the provided `ViewWriter` and `ViewReader` implementations. For example,  when writing (or reading) views using XML, the underlying view writer and view reader implementations will translate embedded JSON into the equivalent XML representations for you.

Embedded JSON can both in view generation and view application operations. So you can use embedded JSON to share structured data with a client via a view, as well as using it to update your model with data received from a client.

There are two mechanisms you can use for embedding JSON in your views.

1. [Using `JsonObject` or `JsonArray` as a model property type](#using-jsonobject-or-jsonarray-as-a-model-property-type)
2. [Using `splice` with the `JsonSpliceHandler`](#using-splice-with-the-jsonsplicehandler)

## Using `JsonObject` or `JsonArray` as a Model Property Type

This is the simplest mechanism for embedding JSON structures in your views, and applies when your model objects use the `JsonObject` or `JsonArray` types to represent certain data structures. 

You might sometimes find yourself wanting to include structures in your views that use name-value pair mappings. Prospecto currently does not provide support for model relationships that use the `Map` type, but if your Map structures are composed of simple types that can be represented using JSON, you can use Prospecto's embedded JSON support to include representations of these structures in your views.

Suppose we create a model for representing e-mail messages sent between users. In our model, we might have a `MailMessage` object for representing a message in the mailbox. Messages typically include some _header_ fields and a _body_. For the purpose of this example, we'll assume that the body is just a string, even though you can probably imagine needing a much richer structure for supporting things like attachments.

Message header fields are name-value pairs and are often represented in Java using a map structure. Often, mail systems will allow multiple values for certain header fields; for example in RFC-822 email, the `Delivered` header field may appear multiple times in the header of a given message. A map that represents such header fields would use the field name as the key and would use a list of strings as the corresponding value.

One possible implementation of `MailMessage` is as follows.

```java
public class MailMessage {

  private final Map<String, List<String>> headers = new LinkedHashMap<>();
  private String body;

  public String getBody() {
    return body;
  }

  public void setBody(String body) {
    this.body = body;
  }

  public String getHeaderFirst(String name) {
    return headers.getOrDefault(name, Collections.singletonList(null)).get(0);
  }

  public List<String> getHeader(String name) {
    return headers.getOrDefault(name, Collections.emptyList());
  }

  public void setHeader(String name, String value, String... moreValues) {
    if (value == null)
      throw new NullPointerException("value must not be null");
    final List<String> values = Arrays.stream(moreValues)
        .filter(Objects::nonNull)
        .collect(Collectors.toList());
    values.add(0, value);
    headers.put(name, values);
  }

  public void addHeader(String name, String value) {
    if (value == null)
      throw new NullPointerException("value must not be null");
    final List<String> values = headers.computeIfAbsent(name, (n) -> new ArrayList<>());
    values.add(value);
  }
}
```

The `body` property is trivially implemented, but the collection of headers requires several methods to account for map of lists structure, and to make it relatively convenient to get and set header values.

How can we create a `ViewTemplate` that we could use to create views of a message with the body and the headers? The `body` property can use the `value` view node type. But what about the headers? Prospecto currently provides no `map` view node type. In order to include the headers in the view, we'll need to add a couple more methods to our `MailMessage` object, providing the ability to get and set the headers using the `JsonObject` type.

```java
public class MailMessage {
  
  // ...

    public JsonObject getHeaders() {
    final JsonObjectBuilder headers = Json.createObjectBuilder();
    for (final String name : this.headers.keySet()) {
      final List<String> values = this.headers.get(name);
      if (values.size() == 1) {
        headers.add(name, values.get(0));
      }
      else {
        headers.add(name, Json.createArrayBuilder(values));
      }
    }
    return headers.build();
  }

  public void setHeaders(JsonObject headers) {
    this.headers.clear();
    for (final String name : headers.keySet()) {
      final JsonValue value = headers.get(name);
      if (value instanceof JsonString) {
        addHeader(name, ((JsonString) value).getString());
      }
      else if (value instanceof JsonArray) {
        for (int i = 0; i < ((JsonArray) value).size(); i++) {
          addHeader(name, ((JsonArray) value).getJsonString(i).getString());
        }
      }
      else {
        throw new ClassCastException("unsupported JSON type");
      }
    }
  }

}
```

The `getHeaders` and `setHeaders` methods perform the translation between the `Map<String, List<String>>` representation we use in the model object and an obvious JSON representation. In the JSON representation, the map of headers is a JSON object in which single-valued headers are represented using a string property; multi-valued headers are represented using an array property.


Now that we have these methods for representing the headers using JSON, we can easily write a `ViewTemplate` for a `MailMessage` object that includes the body and the headers.

```java
static final ViewTemplate MAIL_MESSAGE_VIEW = ViewTemplateBuilderProducer
    .object(MailMessage.class)
        .value("headers")
        .value("body")
        .end()
    .build();
```

Because the `MailMessage` object includes a getter and a setter for a property named `headers` and uses `JsonObject` as the type for that property, we can simply use a `value` node to represent it in the view template. When Prospecto generates a view using this template, it will embed the JSON structure returned from `getHeaders` into the view structure. When Prospecto applies a representation of that view to a model object, it will use the `setHeaders` method with the corresponding JSON input.

Let's create a `MailMessage` and set some headers and the body and use this template to produce the corresponding view.

```java
MailMessage message = new MailMessage();
message.setHeader("To", "somebody@nowhere.net");
message.setHeader("Delivered", "here", "there", "everywhere");
message.setBody("Hey there!");

ViewContext context = ViewContextProducer.newContext();
View view = MAIL_MESSAGE_VIEW.generateView(message, context);

OptionsMap options = new OptionsMap();
options.put(WriterKeys.PRETTY_PRINT_OUTPUT, true);
ViewWriterFactoryProducer.getFactory("JSON", options)
    .newWriter(view, System.out).writeView();
```

If we run this code, we'll get the following output.
```json
{
    "headers": {
        "To": "somebody@nowhere.net",
        "Delivered": [
            "here",
            "there",
            "everywhere"
        ]
    },
    "body": "Hey there!"
}
```

As previously mentioned, you can also use an embedded JSON structure with any of the supported `ViewWriter` and `ViewReader` providers. We could change `"JSON"` to `"XML"` in the last statement of the example, and the output would instead be as follows.

```xml
<?xml version="1.0"?>
<mailMessage xmlns="urn:prospecto.soulwing.org:default" xmlns:v="urn:prospecto.soulwing.org:view" xmlns:m="urn:prospecto.soulwing.org:meta" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xs="http://www.w3.org/2001/XMLSchema" v:type="object">
  <headers v:type="object">
    <To xsi:type="xs:string">somebody@nowhere.net</To>
    <Delivered v:type="array">
      <Delivered xsi:type="xs:string">here</Delivered>
      <Delivered xsi:type="xs:string">there</Delivered>
      <Delivered xsi:type="xs:string">everywhere</Delivered>
    </Delivered>
  </headers>
  <body>Hey there!</body>
</mailMessage>
```

Embedded JSON can also be used when using a `ViewApplicator` to apply view input to create or update model objects. Suppose we want to create a messaging service where a client can construct a message with headers and a body and post it to REST resource endpoint in our service. The implementation of our service can use Prospecto with the client's JSON to create a `MailMessage` object. Prospecto understands how to consume the embedded JSON structure that corresponds to the `.value("headers")` node in our template and will call the corresponding `setHeaders` method on the `MailMessage` object when applying the view.


## Using `splice` with the `JsonSpliceHandler`