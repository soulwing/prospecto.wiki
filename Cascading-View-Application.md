In [Using View Templates] (Using-View-Templates) we saw how to use a very simple Prospecto view template along with JPA and JAX-RS to implement a RESTful web service that exposes CRUD operations on a small part of our example [domain model] (Using-View-Templates#domain-model). 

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

Why almost? Prospecto will indeed update the set of divisions in the league exactly as needed. However, in our domain model, 
the `Division` class in our model has a reference to the `League`. Prospecto can't (yet) know that this reference needs to be set when a division is added to a league. But we can easily arrange to be involved as Prospecto updates the set of divisions using a `ToManyAssociationManager`.

## Customizing To-Many Association Management During View Application

When Prospecto updates a collection or array association in your model, it uses a `ToManyAssociationManager`. The default implementation uses standard JavaBeans property accessors, reflection, and the methods of the Collections API to add, update, and remove elements in a collection association. You can implement your own association manager so that your application code can be involved in managing the collection.

The Prospecto API provides abstract implementations of the `ToManyAssociationManager` interface that you can extend to customize collection update as needed by your application. The way in which collections are managed varies slightly for unordered collections and indexed collections (those based on `List`). If the collection in your model is unordered (e.g. a Set), your association manager should extend `AbstractCollectionAssociationManager`. For List associations, your manager should extend `AbstractListAssociationManager`.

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

There are a several other methods on the `AbstractCollectionAssociationManager` we can override to make it work more efficiently. We will discuss this further in [Advanced Collection Management] (#advanced-collection-management).

### Registering an Association Manager

Association managers are registered with the view context. As described in [Best Practices#use-a-cdi-producer-to-create-the-view-context], a view context can be easily created and configured in a CDI producer method and then injected in every service bean in which it is needed.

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










