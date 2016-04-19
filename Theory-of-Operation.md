This section describes a lot of the internal details of the Prospecto implementation, which may be helpful in understanding how to use and extend Prospecto.

* [What is a View?] (#what-is-a-view)
* [How are Views Generated?] (#how-are-views-generated)
* [How are Views Applied?] (#how-are-views-applied)

### What is a View?

A `View` is essentially just a sequence of events that describe the structure and properties that were present in the source template, with values extracted from a subject model instance. The set of event types correspond roughly to the event types produced by a JSON-P parser:

* object structure events: `BEGIN_OBJECT`, `END_OBJECT`
* array structure events: `BEGIN_ARRAY`, `END_ARRAY`
* property events: `VALUE`, `META`, `DISCRIMINATOR`

In addition to having one of these types, each view event can have a name, namespace, and value.

When generating the textual representation of a `View`, a `ViewWriter` reads the view's event stream and makes the corresponding calls on a JSON-P generator or XML stream writer.  When reading a textual representation to create a 
`View`, a `ViewReader` responds to the events of a JSON-P parser or XML stream reader by creating the corresponding `View` event.

### How are Views Generated?

The implementation of `ViewTemplate.generateView` performs a depth-first traversal of the template's view node tree to produce a view generator. The generator is a derivative tree structure, in which each of the nodes is a `ViewEventGenerator`, which can be evaluated in the context of a model object to produce zero or more view events. The generator node types correspond roughly to the view node types.

`ValueNode` produces a `ValueGenerator` that, when evaluated, emits a single event of `VALUE` type containing an extracted model property value. The model property value is retrieved from the model using `ValueNode.getValue`.  The view context's `ViewNodePropertyInterceptor` instances are then consulted in order, invoking the `valueToExtract` method on each interceptor. The first interceptor receives the value retrieved from the model. Subsequent interceptors receive the value returned by the previous interceptor. When all interceptors have been consulted, the final value is what is placed into the emitted `VALUE` event.

`MetaNode` produces a `MetaGenerator` that when evaluated invokes the node's `MetadataHandler` to produce the metadata 
value and then emits a single event of `META` type containing the produced value.

`ArrayOfValuesNode` produces an `ArrayOfValuesGenerator`. When evaluated, it first emits a `BEGIN_ARRAY` event.  Next the generator obtains an iterator for the values in the array using `ArrayNode.iterator`. For each value in the iteration it derives an extracted view value using the view context's `ViewNodePropertyInterceptor` instances in exactly the same manner as `ValueNode`, and emits a `VALUE` event containing the derived view value. When all values in the iteration have been visited, an `END_ARRAY` event is generated.

`ObjectNode` produces an `ObjectGenerator` which has a list of child generators corresponding to the children of the object node. When evaluated, it first emits a `BEGIN_OBJECT` event.  Next, a `DISCRIMINATOR` event is emitted, if the node is so configured. The node's corresponding model object is then retrieved using `ObjectNode.getObject`. The model object is then used to evaluate each child generator; each event produced by a child generator is emitted. When all child generators have been evaluated, the generator emits an `END_OBJECT` event.

An `ArrayOfObjectsNode` produces an `ArrayOfObjectsGenerator`. Like `ObjectGenerator`, this generator has a list of child
generators corresponding to the children of the array node. When evaluated, it first emits a `BEGIN_ARRAY` event. It then gets an iterator for the array of model objects using `ArrayNode.iterator`. For each object in the iteration, it emits a `BEGIN_OBJECT` event, emits a `DISCRIMINATOR` event if applicable, and then evaluates each child generator using the current object in the iteration, emitting each event produced by the child generator before then emitting an `END_OBJECT` event. When all objects in the iteration have been visited, the generator finally emits an `END_ARRAY` event.

In the template's `generateView` implementation, after the generator's tree structure has been produced by traversing the template's node tree, the root node of the generator tree is evaluated using the model object that was passed to `generateView`.  The root node 