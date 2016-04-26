This section will describe the various listener types available and how they can be used to customize view processing.  All listener subtypes are registered with your application's `ViewContext`; simply call `getListeners` and append your listeners to the returned collection in the order in which you wish them to be invoked.

* [View Node Listeners] (#view-node-listeners)
* [View Node Acceptors] (#view-node-acceptors)
* [View Node Property Interceptors] (#view-node-property-interceptors)
* [View Node Entity Listeners] (#view-node-entity-listeners)
* [View Traversal Listeners] (#view-traversal-listeners)

## View Node Listeners

During view processing a `ViewNodeListener` is notified _after_ a template node has been visited.

## View Node Acceptors

During view processing a `ViewNodeAcceptor` is notified _before_ a template node is visited, and is allowed to determine whether the node will be visited.

## View Node Property Interceptors

During view processing, a `ViewNodePropertyInterceptor` can transform model values before they put into a view (during view generation) or transform view values before they are injected into a target model (during view application).

## View Node Entity Listeners

As model associations are updated during view application, entity listeners are notified as model instances are created or discarded.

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

The properties of the event passed to the listener method can be used to identify the subject template and the view processing mode (generate or apply). The view context that is passed to the event is scoped to the traversal that just ended. It contains all of the configuration of your application's view context, along with any objects added to the context by pre-traversal listeners.




