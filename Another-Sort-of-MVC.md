The inspiration for Prospecto's concept of a _view_ comes from the time-honored
model-view-controller (MVC) architecture.

Suppose we are building a backend service component that exposes its domain 
model through a RESTful web service API.  You might not be thinking MVC for
this sort of application, but you should be: the _model_ is your domain model,
and the _controller_ is the combination of the RESTful resource methods and 
the service methods they invoke, and the _view_ is a (often textual) 
representation of your domain model that you exchange with your client via HTTP.

In particular, it's important to point out that what you share with your client
is _not_ your domain model itself, but rather a distillation of your 
domain model that is appropriate for the client in particular context. In
a classic web application, the view would be an HTML page with model details
embedded in it, appropriate for a human user. In a web service API, the view is 
more strongly structured and typed, but is still a view and not the model
itself.

When using direct marshalling of our domain model types as our client "view", 
we often end up revealing model structural details that should remain
encapsulated, or we have to compromise the design of the domain model to deal 
with the limitations of the marshalling technology.

When using _data transfer objects_ as our client "view", we have a lot more
flexibility and control over the information we share with the client, but it
comes at the expense of maintaining a parallel class hierarchy along with the
error prone code used to transfer information to and from DTO instances.

Prospecto offers an alternative approach that fully recognizes the "V" in MVC.
It uses a template-based approach to describe client views of the domain model.
A view template is used to generate a `View` object which describes both the
structure and the content of a view of given model. The view object can 
subsequently be used to produce a suitable textual representation for a client.

In a typical three-tier application architecture, client views are produced
and consumed in the middle tier.  In the web tier, views are transformed to
and from textual form for use in HTTP entity bodies.  Using Prospecto, no 
part of the domain model is exposed to your clients.  Your middle tier service
methods accept and return only `View` objects.
