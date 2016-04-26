This section will describe how to use the template builder's `url` method, along with annotations on resource methods, to automatically generate URLs for nested resources in your views.

Often the objects that are composed in view are addressable as RESTful resources in their own right; i.e. a given object in a view may have resource methods that can be used to query, update, or delete the object.

For example, in our demo [domain model] (Using-View-Templates#domain-model), a `Team` has a `Manager`. A manager is an instance of the `Contact` type. A view template for a `Team` might include the manager as a reference object. The lifecycle of the manager object is different that the team; the relationship between a team and its manager is many-to-one. Consequently, we wouldn't want to allow the properties of the manager to be changed when updating the team. However, we might want to provide a URL for the manager so that the client application can retrieve a view of the manager object and perhaps update it.

Ideally, we don't want to directly embed URL paths in our model; a URL is a metadata value. Also, we want to avoid any unnecessary coupling between a view template and any resource method. To both of these ends, Prospecto provides built-in support for resolving JAX-RS resource paths when a view is generated.

Suppose we have the following team details view template.

```
public interface TeamViews {

   ViewTemplate TEAM_DETAILS = ViewTemplateBuilderProducer
       .object(Team.class)
           .value("id")
           .value("version")
           .value("name")
           .reference("manager", Contact.class)
               .url()
               .value("id")
               .value("surname")
               .value("givenNames")
               .end()
           .end()
       .build();
}
```

Notice the call to the template builder's `url` method inside of the manager subtree? When Prospecto encounters this node during view generation, it will use a `UrlResolver` to automatically resolve a path for the given resource

### Prerequisites

In order for Prospecto to resolve URL paths in your view templates you must first satisfy the following prerequisites.

1. Include the `prospecto-jaxrs` module on the runtime class path.
2. Define a listener element in `web.xml` that will initialize the JAX-RS URL resolver.
```
<listener>
  <listener-class>
    org.soulwing.prospecto.jaxrs.api.UrlResolverInitializingContextListener
  </listener-class>
</listener>
```

### Annotating Resource Methods

Before we discuss the details of how to annotate your resource methods for the URL resolver, let's continue our example.  Our team details view template includes a URL for the manager.  Suppose we have a `ContactResource` class such as the following.

```
@Path("/contacts")
@Produces("application/json")
@Consumes("application/json")
public class ContactResource {

  @Inject
  private ContactService contactService;

  @GET
  @Path("{id}")
  @ModelPathSpec({ AnyModelSequence.class, Contact.class })
  @TemplateResolver(ContactPathResolver.class)
  public View getContact(@PathParam("id") Long id) {
    try {
      return contactService.findContactById(id);
    }
    catch (NoSuchEntityException ex) {
      throw new NotFoundException(ex);
    }
  }
}
```

The `@ModelPathSpec` and `@TemplateResolver` annotations are used by the URL path resolver.

