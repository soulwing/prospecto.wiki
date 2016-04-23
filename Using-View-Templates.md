This section describes the various features of view templates that you can use in representing your domain model. In this section, we'll assume that you want to write a Java web application that exposes a RESTful web service API to query and manipulate objects in a rich domain model. We'll show how to write the necessary view templates and how to use them in writing REST resource methods.

Even though we're focused on RESTful web services in the examples, what is described here applies equally well to other uses of Prospecto.

## Domain Model

In order to illustrate all of the features of view templates, We'll need to expand the small domain model we used in [Getting Started] (Getting-Started). We'll continue on the theme of a model for youth sports leagues, with additional details to represent teams, players, parents, coaches, etc. The UML diagram below shows the principal entity types in the model and their relationships and attributes. There are a number of value types used in the model that are not shown in the UML diagram. We'll see these types in more detail as we encounter them in making view templates. 

[![Figure: Domain Model] (figures/Domain-Model.png)] (figures/Domain-Model.pdf)

You can click on the diagram to download a PDF representation that may be easier to read.

Also, while not shown in the model, every one of our entity types will have a persistent ID (an attributed named, not surprisingly, 'id') of the Java type `UUID`.

In order to ensure that client updates don't inadvertently overwrite each other, it is a best practice to use JPA's optimistic locking mechanism by including a `@Version` attribute in your persistent entities. This example assumes that the entity types in our domain model include an optimistic lock version attribute (named `version`).

You can probably imagine what the Java implementation of this domain model will look like, replete with JPA annotations. If not, feel free to look at the implementation in the [demo] (/soulwing/prospecto/tree/master/prospecto-demo-jaxrs/src/main/java/org/soulwing/prospecto/demo/jaxrs/domain).

## Using View Templates for Basic CRUD Operations

When designing view templates, you need to think about how you want to use them to implement _create_, _retrieve_, _update_, and _delete_ (CRUD) operations via REST resource methods. What you include in a particular view template determines what facets of the domain model are exposed to a client via a resource method that returns or accepts a textual representation derived from that template.

Of course, there's a relationship between what you expose in your web service API and how you imagine a client interacting with the API. For our domain model, let's imagine that someone is going to write a slick web application for managing youth sports leagues, using a single-page app framework such as AngularJS. Our job is to write a great backend using Java EE that makes it easy for the front-end application developer to provide a great UI.

### Creating a League

A web application for managing youth sports leagues would almost certainly have an interaction for creating a new league, probably as part of a "getting started" interaction. In our domain model, one of the simplest objects is the `League`, and it provides a natural starting point for building out some instances of a model, because it is a dependency for many of the other entity types in the model. The only information we really need in order to create a `League` is a name for the league. 

You can imagine the UI asking the user to provide the name for the league. When the user clicks OK, the application will make a POST request to the backend web service to create the league. After the league has been created, the client will later want to fetch the details of the league using a GET request. Let's start with a really simple template with just enough information to support creating a league and retrieving its basic attributes.

```
public interface LeagueViews {

  ViewTemplate LEAGUE_DETAIL = ViewTemplateBuilderProducer
      .object(League.class)
          .value("id")
          .value("version")
          .value("name")
          .end()
      .build();

}
```

As described in [Best Practices] (Best-Practices#declare-view-templates-as-interface-constants), we declare our view template as an interface constant. Templates are immutable after they are constructed, so making them static constants underscores the idea that they are merely declarations of what goes into a view.

The template says that the league details view is an object (think JSON here) that has three properties: an `id`, a `version`, and a `name`. By including the ID and the version needed by JPA, we can use the same template to create, retrieve, and update a league.

We want a client to be able to create a persistent `League` instance using a POST request with a body that includes a name. Since our template can be represented as a simple JSON object, we tell the application developer to send us a POST request that contains an object with just the `name` attribute.

```
{ "name":"Dixie Softball" }
```

This JSON object is consistent with our `LEAGUE_DETAIL` template. Even though it doesn't specify all of the properties, Prospecto will be happy to use it create a new instance of a `League`.

We can easily write a JAX-RS resource method to create a `League`.

```
@Path("/leagues")
@Produces("application/json")
@Consumes("application/json")
public class LeagueResource {

  @Inject
  private LeagueService leagueService;

  @POST
  public Response postLeague(View leagueDetail, @Context UriInfo uriInfo) 
      throws EntityInputException {
    try {
      Object id = leagueService.createLeague(leagueDetail);
      URI location = uriInfo.getRequestUriBuilder().path("{id}").build(id);
      return Response.created(location).build();
    }
    catch (EntityInputException ex) {
      throw new BadRequestException(ex);
    }
  }

}
```

The `postLeague` method takes a `View` as a parameter. Because of the `@Consumes` annotation on the resource class, when a POST request comes in to the `/leagues` path, the JAX-RS runtime will try to enlist a `MessageBodyReader` that can read an instance of the `View` type from an `application/json` request body. Conveniently, the Prospecto runtime registers an appropriate provider that can do exactly that.

When a league has been successfully created, we follow the REST convention of simply returning a URL for the newly created resource.  We use the `UriInfo` object provided to our resource method by JAX-RS to construct an absolute path for the league resource. Later, we'll create resource methods that will answer GET and PUT requests for that path.

In keeping with a well-factored three-tier architecture, our resource method simply delegates the creation request to an injected `LeagueService`.

```
public interface LeagueService {

  Object createLeague(View leagueDetail) throws EntityInputException;

}
```

The `createLeague` method is expecting a view that is structurally and syntactically consistent with the `LEAGUE_DETAIL` view template. If the client gives us something that doesn't look like a league, the service method will throw `EntityInputException` which the resource method catches and in turn throws a JAX-RS exception that will cause the client to receive a 400 (Bad Request) response status.  If you prefer, the `catch` block in the resource method could return a `Response` object that specifies that status.

Implementing the service method is easy, because JPA and Prospecto do all of the heavy lifting. All we have to do is coordinate their actions.

```
@ApplicationScoped
@Transactional
public class LeagueServiceBean implements LeagueService {

  @PersistenceContext
  private EntityManager entityManager;

  @Inject
  private ViewContext viewContext;

  public Object createLeague(View leagueDetail)
     throws EntityInputException {
    try {
      ViewApplicator applicator = 
          LeagueViews.LEAGUE_DETAIL.createApplicator(view, viewContext);

      League league = (League) applicator.create();
      
      league.setId(UUID.randomUuid());
      league.setVersion(0L);
      entityManager.persist(league);
      entityManager.flush();
      return league.getId();
    }
    catch (ViewInputException | PersistenceException ex) {
      throw new EntityInputException(ex);
    }
  }

}
```

In the service method, we use the `LEAGUE_DETAIL` template to create a `ViewApplicator`. We can use an applicator to either create or update an instance of the model type represented by a template. In this case, the applicator will create a `League` instance and inject the properties from the `leagueDetail` view into it. As we'll see shortly, the applicator can actually do a lot more than inject simple property values &mdash; it can cascade across an entire object graph.

After the league instance has been created, we initialize its `id` and `version` attributes, and then let JPA put it into the database. We flush the entity manager's state so that any automatically generated column values will be visible to our method and so that integrity constraints will be validated in context in which we can catch them and report them back to the caller.

If the input view is not consistent with the template, Prospecto will throw a `ViewInputException` runtime exception.  Similarly, if any of the integrity constraints of the `League` entity are not satisfied, the JPA provider will throw a `PersistenceException`.  We catch either of these exception and throw the (checked) `EntityInputException` defined in our service API. Changing to a checked exception will allow the exception to be propagated back to our resource method without getting trapped by any of the proxies that might wrap our service bean.

> **What is this `ViewContext`**?
>
> One of the components injected into our service bean is a `ViewContext`. The view context is the central point for customizing and extending Prospecto. As discussed in [Best Practices] (Best-Practices#use-a-cdi-producer-to-create-the-view-context), we typically use a CDI _producer_ method to create an application-scoped view context.

### Retrieving a League

Writing a resource method and service method to retrieve an existing `League` instance is quite easy.

In our JAX-RS resource class, we add the following method.

```
  @GET
  @Path("{id}")
  public View getLeague(@PathParam("id") UUID id) {
    try {
      return leagueService.findLeagueById(id);
    }
    catch (NoSuchEntityException ex) {
      throw new NotFoundException(ex);
    }
  }
```

Because of the `@Produces` annotation on our resource class, the JAX-RS runtime will enlist a `MessageBodyWriter` that can write a response body for a `View` instance using the `application/json` media type.  Prospecto registers message body writers for both JSON and XML for this purpose.

We add the `findLeagueById` method to the `LeagueService` interface.

```
  View findLeagueById(UUID id) throws NoSuchEntityException;
```

As suggested in [Best Practices] (Best-Practices#use-views-in-service-tier-interfaces), the return value from our service method is a view. This keeps the domain model fully encapsulated inside of the service tier. The only thing a client (or the resource method) knows about the domain model is what we choose to share in the view.

Implementing the service method is almost trivial.

```
  public View findLeagueById(UUID id) throws NoSuchEntityException {
    League league = entityManager.find(League.class, id);
    if (league == null) {
      throw new NoSuchEntityException(League.class, id);
    }
    
    return LeagueViews.LEAGUE_DETAIL.generateView(league, viewContext);
  }
```

In this implementation, we simply use the entity manager's `find` method directly. Later, we may wish to change this code so that it uses a query, so that we can fetch associations that will be needed when generating the view. This will avoid making a lot of round trips to the database for lazy fetches.

If the requested league isn't found, we throw our own (checked) `NoSuchEntityException` to notify the caller. In the resource method we catch this and translate it so that JAX-RS will return a 404 (Not Found) response to the client.

### Updating a League

The UI for the web application will provide a panel in which the user can update the properties of a league. The assumption here is the UI will fetch the league using the GET method we implemented in the previous section, edit the properties of the league, and then PUT the updated view back at our service.

Editing the details of the league, won't be very interesting right now, because the only editable property we've exposed in our `LEAGUE_DETAIL` view is the name of the league. Nonetheless, with very little additional effort, we can add the ability to update a persistent league. Just as we found earlier when we implemented the _create_ operation, we'll just need to coordinate the necessary work using Prospecto and JPA. Later, by leveraging Prospecto's cascading capabilities, we'll be able to use the same resource method to update not just the properties of the league, but properties of its association.

First, we add this resource method.

```
  @PUT
  @Path("{id}")
  public View putLeague(@PathParam("id") UUID id, View leagueDetail) {
    try {
      return leagueService.updateLeague(id, leagueDetail);
    }
    catch (NoSuchEntityException ex) {
      throw new NotFoundException(ex);
    }
    catch (EntityInputException ex) {
      throw new BadRequestException(ex);
    }
    catch (UpdateConflictException ex) {
      throw new ClientErrorException(Response.Status.CONFLICT, ex);
    }
  }
```

There's nothing really new here. Our resource method takes a view representing the updated details of the league and it returns a view representing the new persistent state of the league (after the update has been applied). We also need the ID of the league, which we get in the resource path. Even though the ID is actually be embedded in the view, because the view is opaque to our code we can't make any direct use of the information in it.

As we'll see in a moment, if two users edit the same league at the same time, we'll want to able to warn the client when one of those users attempts to save a copy of the league's details that has become out of date because the other user saved first. The service method will tell us when this happens by throwing `UpdateConflictException`. Our resource method informs the client by means of 409 (Conflict) response code. When getting this response the client could give the user the option of overwriting the other user's changes, merging the other user's changes into the editing panel so the user can review and revise as needed, etc.

We add the `updateLeague` method to our service interface. As we've seen several times now, the types of the service method parameters and return value are simple value types (`UUID`) and `View`. Nothing else is exposed to the web tier.

```
  View updateLeague(UUID id, View leagueDetail) throws NoSuchEntityException,
      EntityInputException, UpdateConflictException;
```

In the service method implementation, Prospecto and the JPA provider do all of the heavy lifting.

```
  public View updateLeague(UUID id, View leagueDetail)
      throws NoSuchEntityException, EntityInputException,
      UpdateConflictException {

    Object league = entityManager.find(League.class, id);
    if (league == null) {
      throw new NoSuchEntityException(League.class, id);
    }

    try {
      ViewApplicator applicator = LeagueViews.LEAGUE_DETAIL
          .createApplicator(leagueDetail, viewContext);
      applicator.update(league);
      entityManager.detach(league);
      entity = entityManager.merge(league);
      entityManager.flush();
      return LeagueViews.LEAGUE_DETAIL.generateView(league, viewContext);
    }
    catch (OptimisticLockException ex) {
      throw new UpdateConflictException(League.class, id, ex);
    }
    catch (PersistenceException | ViewInputException ex) {
      throw new EntityInputException(ex);
    }
  }
```

We begin by using the JPA entity manager to fetch the `League` instance to be updated. This implementation uses the `find` method, but later we might want to use a query here so that we can fetch the associations that will be visited as the view is applied to update the model.

Similar to the implementation we saw for the _create_ operation, we use the `LEAGUE_DETAIL` template to create a view applicator, and then use the applicator to update the league entity using the state that was provided in the `leagueDetail` view. If the input view is not consistent with the template, the applicator will throw `ViewInputException` which we translate to our `EntityInputException`.

The changes the applicator makes to the entity (and its associates) will be tracked by JPA entity manager. However, if we simply allow the entity manager to flush the resulting state after changing the league instance, the optimistic lock may be ineffective -- the persistent state of the entity will reflect the state of the `leagueDetail`, even if the entity was changed by another transaction before we started our update. 

To ensure that the lock will be effective, we detach the league entity after updating its state.  We then immediately reattach it, by calling the entity manager's `merge` method. At this point, the entity manager will detect a mismatch between the version of our copy of entity and its persistent state in the database. If the versions don't match, the entity manager will throw an `OptimisticLockException`; if there's an integrity constraint violation or some other problem updating the database, the entity manager will throw `PersistenceException`. We trap these exceptions and translate them to our checked equivalents to relay the problem to the resource method.

Assuming that no conflict has occurred, we generate a view of the resulting state of the entity and return it. Before generating the view, we flush the entity manager's state, so that the version number in the generated view will match the current version number of the persistent entity.

### Deleting a League

Prospecto provides no help at all for implementing the _delete_ operation. But it doesn't need to, since all of the work can be done using JAX-RS and JPA with just a little bit of coordination for your code. For the sake of completeness, let's see what it looks like.

The resource method that handles the DELETE request is implemented as follows.

```
  @DELETE
  @Path("{id}")
  public void deleteLeague(@PathParam("id") UUID id) {
    leagueService.deleteLeague(id);
  }
```

Because our resource method has a `void` return, JAX-RS will return a 204 (No Content) method to indicate to the caller that there is no longer any resource at the specified path. If you wish, you could declare the `Response` return type instead so that you could give the client a 200 (OK) response code.

We declare the `deleteLeague` method on our service interface. It throws nothing &mdash; if the league that the caller requested to delete doesn't exist, we simply return without error.

```
  void deleteLeague(UUID id);
```

The implementation is all JPA.

```
  public void deleteLeague(UUID id) {
    League league = entityManager.find(League.class, id);
    entityManager.remove(league);
  }
```

This implementation assumes that the associations of `League` are configured to cascade the remove operation.

In this particular example, a league entity is not owned by any other association in our model, so we can successfully obliterate a league and all of its associated objects. If the league appeared in a `@OneToMany` or `@OneToOne` association
of another entity type, we'd have to handle the case where the client tries to delete a league that is still in use.

### Looking Forward

The `League` entity also has set of `Division` objects, which we've neglected so far in our discussion. We'll discuss the strategies we can use to apply view templates to associations in [Cascading View Application] (Cascading-View-Application).