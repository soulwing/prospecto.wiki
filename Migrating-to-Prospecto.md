If your application uses Jackson to produce JSON views, or JAXB to produce XML views, Prospecto provides support to ease the migration. With Prospecto's optional Jackson or JAXB migration support, you can use Prospecto's `View` type in _data transfer objects_. This will allow you to gradually replace DTO types with Prospecto views.

* [Migrating from Jackson JSON with Data Transfer Objects] (#migrating-from-jackson-json-with-data-transfer-objects)
* [Migrating from JAXB with Data Transfer Objects] (#migrating-from-jaxb-with-data-transfer-objects)

## Migration Strategy for Data Transfer Object Marshaling

Suppose we have a legacy implementation of our RESTful web service API that uses our [domain model] (Using-View-Templates#domain-model) along with _data transfer objects_ (DTOs). Information from our domain model instances is copied to and from the corresponding DTOs with each client request.

The DTO classes form a hierarchy that is generally parallel to the class hierarchy of the domain model. So for each of our domain model entity types, we'll likely find a corresponding DTO. The DTOs are usually designed so that they form a tree-shaped graph of instances, or more precisely a directed acyclic graph.

If we were going to have a "view" of the teams in a division in our domain model using data transfer objects, we'd likely end up with a graph of DTO instances that looks something like the following.

![DTO Example] (figures/DTO-Example.png)

Each DTO would be a simple JavaBean. For value types in the domain model, each DTO would have a corresponding simple data type understood by the marshaller. For associations to other entity types in the domain, the DTO type would have an association to the corresponding DTO type.

For example, the `TeamDTO` would probably be defined as follows.

```
public class TeamDTO {
  private Long id;
  private Long version;
  private String name;
  private ContactDTO manager;

  public Long getId() { return id; }
  public void setId(Long id) { this.id = id; }
  public Long getVersion() { return version; }
  public void setVersion(Long version) { this.version = version; }
  public String getName() { return name; }
  public void setName(String name) { this.name = name; }
  public ContactDTO getManager() { return manager; }
  public void setManager(ContactDTO manager) { this.manager = manager; }
}
```

In the domain model, a `Team` has a many-to-one association with the its `Team` instances. In the DTO model, the `TeamDTO` has a many-to-one association with its `ContactDTO` instance.

In an implementation, there would be a lot of code that simply moves information back and forth between domain model instances and DTO instances. You're probably already familiar with what that looks like.

Now, suppose we wanted to migrate from using DTOs to using Prospecto views. Where should we start? The place to start is at the "leaves" of the DTO model.  We could begin by replacing `ContactDTO` with a Prospecto view.  The `ContactDTO` type would be defined something like the following.

```
public class ContactDTO {

  private Long id;
  private Long version;
  private String surname;
  private String[] givenNames;

  // ... getters and setters for each of the properties
}
```

In a view template, we would probably want the same properties.

```
ViewTemplate CONTACT_DETAILS = ViewTemplateBuilderProducer
    .reference(Contact.class)
        .value("id")
        .value("version")
        .value("surname")
        .value("givenNames")
        .end()
    .build();
```

In the `TeamDTO` we'd change the type for the `manager` property from `ContactDTO` to `View`.

```
CONTACT_DETAILS.createApplicator(teamDto.getManager(), viewContext)
```

When setting the `manager` property of a `TeamDTO` from the corresponding property of a `Team`, we'd generate a view.

```
teamDto.setManager(CONTACT_DETAILS.generateView(team.getManager(), viewContext));
```

When updating the `manager` property of a `Team`, we need to think about whether the team object _owns_ the manager in the sense that it would/should create/update/delete the manager when the team is created/updated/deleted, or whether the team simply holds a reference to a manager object that has a lifecycle of its own. Generally, for any association that is _one-to_ (i.e. one-to-one or one-to-many) one side of the association owns the object and is responsible for the lifecycle of the associated object. For a _many-to_ association (i.e. many-to-one or many-to-many) the relationship is weaker -- one side of the association simply holds a reference to the other object.

The answer to this question of ownership determines how we should handle a request to create or update the team represented by our `TeamDTO` should handle the association to the `manager` view. Since in this model, the question could reasonably be answered either way, let's consider both cases.

### Updating a Many-to-One Association between a DTO and a View

If the relationship between `TeamDTO` and the `manager` property is many-to-one, then when we use the DTO to update a team we'll need to resolve a reference to the manager.

```
Contact manager = (Contact) CONTACT_DETAILS.createApplicator(teamDto.getManager(), viewContext).resolve();
team.setManager(manager);
```

### Updating a One-to-One Association between a DTO and a View

If the relationship between `TeamDTO` and the `manager` property is one-to-one, then we'll need to either create or update the manager when using the DTO to update a team.

```
ViewApplicator applicator = CONTACT_DETAILS.createApplicator(teamDto.getManager(), viewContext);
if (team.getManager() == null) {
  team.setManager((Contact) applicator.create());
}
else {
  applicator.update(team.getManager());
}
```

### Updating a To-Many Association Between a DTO and a View

The same principles used for _to-one_ associations apply where the DTO has a _to-many_ association to a view. If the relationship is one-to-many, you'll need to update the collection on one side of the association to create/update 
instances of associate objects. If the the relationship is many-to-many, you'll need to update the collection on one
side of the relationship to contain the appropriate collection of references. The `ViewApplicator` provides methods for handling each of these cases for different kinds of collections.

## Migrating from Jackson JSON with Data Transfer Objects

If you're using Jackson JSON to serialize/deserialize your DTOs as JSON text, you'll use Prospecto's Jackson module (`prospecto-jackson`) and add some additional Jackson annotations to your DTO so that Jackson can delegate the handling of `View` objects to Prospecto.

```
public class TeamDTO {
  private Long id;
  private Long version;
  private String name;

  @JsonSerialize(using = ViewSerializer.class)
  @JsonDeserialize(using = ViewDeserializer.class)
  private ContactDTO manager;

  public Long getId() { return id; }
  public void setId(Long id) { this.id = id; }
  public Long getVersion() { return version; }
  public void setVersion(Long version) { this.version = version; }
  public String getName() { return name; }
  public void setName(String name) { this.name = name; }
  public ContactDTO getManager() { return manager; }
  public void setManager(ContactDTO manager) { this.manager = manager; }
}
```

You could also apply these annotations to the `getManager` method instead applying them to the field.

## Migrating from JAXB with Data Transfer Objects

If you're using JAXB to serialize/deserialize your DTOs as XML, you'll use Prospecto's JAXB module (`prospecto-jaxb`) and add an additional JAXB annotations to your DTO so that JAXB can delegate the handling of `View` objects to Prospecto.

```
public class TeamDTO {
  private Long id;
  private Long version;
  private String name;

  @XmlJavaTypeAdapter(ViewAdapter.class)
  private ContactDTO manager;

  public Long getId() { return id; }
  public void setId(Long id) { this.id = id; }
  public Long getVersion() { return version; }
  public void setVersion(Long version) { this.version = version; }
  public String getName() { return name; }
  public void setName(String name) { this.name = name; }
  public ContactDTO getManager() { return manager; }
  public void setManager(ContactDTO manager) { this.manager = manager; }
}
```

This annotation could also be applied to the `getManager` method.
