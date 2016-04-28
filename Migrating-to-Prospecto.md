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
  public View getManager() { return manager; }
  public void setManager(View manager) { this.manager = manager; }
}
```

When setting the `manager` property of a `TeamDTO` from the corresponding property of a `Team`, we'd generate a view.

```
teamDto.setManager(CONTACT_DETAILS.generateView(team.getManager(), viewContext));
```

When updating the `manager` property of a `Team` 
 

## Migrating from Jackson JSON with Data Transfer Objects

## Migrating from JAXB with Data Transfer Objects
