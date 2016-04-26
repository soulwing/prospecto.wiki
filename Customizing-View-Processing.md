This section will describe the various listener types available and how they can be used to customize view processing.

* [Listeners and the View Context] (#listeners-and-the-view-context)
* [View Node Listeners] (#view-node-listeners)
* [View Node Acceptors] (#view-node-acceptors)
* [View Node Property Listeners] (#view-node-property-listeners)
* [View Node Property Interceptors] (#view-node-property-interceptors)
* [View Node Entity Listeners] (#view-node-entity-listeners)
* [View Traversal Listeners] (#view-traversal-listeners)

## Listeners and the View Context

All listener subtypes are registered with your application's `ViewContext`; simply call `getListeners` and append your listeners to the returned collection in the order in which you wish them to be invoked.  

A given listener object can implement any number of Prospecto's `ViewListener` sub-interfaces. When notifying listeners about a particular view processing event, Prospecto asks the view context for all listeners the implement a given listener interface; it then invokes those listeners in the order in which they appear in the context's listener collection.

Each of the listener event object types (the argument to a listener method) contains a reference to the view context for the view processing cycle in progress. The context available to the event is scoped. 

* In `ViewTraversalEvent` instances the scope is the current view processing cycle. This scope is activated at the start of a view processing cycle, and remains active until that cycle is completed.
* In `ViewNodeEvent`, `ViewNodePropertyEvent`, and `ViewEntityListener` instances, the scope is the current template node. This scope is activated when visitation of a template node begins during a traversal and remains active until all children of that node have been visited.

In a `ViewNodeAcceptor` the scope that is active when the acceptor is invoked is the scope associated with the parent node. Assuming that every registered acceptor accepts a given node, visitation of the node begins with the creation of a new scope for that node. In a `ViewNodeListener` the active scope is that associated with subject node of the event. 

Objects that you `put` into the context remain available for as long as the scope in which those objects were added to the context remains active. This allows a pre-traversal listener to put objects into scope that are available to all other listeners. Any view node listener can put objects into scope that remain available to all descendants of any given node in the template. Listener implementations can exploit the context to build up complex view processing behaviors; one listener can set up context for other listeners to recognize and take action.

Think of the view context as a stack of scopes; each time we start to visit a subtree in a view template, a new scope is pushed onto the stack and remains there until the stack is popped (after the subtree has been visited). At the bottom of the stack are any scopes that you added to the view context yourself (e.g. using `appendScope`) outside of any view processing cycle. When retrieving an object from the context using any of the `get` methods, the context searches the scopes starting at the top of the stack and continuing until either the requested object is found or until all scopes have searched. Just like local variables in a Java method, objects that put into a scope can cast a "shadow" over objects put into scopes that were active earlier in the lifecycle.

In addition to the stack of scopes, the view context also keeps track of the sequence of view nodes and model types that are encountered as a view template is traversed. The sequence of view node names is available via the view context's `currentViewPath` and `currentViewPathAsString` methods; the sequence of model types is available via the context's `currentModelPath` method. These paths can be useful in some listener implementations.

## View Node Listeners

During view processing a `ViewNodeListener` is notified _after_ a template node has been visited. In order to be notified of these events, your listener implements the `ViewNodeListener` interface.

```
public interface ViewNodeListener extends ViewListener {

  void nodeVisited(ViewNodeEvent event);

}
```

The event passed to the listener method identifies the subject view node and the view processing mode (view generation or view application), along with a model and view context.

The model that is included in the event depends on the processing mode. During view generation, it is the model object associated with the parent view node. During view application, it is a `ViewEntity` that represents the model object associated with the parent node. When the parent node is an array, the model is the "current" element in the iteration over all elements in the associated collection.

## View Node Acceptors

During view processing a `ViewNodeAcceptor` is notified _before_ a template node is visited, and is allowed to determine whether the node will be visited. In order to be notified of these events, your listener implements the `ViewNodeAcceptor` interface.

```
public interface ViewNodeListener extends ViewListener {

  boolean shouldVisitNode(ViewNodeEvent event);

}
```

The event passed to this listener is exactly the same as that passed to a `ViewNodeListener`.

An implementation of the listener method can determine whether any given view node will be visited. During view processing, Prospecto consults the registered acceptors, in order, starting with the first configured acceptor. If all acceptors return `true` then the subject node will be visited. The first acceptor to return `false` effectively vetoes visitation of the node. If the node is not visited, the entire view subtree that it represents will be omitted from the view. This characteristic feature of acceptors makes them ideally suited for use in view filtering.

## View Node Property Listeners

During view processing, a `ViewNodePropertyListener` is notified when

* a view value has been derived for a model property during view generation
* a model value has been derived for a view property during view application

A listener that wishes to be notified when values are derived implements the `ViewNodePropertyListener` interface.

```
public interface ViewNodePropertyListener extends ViewListener {

  void propertyVisited(ViewNodePropertyEvent event);

}
```

The event object contains a reference to the source view node for the event, the view processing mode, a model object, and the view context. The view node can be used to identify the subject model property for the event.

The model that is included in the event depends on the processing mode. During view generation, it is the model object associated with the parent view node. During view application, it is a `ViewEntity` that represents the model object associated with the parent node. When the parent node is an array, the model is the "current" element in the iteration over all elements in the associated collection.

## View Node Property Interceptors

During view processing, a `ViewNodePropertyInterceptor` can transform model values before they put into a view (during view generation) or transform view values before they are injected into a target model (during view application).  Property interceptors are similar to [value type converters] (Value-Type-Converters) but more powerful.

Property interceptors implement the `ViewNodePropertyInterceptor` interface.

```
public interface ViewNodePropertyInterceptor extends ViewListener {

  Object didExtractValue(ViewNodePropertyEvent event);
  Object willInjectValue(ViewNodePropertyEvent event);

}
```

When Prospecto needs to derive a value during view processing, if any interceptor is registered, it invokes each of the context's property interceptors in order, starting with the first registered interceptor.

During view generation, the first interceptor's `didExtractValue` method is invoked. In the event object, it receives the value that was retrieved from the model. It can return the model value that was passed to it in the event, or it can transform the model value in some manner; e.g. replace it with a different object. Subsequent interceptors receive in the event the value that was returned by the preceding interceptor. When all interceptors have been invoked, the value returned by the last interceptor is considered the _derived_ model value. This value is then subjected to [Value Type Conversion] (Value-Type-Conversion) and/or [coercion] (Value-Type-Conversion#value-type-coercion) before being placed into the resulting view.

During view application, the first interceptor's `willInjectValue` method is invoked. In the event object, it receives the value that was present in the view. It can return the view value that was passed to it in the event, or it can transform the value in some manner; e.g. replace it with a different object. Subsequent interceptors receive in the event the value that was returned by the preceding interceptor. When all interceptors have been invoked, the value returned by the last interceptor is considered the _derived_ view value. This value is then subjected to [value type conversion] (Value-Type-Conversion) and/or [coercion] (Value-Type-Conversion#value-type-coercion) before being injected into the model to which the input view is being applied.





## View Node Entity Listeners

As model associations are updated during view application, `ViewNodeEntityListener` instances are notified whenever a model instances is created or discarded.  A listener that wishes to receive these notifications implements the `ViewNodeEntityListener` interface.

```
public interface ViewNodeEntityListener extends ViewListener {

  void entityCreated(ViewNodePropertyEvent event);
  void entityDiscarded(ViewNodePropertyEvent event);

}
```

The typical application for a listener of this type is to notify a persistence framework when a new instance of an entity type is created, or when an existing instance is no longer needed and can be deleted. When using JPA, this is usually unnecessary, because JPA's cascading features can be used instead. However, if you're using another framework for persistence, or if you just don't want to enable the cascading features of your JPA provider, you can register a listener of this type with the view context.

The event that is passed to your listener method identifies the source template node for the event. The `model` property of the event is the model object associated with the parent view node. The `value` property is the subject entity that was created or that is no longer needed. Events of this type are generated only during view application.

## View Traversal Listeners

A pre-traversal listener is notified _before_ a view template is traversed to generate or apply a view.

In order to listen for pre-traversal events, you implement the `ViewPreTraversalListener` interface.

```
public interface ViewPreTraversalListener extends ViewListener {

  void beforeTraversing(ViewTraversalEvent event);

}
```

The properties of the event passed to the listener method can be used to identify the subject template and the view processing mode (generate or apply). 

The view context that is passed to the event is scoped to the traversal that is about to begin. It contains all of the configuration of your application's view context, but it can be safely modified while a view is being processed. Objects that you `put` into this context will be available throughout the view processing cycle. After the view processing cycle is ended (i.e. when a view has been generated or an input view has been applied to update a model), this scoped context is discarded, so there's no need to explicitly remove the items you put into the context.

For those circumstances where your application does need to perform some (for example cleanup) work after each view processing cycle, you can create a post-traversal listener.  A post-traversal listener is notified _after_ a view processing cycle is completed. In order to listen for post-traversal events, your listener implements the `ViewPostTraversalListener` interface.

```
public interface ViewPostTraversalListener extends ViewListener {

  void afterTraversing(ViewTraversalEvent event);

}
```

The event passed to a post-traversal listener is the same as that described for a pre-traversal listener. The view context that in a post-traversal event contains all of the configuration of your application's view context, along with any objects added to the context by pre-traversal listeners.