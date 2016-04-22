This page identifies several best practices for using Prospecto in your application.

1. [Declare View Templates as Interface Constants] (#declare-view-templates-as-interface-constants)
2. [Use Views in Service Tier Interfaces] (#use-views-in-service-tier-interfaces)
3. [Defer Textual Representations to the Web Tier] (#defer-textual-representations-to-the-web-tier)
4. [Use a CDI Producer to Create the View Context] (#use-a-cdi-producer-to-create-the-view-context)
5. [Apply a View to Create Persistent Entities] (#apply-a-view-to-create-persistent-entities)
6. [Apply a View to Update Persistent Entities] (#apply-a-view-to-update-persistent-entities)
7. [Use the Same View Template for Single-Entity Find and Update] (#use-the-same-view-template-for-single-entity-find-and-update)
8. [Use the View Envelope for Collection Metadata] (#use-the-view-envelope-for-collection-metadata)

The examples used in the practices described here all use Java EE standard technologies, such as JPA, CDI, and JAX-RS. If you're using another framework, the practices are generally still appropriate, but the execution will be a little different.

## Declare View Templates as Interface Constants

View templates are immutable after construction. This allows them to be stored as static final references in your code.  A best practice is to declare your view templates as interface constants.

Here's an interface containing the league detail view we developed in [Getting Started] (Getting-Started).

```
public interface LeagueViews {

  ViewTemplate LEAGUE_DETAIL = ViewTemplateBuilderProducer
      .object(League.class)
          .value("id")
          .value("version")
          .value("name")
          .arrayOfObjects("divisions", Division.class)
              .value("id")
              .value("version")
              .value("name")
              .end()
          .end()
      .build();

}
```

There's nothing stopping you from building out templates dynamically in imperative code. It's simply better to think about your views as declarations of what will be visible in a view of your domain model.

## Use Views in Service Tier Interfaces

In a typical Java web application that presents a RESTful API, a resource method is invoked when an HTTP request is received for a specific resource path. The resource method delegates most of the work to a service interface method.

When using Prospecto, your service methods should return a `View` containing the model information you wish to share with the client.  Service methods that create new model instances or update existing instances should have a parameter of type `View` that will be applied to the relevant model instances.

The following shows a typical CRUD service interface for the `League` entity type, for an application that uses Prospecto.

```
public interface LeagueService {

  View findAllLeagues();

  View findLeagueById(UUID id) throws NoSuchEntityException;

  UUID createLeague(View leagueView)
     throws EntityInputException;

  View updateLeague(UUID id, View leagueView) 
     throws NoSuchEntityException, EntityInputException,
     UpdateConflictException;

  void deleteLeague(UUID id);

}
```

Notice that this interface does not expose any of the domain model's entity types to a caller. Instead all information about the domain model is exchanged using `View` instances. Using this fully encapsulated approach ensures that your web tier cannot become inappropriately coupled to domain model details. Your web clients only know the structure and details of the views you choose to expose.

## Defer Textual Representations to the Web Tier

In the web tier, you can use Prospecto's bundled JAX-RS ``MessageBodyWriter` implementations to transparently transform your `View` instances to and from the textual representation format preferred by your client. 

Simply use `View` as the return type for resource methods that return a view in the response body, and use `View` as a parameter for resource methods that accept a view in the request body. Additionally, make sure that your application includes the `prospecto-jaxrs` module on its runtime classpath.

Suppose our application exposes some JAX-RS resource methods to perform CRUD operations on persistent `League` objects. We can use the views accepted and returned by a `LeagueService` as shown in the following example.

```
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
    try {
      UUID id = leagueService.createLeague(leagueView);
      URI location = uriInfo.getRequestUriBuilder().path("{id}").build(id);
      return Response.created(location).build();
    }
    catch (EntityInputException ex) {
      throw new BadRequestException(ex);
    }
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
    catch (EntityInputException ex) {
      throw new BadRequestException(ex);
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

## Use a CDI Producer to Create the View Context

Prospecto's `ViewContext` provides most of the hooks needed to customize its view generation and view application behaviors. Creating and configuring it in a CDI producer method makes it easy to inject the view context everywhere you need it.

```
@ApplicationScoped
public class ViewContextProducerBean {

  @Produces
  @ApplicationScoped
  public ViewContext newContext() {
    ViewContext context = ViewContextProducer.newContext();

    // configure the context here

    return context;
  }

}
```

Note that our producer method is annotated as `@ApplicationScoped`. This will cause CDI to invoke the `newContext` method
no more than once, and to inject the same context instance into every injection point that requires it.

## Apply a View to Create Persistent Entities

Prospecto can use a `View` to create a persistent model entity.  Your client merely submits a textual representation of a view that contains at least the minimal information needed to create the model entity, and Prospecto along with your persistence framework can do the rest.

Here's how we might implement the `createLeague` method in our example `LeagueService` interface.

```
@ApplicationScoped
@Transactional
public class LeagueServiceBean implements LeagueService {

  @PersistenceContext
  private EntityManager entityManager;

  @Inject
  private ViewContext viewContext;

  @Override
  public UUID createLeague(League leagueView) {
    try {
      League league = (League) LeagueViews.LEAGUE_DETAIL
          .createApplicator(view, viewContext).create();
      league.setId(UUID.randomUuid());
      entityManager.persist(league)
      return league.getId();
    }
    catch (ViewInputException ex) {
      throw new EntityInputException(ex);
    }
  }
  
  // ... other service methods

}
```

This implementation creates a `ViewApplicator` and uses it to create an instance of `League` from a view that (supposedly) contains the details for a league. After creating the league entity, we give it a unique identifier (replacing any identifier specified by the client) and ask the JPA entity manager to make it persistent.

If the contents of the view are inconsistent with those specified by the `LEAGUE_DETAIL` view, the applicator will throw a `ViewInputException`. We wrap this exception in a (checked) `EntityInputException` to relay the problem back to the caller.
Our `postLeague` resource method catches this exception and returns an HTTP 400 Bad Request response status to the client.

If we wish we can allow the client to also specify divisions for the league in the view. In order for those divisions to be made persistent, we can simply use the PERSIST cascade type option for JPA on the league entity. Alternatively, we can use a `ViewNodeEntityListener` to listen for division entities created while the view is applied to create the league entity.

It should be noted that if you're using `@GeneratedValue` for the `@Id` attribute of your entity type, you'll want to flush the entity manager's state before calling `getId` on the entity to return the ID of the new entity.

## Apply a View to Update Persistent Entities

Prospecto can also use a `View` to update a persistent model entity.  Typically, your client will retrieve the entity using a GET request, modify its content in some way, and then use a PUT request to save the resulting state of the entity.

In order to ensure that client updates don't inadvertently overwrite each other, it is a best practice to use JPA's optimistic locking mechanism by including a `@Version` attribute in your persistent entities. This example assumes that the entity types in our domain model include an optimistic lock version attribute.

Here's how we might implement the `updateLeague` method in our example `LeagueService` interface.

```
@ApplicationScoped
@Transactional
public class LeagueServiceBean implements LeagueService {

  @PersistenceContext
  private EntityManager entityManager;

  @Inject
  private ViewContext viewContext;

  @Override
  public UUID updateLeague(League leagueView) {
    Object entity = entityManager.find(League.class, id);
    if (entity == null) {
      throw new NoSuchEntityException(League.class, id);
    }

    try {
      ViewApplicator applicator = LeagueViews.LEAGUE_DETAIL
          .createApplicator(view, viewContext);
      applicator.update(entity);
      entityManager.detach(entity);
      entity = entityManager.merge(entity);
      entityManager.flush();
      return detailView.generateView(entity, viewContext);
    }
    catch (OptimisticLockException ex) {
      throw new UpdateConflictException(Contact.class, id, ex);
    }
    catch (ViewInputException ex) {
      throw new EntityInputException(ex);
    }
  }
 
  // ... other service methods

}
```

Some explanation is in order here.  We begin by using the JPA entity manager to fetch the `League` instance to be updated. At this point, as far as JPA is concerned, the fetched league is in a _managed_ state.  As in the `createLeague` method, we then use the `LEAGUE_DETAIL` template to create a `ViewApplicator`, and then use the applicator to update the fetch league entity using the state that was provided in the `leagueView`. The changes to the entity (and its associates) will be tracked by JPA entity manager.

If we simply allow the entity manager to flush the resulting state at this point, the optimistic lock may be ineffective -- the persistent state of the entity will reflect the state of the `leagueView`, even if the entity was changed by another transaction before we started our update. 

To ensure that the lock will be effective, we detach the league entity after updating its state. This causes the entity to transition to the _detached_ state. We then reattach it, by calling the entity manager's `merge` method. At this point, the entity manager will detect a mismatch between the version of the entity and its persistent state. If the versions don't match, the entity manager will throw an `OptimisticLockException`, which we relay to the client as the (checked) `UpdateConflictException`.

Assuming that no conflict has occurred, we generate a view of the resulting state of the entity and return it. Before generating the view, we flush the entity manager's state, so that the version number in the generated view will match the current version number of the persistent entity.

## Use the Same View Template for Single-Entity Find and Update

When exposing service tier methods that allow a single entity instance to be retrieved (e.g. `findById`) and subsequently updated, _always_ use the same view template for generating the view and applying a view to update the entity. This ensures
that the view generated by your retrieval method can simply be edited by the client and resubmitted to update the entity.

In all of our examples in this section, we have used the same `LEAGUE_DETAIL` view template for all of the views produced and consumed by our `LeagueServiceBean`. Therefore a client can edit any of the properties of the league or the divisions it contains.

If there are properties of the entity that should not be updatable be the client, use the template builder's `allow`
directive to allow only READ access to such properties.

## Use the View Envelope for Collection Metadata

When the root node of a template is an array, Prospecto will enclose the array in an _envelope_, by default, when
generating a view. The envelope is an extra wrapper object that has a property whose name is the name of the root 
(array) node.

For example, suppose we created the following template that will provide a view for a collection of leagues.

```
public interface LeagueViews {
  
  ViewTemplate LEAGUE_LIST = ViewTemplateBuilderProducer
      .arrayOfObjects("leagues", League.class)
          .value("id")
          .value("name")
          .end()
      .build();

}
```

If we used the `LEAGUE_LIST` template to generate a view and write a JSON representation, it would look something like the following.

```
{
  "leagues":[
     {
       "id":"6c48b5b6-04b6-11e6-a3b7-53a6bfbe9ea9",
       "name":"Dixie Softball"
     }
  ]
}
```

Notice that the view is a single JSON object, with a `leagues` property that contains the array. We can use set the `WRAP_ARRAY_IN_ENVELOPE` writer option to `false` if we don't want array views wrapped in this manner. However, the wrapper is quite useful when we need to include additional metadata with the array.

Suppose that our list of leagues comes from a query that might return hundreds or thousands of `League` objects. A client might not want to receive all of the leagues in one response.  So we might make a REST resource method for the query that allows the client to specify an `offset` and a `limit` as query parameters. 

```
@Path("/leagues")
@Produces({ "application/json", "application/xml" })
public class LeagueResource {
  
  @Inject
  private LeagueService leagueService;

  @GET
  public void getLeagues(@QueryParam("offset") Long offset, @QueryParam("limit") Long limit) {
    return leagueService.findLeagues(offset, limit);
  }
}
```

The `offset` parameter specifies the starting index in the result set for the first result the client wants to receive and the `limit` specifies the maximum number of results to include in the response.

We could easily implement this in the service method implementation by using the `setFirstResult` and `setMaxResults` methods on a JPA `Query` object. In order to help the client in paginating the result set, we'd like to tell the
client how many results (leagues) are available in total, and the starting offset of the results in a given view.  Where do we put that information in the view? In the _envelope_.

```
@ApplicationScoped
public class LeagueServiceBean implements LeagueService {

  @PersistenceContext
  private EntityManager entityManager;

  @Inject
  private ViewContext viewContext;

  @Override
  public View getLeagues(Long offset, Long limit) {
    Query query = entityManager.createQuery(
        "select l from League order by name", League.class);
    if (offset != null) {
      query.setFirstResult(offset);
    }
    if (limit != null) {
      query.setMaxResults(limit);
    }

    List results = query.getResultList();

    View view = LeagueView.LEAGUE_LIST
       .generateView(results, viewContext);
    
    Long count = entityManager
        .createQuery("select count(*) from League", Long.class)
        .getSingleResult();

    View.Envelope envelope = view.getEnvelope();
    envelope.putProperty("offset", offset);
    envelope.putProperty("limit", results.size());
    envelope.putProperty("count", count);
      
    return view;
  }
}

If we called this method with `offset=20` and `limit=20` and there are 351 leagues in the database, the textual representation of the resulting view would look something like the following.

```
```
{
  "offset":20,
  "limit":10,
  "count:"351",
  "leagues":[
     {
       "id":"6c48b5b6-04b6-11e6-a3b7-53a6bfbe9ea9",
       "name":"Dixie Softball"
     },
     ... /* 9 other leagues */
  ]
}
```

Putting this sort of metadata in the view envelope avoids the need to create a Java class simply to hold a list of results with the associated metadata properties.
