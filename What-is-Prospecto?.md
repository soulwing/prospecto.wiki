Prospecto is a toolkit for producing textual views of the information in the domain model of a Java application.  

Using Prospecto, you write _view templates_ in Java using a fluent builder API to describe the model objects and properties to include in a view.  You can then use your templates to generate views which Prospecto can easily transform into JSON, XML, and practically any other structured representation format. ASN.1 anyone?

In addition to supporting the generation of views to produce a textual representation of your domain model, Prospecto can also apply the information in a textual representation of your model to create or update domain model instances. In other words, you can use Prospecto to facilitate "editing" of your domain model instances, as well as creating new model instances.

When Prospecto applies a view to create or update a model instance, it does so transitively with respect to associated model objects. So you can even edit objects that are composed inside of other objects; e.g. when a one-to-one relationship exists between a model entity and another model entity. The transitive update also applies to collections/arrays of model objects; e.g. where you have a one-to-many relationship between a model entity and a collection/array of related entities.  Prospecto's collection update supports adding new objects to a collection, edit existing objects in the collection, and removing objects from the the collection.

When applying a view to update a model instance, Prospecto uses standard JavaBeans mechanisms for property injection and collection management. Often a domain model provides its own methods to manage relationships between entities. For these situations, Prospecto provides powerful hooks to allow you to customize the model update process to ensure that your domain model is updated according to the API it exposes.

### Another Sort of MVC

The inspiration for Prospecto's concept of a _view_ comes from the time-honored model-view-controller (MVC) architecture.

Suppose we are building a backend service component that exposes its domain model through a RESTful web service API.  You might not be thinking MVC for this sort of application, but you should be: the _model_ is your domain model, the _controller_ is the combination of the RESTful resource methods and the service methods they invoke, and the _view_ is a (often textual) representation of your domain model that you exchange with your client via HTTP.

In particular, it's important to point out that what you share with your client is _not_ your domain model itself, but rather a distillation of your domain model that is appropriate for the client in a particular context. In a classic web application, the view would be an HTML page with model details embedded in it, appropriate for a human user. In a web service API, the view is more strongly structured and typed, and designed for use by another system not a person &mdash; nonetheless, it is still a view and not the model itself that you're exchanging with the client.

Traditional approaches to exposing a "view" of a domain model include the use of direct marshaling of domain model instances to/from XML or JSON, or marshaling instances of a (simpler) derivative type known as a _data transfer object_ (DTO). When using direct marshaling of our domain model types as our client "view", we often end up revealing model structural details that should remain encapsulated, or we have to compromise the design of the domain model to deal with the limitations of the marshaling technology. When using marshaled DTOs as our client "view", we have a lot more flexibility and control over the information we share with the client, but it comes at the expense of maintaining a parallel class hierarchy along with error prone code used to transfer information to and from DTO instances.

Prospecto offers an alternative approach that fully recognizes the "V" in MVC. It uses a template-based approach to describe client views of the domain model. A view template is used to generate a `View` object which describes both the
structure and the content of a view of given model. The view object can subsequently be used to produce a suitable textual representation for a client.

In a typical three-tier application architecture, client views are produced and consumed in the middle tier.  In the web tier, views are transformed to and from textual form for use in HTTP entity bodies.  Using Prospecto, no part of the domain model is exposed to your clients.  Your middle tier service methods accept and return only `View` objects.
