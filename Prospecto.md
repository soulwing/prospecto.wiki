Prospecto is a toolkit for producing textual views of the information in the 
domain model of a Java application.  

Prospecto can produce structured views of domain model object instances and 
their properties. These views can then be used to easily produce (and consume)
textual representations such as JSON or XML, for a variety of application
needs; e.g. RESTful web service APIs.

Unlike other view templating technologies, Prospecto decouples the textual 
representation from the structure of the view itself. This allows the structure
of the view to be easily instrumented with custom listeners/interceptors that
can be used to manipulate the view generation process itself. For example,
using Prospecto, you can easily produce views of your domain model in which
certain properties are filtered by role.
 
In addition to supporting the generation of views to produce a textual 
representation of your domain model, Prospecto can also apply the information 
in a textual representation to create or update domain model instances. In 
addition to use standard JavaBeans mechanisms for property injection and 
collection management, it provides powerful hooks to allow you to customize the 
view application process to ensure that your domain model is updated according 
to the API it exposes.

Unlike approaches such as marshalling using the Java API for XML Binding (JAXB) 
or the Jackson JSON Object Mapper, Prospecto doesn't require you to make 
compromises in the structure or encapsulation of your domain model in order to 
expose the right information in your model views.
