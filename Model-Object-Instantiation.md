When using the view applicator's `create` method to create and populate a model object from a view, Prospecto needs to create an instance of the type associated with the root of a view template. Similarly, when managing as associations between your model objects during view application, Prospecto may need to create instances of your model types to compare model instances and to create instances that will be added/inserted into collection associations.

By default Prospecto uses a model type's no-arg constructor when it needs to create an instance. However, if the types specified in your view templates are interfaces or abstract types, or if your model instances need to be created and initialized in ways not handled by the no-arg constructor, you'll want to register your own object factory strategies.

An object factory strategy implements an interface with a single `newInstance` method.

```
public interface ObjectFactory {
  Object newInstance(Class<?> type) throws Exception;
}
```

In implementing this interface, your strategy would instantiate an object of the given type if it knows how to do so. Otherwise, it would return `null` so that Prospecto could consult other strategies.

You register factory strategies by adding them to the collection of factory strategies returned by `ViewContext.getObjectFactories`. Prospecto will consult your registered strategies, in order, until it finds a strategy that returns a non-null reference. If no strategy returns an object instance, Prospecto will fall back to using the type's
no-arg constructor to create an instance.

You can register as many strategies as you need. A given strategy could support an arbitrary collection of distinct types. If your domain model already has an object factory that knows how to produce instances of each model type, you can almost
certainly adapt it to Prospecto's `ObjectFactory` interface. Alternatively, you could register a strategy for each of the
concrete types in your model.
