If your application uses Jackson to produce JSON views, or JAXB to produce XML views, Prospecto provides support to ease the migration. With Prospecto's optional Jackson or JAXB migration support, you can use Prospecto's `View` type in _data transfer objects_. This will allow you to gradually replace DTO types with Prospecto views.

* [Migrating from Jackson JSON with Data Transfer Objects] (#migrating-from-jackson-json-with-data-transfer-objects)
* [Migrating from JAXB with Data Transfer Objects] (#migrating-from-jaxb-with-data-transfer-objects)

## Migration Strategy for Data Transfer Object Marshaling

Suppose we have a legacy implementation of our RESTful web service API that uses our [domain model] (Using-View-Templates#domain-model) along with _data transfer objects_ (DTOs). Information from our domain model instances is copied to and from the corresponding DTOs with each client request.

The DTO classes form a hierarchy that is generally parallel to the class hierarchy of the domain model. So for each of our domain model entity types, we'll likely find a corresponding DTO. The DTOs are usually designed so that they form a tree-shaped graph of instances, or more precisely a directed acyclic graph.

If we were going to have a "view" of the teams in a division in our domain model using data transfer objects, we'd likely end up with a graph of DTO instances that looks something like the following.

![DTO Example] (figures/DTO-Example.png)

## Migrating from Jackson JSON with Data Transfer Objects

## Migrating from JAXB with Data Transfer Objects

