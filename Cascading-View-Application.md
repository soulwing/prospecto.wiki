* [Transparent Association Management](#transparent-association-management)
* [Customizing To-Many Association Management](#customizing-to-many-association-management)
  * [Registering an Association Manager](#registering-an-association-manager)
* [Advanced Management of To-Many Associations](#advanced-management-of-to-many-associations)
* [Advanced Management of Indexed To-Many Associations](#advanced-management-of-indexed-to-many-associations)
* [Advanced Management of To-One Associations](#advanced-management-of-to-one-associations)
* [Resolving References for Many-To Associations](#resolving-references-for-many-to-associations)

## Transparent Association Management

In [Using View Templates](Using-View-Templates) we saw how to use a very simple Prospecto view template along with JPA and JAX-RS to implement a RESTful web service that exposes CRUD operations on a small part of our example [domain model](Using-View-Templates#domain-model). 

We imagined a web application that would be used to manage youth sports leagues, and implemented a RESTful API that would allow a user to create a league, view and update its properties, and delete a league when no longer needed. In our implementation, Prospecto and JPA did most of the work. We simply had to define an appropriate view template and pass views back and forth between our client and the web service.

Now let's see what we need to do if our view template includes details for associated objects in our model. A `League` has a set of `Division` objects. Our web application designer tells us that in the UI, after a league has been created, she wants to display a panel that allows the user to set up all of the divisions in the league. The panel will have a button to add another division, and the details for each division will be displayed in columns that the user can edit. When the user has put in the details for all of the divisions he would click a save button to save the configuration of the league.

Later, the user could edit the configuration of the league using the same panel. The panel would display all of the existing divisions, so allow the properties to be edited, and divisions could be added or removed. When all of the desired changes were made, the user would click the save button.

Let's assume for the moment that we have an existing league and, somehow, some divisions have been added to it. What might the JSON representation look like?

```
{
    "id":1,
    "version":0,
    "name":"Blacksburg Dixie Softball",
    "divisions":[
        {
            "id":2,
            "version":0,
            "name":"Angels",
            "ageLimit":10,
            "gender":"FEMALE",
        },
        {
            "id":68,
            "version":0,
            "name":"Ponytails",
            "ageLimit":12,
            "gender":"FEMALE"
        },
        {
            "id":103,
            "version":0,
            "name":"Belles",
            "ageLimit":15,
            "gender":"FEMALE"
        }
    ]
}
```

The view will simply have an array of division objects, each of which contains the properties of that division. Let's modify our league template so that it will produce that view.

```
public interface LeagueViews {

  ViewTemplate LEAGUE_DETAILS = ViewTemplateBuilderProducer
      .object(League.class)
          .value("id")
          .value("version")
          .value("name")
          .arrayOfObjects("divisions")
              .value("id")
              .value("version")
              .value("name")
              .value("ageLimit")
              .value("gender")
              .end()
          .end()
      .build();

}
```

If our client were to create a league after the view template was modified in this way, the resulting view would contain an empty array of divisions.

The UI will provide controls to allow the user to add divisions to the league. What if the client simply includes newly created divisions in the array of divisions in a PUT request for the league? 

Assuming that we've configured the JPA association to cascade the PERSIST and MERGE operations, it'll (almost) just work. There's (almost) nothing else we need to do to support creating or updating a league and its associated divisions. When applying the input view to a league instance, it will reconcile the contents of the set of divisions to match the divisions specified in the view; it adds, updates, or removes division entities as needed.

Why almost? Prospecto will indeed update the set of divisions in the league exactly as needed. However, in our domain model,  the `Division` class in our model has a reference to the `League`. Prospecto can't (yet) know that this reference needs to be set when a division is added to a league. But we can easily arrange to be involved as Prospecto updates the set of divisions using a `ToManyAssociationManager`.

## Customizing To-Many Association Management

When Prospecto updates a collection or array association in your model, it uses a `ToManyAssociationManager`. The default implementation uses standard JavaBeans property accessors, reflection, and the methods of the Collections API to add, update, and remove elements in a collection association. You can implement your own association manager so that your application code can be involved in managing the collection.

The Prospecto API provides abstract implementations of the `ToManyAssociationManager` interface that you can extend to customize collection update as needed by your application. The way in which collections are managed varies slightly for unordered collections and indexed collections (those based on `List`). If the collection in your model is unordered (e.g. a Set), your association manager should extend `AbstractCollectionAssociationManager`. For List associations, your manager should extend `AbstractListAssociationManager`; see [Advanced Management of Indexed To-Many Associations](#advanced-management-of-indexed-to-many-associations)

To customize the management of the association between a league and its divisions, we'll extend `AbstractCollectionAssociationManager`.

```
public class LeagueDivisionAssociationManager
    extends AbstractCollectionAssociationManager<League, Division> {

  public static final LeagueDivisionAssociationManager INSTANCE =
      new LeagueDivisionAssociationManager();

  private LeagueDivisionAssociationManager() {}

  @Override
  public boolean supports(AssociationDescriptor descriptor) {
    return League.class.isAssignableFrom(descriptor.getOwnerType())
        && Division.class.isAssignableFrom(descriptor.getAssociateType());
  }

  @Override
  public boolean add(League league, Division division) {
    division.setLeague(league);
    return super.add(league, division);
  }

  @Override
  public boolean remove(League league, Division division) {
    boolean removed = super.remove(league, division);
    if (removed) {
      division.setLeague(null);
    }
    return removed;
  }

}
```

An association manager implementation _must_ be thread safe. As a best practice, design your association managers as stateless singletons as shown in this example.

The `supports` method is used by Prospecto to find an appropriate manager for an association between two model types. It gets an `AssociationDescriptor` that describes the association. An implementation `supports` can use any of the properties this descriptor to determine whether it is an appropriate manager.

* `ownerType` is the model type specified in the view node that contains the subject array node
* `associateType` is the model type the model type specified for the array node itself
* `propertyName` is the name of the subject collection on the owner type

In most cases, as shown in this implementation, it is sufficient to simply compare the owner type and associate type in the descriptors to those declared for the type parameters on our manager subclass.

We override the `add` method so that we can ensure that each division added to the collection has its league reference properly set. While not strictly necessary, we also override `remove` so that we can clear the reference to the league when a division is removed from the league.

There are a several other methods on the `AbstractCollectionAssociationManager` we can override to make it work more efficiently. We will discuss this further in [Advanced Management of To-Many Associations](#advanced-management-of-to-many-associations).

### Registering an Association Manager

Association managers are registered with the view context. As described in [Best Practices](Best-Practices#use-a-cdi-producer-to-create-the-view-context), a view context can be easily created and configured in a CDI producer method and then injected in every service bean in which it is needed.

```
@ApplicationScoped
public class ViewContextProducerBean {

  @Produces
  @ApplicationScoped
  public ViewContext newContext() {
    ViewContext context = ViewContextProducer.newContext();

    context.getAssociationManagers().append(
        LeagueDivisionAssociationManager.INSTANCE);
 
    // other configuration of the context here

    return context;
  }

}
```

We register our association manager by fetching the context's collection of association managers and appending to it. The collection of managers is ordered; the first manager that claims to support a given association descriptor is selected. In applications with a rich model type model with lots of subclassing, it is necessary to strategically order the registered association managers. For this reason the collection supports appending, prepending, or coercion to `List` type (allowing managers to be inserted at any position).

Once our league-division association manager is properly registered with the context, our UI can POST or PUT a view of the league details that includes division object representations, and Prospecto will properly manage the collection of divisions to add, update, or remove instances.

## Advanced Management of To-Many Associations

You might (and should) be asking yourself 

> _When Prospecto updates the collection of divisions, how does it determine which members are existing and which are new_?  

Every `ToManyAssociationManager` has a `findAssociate` method that is used to find existing members of the collection when applying the members specified in the view. This method has the following signature.

```
E findAssociate(T owner, ViewEntity associateEntity) throws Exception;
```

Types _T_ and _E_ are the owner model type and associate model type, respectively. In our example `League` is the owner type and `Division` is the associate type. When calling this method during view application, Prospecto passes it a reference to the instance of the owner model whose collection is being modified. The second argument (a `ViewEntity`) is a map-like object that acts as a temporary holder for all of the properties of associate instance that are expressed in the view.

Let's consider an example. Suppose our client submits a POST request to create a league, with the following in the request body.

```
{
    "name":"Blacksburg Dixie Softball",
    "divisions":[
        { 
            "name":"Angels",
            "ageLimit":10,
            "gender":"FEMALE"
        }
    ]
}
```

When Prospecto encounters the `divisions` property in the view, it will enlist our `LeagueDivisionAssociationManager` to manage the collection of divisions. When it encounters the division object specified in the view, it will call the manager's `findAssociate` method. The default implementation of this method uses the `ViewEntity` that was passed in to create an instance of the collection's component type and inject the values specified in the view. It then iterates the collection, comparing each existing division to the one it created. 

The default implementation of `findAssociate` uses `equals` to compare the entity in the view to each entity in the collection. This works well if your entity types implement `equals` using the entity's persistent identifier or some other unique identifier that is not nullable after the entity has been made persistent. In the Prospecto demo application, the `equals` method for `Division` is implemented as follows.

```
  public boolean equals(Object obj) {
    if (obj == this) return true;
    if (id == null) return false;
    if (!(obj instanceof Division)) return false;
    return this.id.equals(((Division) obj).id);
```

In order to determine whether a division exists using `equals`, Prospecto must instantiate a new `Division` and inject the properties from the view entity. The entity must have a no-arg constructor (this isn't usually a problem, since JPA requires the same), and the property injection is performed using reflection-based techniques which perform reasonably well in most circumstances. 

However, if instances of our model types will have large to-many associations, we may want to override `findAssociate` to avoid some of this overhead.  Let's learn how.

The `findAssociate` method is called with two arguments. In our `LeagueDivisionAssociationManager`, the `owner` reference will be an instance of `League`.  The `associateEntity` entity acts as placeholder for an instance of `Division` containing the properties specified in the view. The `ViewEntity` type has a map-like API. When `findAssociate` is called for the division object in our example view, it will satisfy the following.

```
  assert associateEntity.getType().equals(Division.class);
  assert.associateEntity.get("id", Long.class) == null;
  assert associateEntity.get("name", String.class).equals("Angels");
  assert associateEntity.get("ageLevel", Integer.class).equals(10);
  assert associateEntity.get("gender", Gender.class).equals(Gender.FEMALE);
```

In order to determine whether a division specified in the view exists in the collection, we really only need to try to find an existing division whose `id` matches the one specified in the view (if any).  We can avoid instantiating and initializing a new `Division` in order to do the comparison, as follows.

```
  @Override
  public Division findAssociate(League league, ViewEntity associateEntity) 
      throws Exception {
    final Long id = associateEntity.get("id")
    if (id == null) return null;
    for (Division division : league.getDivisions()) {
      final Division division = i.next();
      if (id.equals(division.getId())) {
        return division;
      }
    }
    return null;
  }
```

In essence, we are doing the same thing as the comparison using `equals`, but with less overhead. We take advantage of the fact that the `id` is the key property, and compare the one specified in the view (if any) to the identifier of each existing division in the collection.

After the league has been created with the division specified, a GET request for the league would return something like the following.

```
{
    "id":101,
    "version":0,
    "name":"Blacksburg Dixie Softball",
    "divisions":[
        {
            "id":102,
            "version":0,
            "name":"Angels",
            "ageLimit":10,
            "gender":"FEMALE"
        }
    ]
}
```

Now suppose our client edits the array of divisions and makes a PUT request with a body containing the following.

```
{
    "id":101,
    "version":0,
    "name":"Blacksburg Dixie Softball",
    "divisions":[
        {
            "id":102,
            "version":0,
            "name":"Ponytails",
            "ageLimit":12,
            "gender":"FEMALE"
        },
        {
            "name":"Angels",
            "ageLimit":10,
            "gender":"FEMALE"
        }
    ]
}
```

Our `findAssociate` implementation will find the division with `id=102` and its property values will be replaced with those in the view. The other division in the view will be added to the collection.

## Advanced Management of Indexed To-Many Associations

When your model contains an association that uses the `List` type, Prospecto uses an association manager that implements the `ToManyIndexedAssociationManager` interface. When updating the subject list in the model, an indexed association manager maintains the order of the collection so that it matches the order specified in the input view.

The default manager implementation extends the `AbstractListAssociationManager`. If you want to register your own manager for a list association, you can extend this base type instead of `AbstractCollectionAssociationManager`. The key methods to override are `indexOf` and the `add` and `remove` methods. The specification for `indexOf` is similar to `findAssociate`, but instead of returning the actual model instance of an existing associate, it merely returns its index in the collection.

## Advanced Management of To-One Associations

In some circumstances, you might want to have application code involved when a many-to-one or one-to-one association in your model is updated. In this case you can register a `ToOneAssociationManager`. The default implementation extends `AbstractToOneAssociationManager`.

## Resolving References for Many-To Associations

In many domain models, a many-to-one or many-to-many association is used when an entity holds a reference to another entity, but it does not "own" the referenced entity. For example, in our sample domain model a `RosterPlayer` has a many-to-one association to `Player`. Similarly, a `Player` has a many-to-one relationship to a `Division`. 

When applying a view to update a `RosterPlayer`, you could use an association manager to resolve the reference to an existing `Player` and perhaps to create a new persistent `Player` if it doesn't already exist. Because this needs comes up quite frequently, Prospecto provides a simpler alternative. You can instead indicate in the view template that a nested object is a reference to another object and provide a simple `ReferenceResolver` that is capable of locating the referenced entity, optionally creating it if it doesn't exist. 

Let's suppose we have a view template for a `Team` that we want to use to manage a roster of players.

```  
public interface TeamViews {  
 
  ViewTemplate TEAM_DETAIL = ViewTemplateBuilderProducer
      .object(Team.class)
          .value("id")
          .value("version")
          .value("name")
          .reference("division")
              .value("id")
              .value("name")
              .end()
          .arrayOfObjects("roster")
              .value("id")
              .value("version")
              .reference("player", Player.class)
                  .value("id")
                  .value("surname")
                  .value("givenNames")
                  .value("preferredName")
                  .value("birthDate")
                     .attribute("roleRequired", "MANAGER")
                  .end()
              .value("jerseyNumber")
              .value("position")
              .end()
          .end()
      .build();

}
```

In this view template, the _division_ property of the team is specified using `reference`. Similarly the _player_ property of each element of the roster array is specified as a `reference`. If we use this view to create or update a team, Prospecto will attempt to find a `ReferenceResolver` objects in the view context to resolve the division and player references.

A reference resolver that supports the `Division` type could be implemented as follows.

```
public DivisionReferenceResolver implements ReferenceResolver {

  private final EntityManager entityManager;

  public DivisionReferenceResolver(EntityManager entityManager) {
    this.entityManager = entityManager;
  }

  public boolean supports(Class<?> type) {
    return Division.class.isAssignableFrom(type);
  }

  public Object resolve(Class<?> type, ViewEntity reference) 
      throws ViewInputException {
    Object id = reference.get("id");
    Division division = entityManager.find(Division.class, id);
    if (division == null) {
      throw new ViewInputException("division " + id + " does not exist");
    }
    return division; 
  }

}
```

The `supports` method simply checks that the requested type is `Division`. The resolve method gets the type that is requested to be resolved (`Division` in this case) along with a `ViewEntity`. The view entity object contains all of the properties of reference specified in the view template. In this case, the view entity will contain two properties; _id_ and _name_. We can use these properties in any manner we wish to resolve the reference to a `Division` object. For our resolver, we inject an `EntityManager` in the constructor and use it to find the referenced entity. If we don't find it we throw an exception to abort application of the view. Otherwise, we simply return the division entity we found. Prospecto will then inject this division instance into the team instance.

We could change the resolver to create divisions "on the fly". Instead of throwing an exception, the resolver could instantiate a new Division, set the name (using the _name_ property from the view entity), persist it using the entity manager, and then return the newly persistent division.

Before we can apply this view to create or update a team, we must first register our reference resolver with the view context.

```
  ReferenceResolver divisionReferenceResolver = new DivisionReferenceResolver(entityManager);
  viewContext.getReferenceResolvers().append(divisionReferenceResolver);
```

A very similar approach would be used to resolve the player reference in the roster array of the view.
