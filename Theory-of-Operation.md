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

A view can be generated from a _view template_. The `ViewTemplate` interface has `generateView` method that takes a model object and a `ViewContext` as parameters. The generated view contains the model values that were extracted from subject model.

![Figure: View Generation] (figures/View-Generation.png)

A view is transformed into a textual representation using a `ViewWriter`. A view writer is obtained from a `ViewWriterFactory` by providing a view instance and a target output stream. When generating the textual representation of a `View`, the built-in view writer implementations read the view's event stream and makes the corresponding calls on a JSON-P generator or XML stream writer.  

A view can also be obtained from a `ViewReader`. The built-in reader implementations read a view by responding to the events of a JSON-P parser or XML stream reader and emitting the creating the corresponding `View` event(s).

![Figure: View Application] (figures/View-Application.png)

The `ViewTemplate` has a `generateApplicator` interface that takes a view (typically created by a `ViewReader`) as well as a `ViewContext`.  The resulting `ViewApplicator` can be used to either update an existing model instance or create an new model instance. The model type updated or created is of the type specified in the root of the source view template.

As shown in the figures, in a typical web application that uses Prospecto to expose a web services API, views are generated and applied in the service tier, while textual representations are written and read in the web tier.

### How are Views Generated?

The implementation of `ViewTemplate.generateView` performs a depth-first traversal of the template's view node tree to produce a view generator. The generator is a derivative tree structure, in which each of the nodes is a _view event generator_, which can be evaluated in the context of a model object to produce zero or more view events. The generator node types correspond roughly to the view node types.

View generation is performed by evaluating the root generator node to generate a list of events. Every non-leaf generator node (including the root) generates a structure (e.g. an object or an array), and has a list of children, each of which is another generator node. Leaf generator nodes represent simple values and have no children.

[![Figure: View Event Generation] (figures/Event-Generation.png)]

When the root generator node is evaluated, it emits an appropriate `BEGIN` event. If the root generator node is associated with an object node in the view tree, a `DISCRIMINATOR` event is emitted if needed. The node then evaluates each of its children in order, passing each event emitted by a child into the view. Interior (non-leaf) nodes behave in the same manner as the root node, except that the interior node's own events and the events emitted by its children are passed back to the calling generator node (i.e. back towards the root of the generator tree). Leaf nodes have no children. A leaf node emits a single event of `VALUE` or `META` type or nothing at all. 

A generator node for a value node in the view tree produces either a single `VALUE` event (or nothing at all). If there are no `ViewNodePropertyInterceptors` configured in the view context, an event is generated that contains the value that was retrieved from the corresponding model property (using `ValueNode.getValue`). Otherwise, the configured interceptors are consulted in order to derive the value for the event. The first interceptor receives the value that was retrieved from the model property. Subsequent interceptors receive the value of the preceding interceptor. If the final value from the interceptor chain is identical to `UndefinedValue.INSTANCE`, the generator node emits no event. Otherwise, the value encoded in the view is the value returned by the last interceptor in the chain.

A generator node for a meta node in the view tree produces either a single `META` event (or nothing at all). The generator consults the meta node's configured `MetadataHandler`, calling `produceValue`. If this method returns `UndefinedValue.INSTANCE`, the generator node emits no event. Otherwise, an event is generated whose value is the value returned by the handler.

As the recursive descendent of the tree reaches the leaf nodes, events for individual values/metas are effectively inserted into structures delineated by parent generator nodes. As the recursion unwinds, the nesting structures are ended, and the sequence of associated events is propagated towards the root of the tree to be emitted into the view.

### How are Views Applied?

The implementation of `ViewTemplate.generateApplicator` performs a depth-first traversal of the template's view node tree to produce a _view applicator_. The applicator has a derivative tree structure, in which each of the nodes supports two operations:

1. Derive a value to inject for a model property.
2. Inject the derived value into the corresponding model property.

The application of the view happens in two distinct phases. In the first phase the nodes of the applicator tree collaborate to produce an abstract object graph that is congruent with the model, but in which a map-like object known as a _view entity_ is used in place of each of the model's actual entity types. The process of building the view entity graph is done by recursively descending to the leaves of the tree, which represent simple values. The derived values of these nodes are stored in a view entity instance (by name) that stands in place of a model object. As the recursion unwinds back up the applicator tree, view entities are stored as the values for model properties that have an entity type. 

At the root of the applicator tree, the resulting derived value is either a single view entity (if the view root is an object) or a list of view entities (if the view root is an array of objects).  A view entity knows how to inject its properties onto an instance of the model type it represents. If we are applying the view to a single object, the corresponding view entity is asked to inject its properties onto the model value that was passed into the applicator's `update` or `create` method.  

For each of the view entity's properties that corresponds to a one-to-one association in the model, the applicator enlists a `ToOneAssociationManager`. The manager determines whether the property value in the subject view entity (which will be a view entity representing the associated object) represents the same associate as that currently in the model. If so, the manager tells the view entity representing the associate to inject its properties onto the associate in the model. If the associate view entity represents a different associate, a new associate is instantiated and the entity is asked to inject its properties onto the new associate model instance. In either case, the call to inject properties onto the associate causes the injection to recurse downward towards the leaf nodes of the applicator tree.

For each of the view entity's properties that corresponds to a one-to-many association in the model, the applicator enlists a `ToManyAssociationManager`. In this case, property in the subject view entity contains a list of associate view entities; one for each associate entity instance to be represented in the collection. The manager determines which associate view entities are new to the collection, which represent existing associates, and which associates in the model collection are not present in the subject view entity. The manager reconciles the contents of the model collection, creating (and removing) associates as needed, and propagating the injection of property values down to each associate, continuing the recursion to the leaf nodes of the applicator tree.

{ED NOTE: NEED SOME FIGURES HERE}