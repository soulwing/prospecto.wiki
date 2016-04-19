This page identifies several best practices for using Prospecto in your application.

### Declare View Templates as Interface Constants

View templates are immutable after construction. This allows them to be stored as static final references in your code.  A best practice is to declare your view templates as interface constants.

Here's an interface containing the league detail view we developed in [Getting Started] (Getting-Started).

```
public interface LeagueViews {

  ViewTemplate LEAGUE_DETAIL = ViewTemplateBuilderProducer
      .object(League.class)
          .value("id")
          .value("name")
          .arrayOfObjects("conferences", Conference.class)
              .value("id")
              .value("name")
              .end()
          .end()
      .build();

}
```

### Use Views in the Service Tier Interfaces

In a typical Java web application that presents a RESTful API, a resource method is invoked when an HTTP request is received for a specific resource path. The resource method delegates most of the work to a service interface method.

When using Prospecto, your service methods should return a `View` containing the model information you wish to share with the client.  Service methods that create new model instances or update existing instances should have a parameter of type `View` that will be applied to the relevant model instances.

The following shows a typical CRUD service interface for the `League` entity type, for an application that uses Prospecto.

```
public interface LeagueService {

  View findAllLeagues();

  View findLeagueById(UUID id) throws NoSuchEntityException;

  UUID createLeague(View leagueView);

  View updateLeague(UUID id, View leagueView) 
     throws NoSuchEntityException, UpdateConflictException;

  void deleteLeague(UUID id);

}
```

Notice that this interface does not expose any of the domain model's entity types to a caller. Instead all information about the domain model is exchanged using `View` instances. Using this fully encapsulated approach ensures that your web tier cannot become inappropriately coupled to domain model details. Your web clients only know the structure and details of the views you choose to expose.

Another less obvious benefit of this approach is that all view generation and view application occurs inside of a service
method within the context of a database transaction and active persistence session. This ensures that all of the model attributes needed in your view have been fetched and composed in the view before the transaction ends and the session closes. If you ever had to make arrangements to keep a persistence session open while your web tier rendered a view, to avoid lazy initialization exceptions, you'll appreciate why this approach is preferred.

### Produce Textual Representations in the Web Tier

In the web tier, you can use Prospecto's bundled JAX-RS ``MessageBodyWriter` implementations to transparently transform your `View` instances to and from the textual representation format preferred by your client. 

Simply use `View` as the return type for resource methods that return a view in the response body, and use `View` as a parameter for resource methods that accept a view in the request body. Additionally, make sure that your application includes the `prospecto-jaxrs` module on its runtime classpath.

Suppose our application exposes some JAX-RS resource methods to perform CRUD operations on persistent `League` objects. We can use the views accepted and returned by a `LeagueService` as shown in the following example.

@Path("/leagues")
@Consumes({ "application/json", "application/xml" })
@Produces({ "application/json", "application/xml" })
public class LeagueResource {

  @Inject
  private LeagueService leagueService;

  @GET
  public View getLeagues() {
    return leagueService.findAllLeagues();
  }

  @POST
  public Response postLeague(View leagueView, @Context UriInfo uriInfo) {
    UUID id = leagueService.createLeague(leagueView);
    URI location = uriInfo.getRequestUriBuilder().path("{id}").build(id);
    return Response.created(location).build();
  }

  @GET
  @Path("{id}")
  public View getLeague(@PathParam("id") String id) {
    try {
      return leagueService.findLeagueById(UUID.fromString(id));
    }
    catch (NoSuchEntityException ex) {
      throw new NotFoundException(ex);
    }
  }

  @PUT
  @Path("{id}")
  public View putLeague(@PathParam("id") Long id, View leagueView) {
    try {
      return leagueService.updateLeague(id, leagueView);
    }
    catch (NoSuchEntityException ex) {
      throw new NotFoundException(ex);
    }
    catch (UpdateConflictException ex) {
      throw new ClientErrorException(Response.Status.CONFLICT, ex);
    }
  }

  @DELETE
  @Path("{id}")
  public void deleteLeague(@PathParam("id") Long id) {
    leagueService.deleteLeague(id);
  }

}
```

The `getLeagues`, `getLeague`, and `putLeague` methods all return a Prospecto `View`.  JAX-RS will collaborate with one of Prospecto's `MessageBodyWriter` providers to transform the view into JSON or XML for the response. The `@Produces` annotation on the resource class informs JAX-RS that your resource methods produce something that can be transformed into either JSON or XML.

The `postLeague` and `putLeague` methods both accept a `View` parameter. JAX-RS will collaborate with one of Prospecto's `MessageBodyReader` providers to transform the JSON or XML received from a client into a `View`. The `@Consumes` annotation on the resource class informs JAX-RS that your resource methods can accept either JSON or XML as an input representation for a view.

Note that each of the resource methods is really just doing simple adaptation between your web client and your service interface. This is not accidental. By adopting Prospecto views as the means of conveying model information to and from your client, you've fully adopted the "View" in "MVC", and these resource methods are now simply providing a part of the "Control" function.

