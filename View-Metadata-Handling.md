Prospecto views can include arbitrary metadata values. A metadata value is produced by a `MetadataHandler`, when generating a view from a template. When a view is applied to update a model, metadata values that are present in the view can be consumed by the same handler.

You specify the location for metadata nodes in your view template using the template builders `meta` method.

```
ViewTemplate MY_TEMPLATE = ViewTemplateBuilderProducer
    .object(MyModel.class)
        .meta("myMetaValue", MyMetadataHandler.class,
            "someHandlerProperty", "someHandlerPropertyValue",
            "someOtherHandlerProperty", 42)
        .end()
    .build();
```

As shown in the example, you specify a class literal to identify the handler type, and you can specify arbitrary name-value pairs for configuration properties that will be injected into the handler after it is created. Additionally, any `@PostConstruct` methods on the handler class will be invoked after the instance has been created and configuration properties have been injected.

A `MetadataHandler` implements two methods; one to produce a value when a view is generated, the other to consume a value when a view is applied to update a model.

```
public interface MetadataHandler {

  Object produceValue(MetaNode node, Object parentModel, ViewContext context)
      throws Exception;

  void consumeValue(MetaNode node, Object parentModel, Object value,
      ViewContext context) throws Exception;
}
```

The `MetaNode` instance is the template node itself. It is immutable, but you might associate attributes with it that influence the handler's behavior. The `parentModel` is an instance of the model type associated with the parent view node. Each handler method also gets a reference to the view context, into which you can place other objects needed in the handler implementation.

You might use properties of the parent model object to derive the metadata value in `produceValue`.  Or your `consumeValue` implementation might set properties of the model that aren't handled directly by Prospecto when a view is applied to update the model.


