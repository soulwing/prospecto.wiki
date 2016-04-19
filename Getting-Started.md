This section shows how to get started using Prospecto. 

In the interest of keeping the examples as simple as possible, we'll avoid any using any frameworks other than Prospecto itself -- just POJOs, some JSON, some XML, and a little bit of imperative Java code to glue it all together.

* [Domain Model] (#domain-model)
* [A Simple View Template] (#a-simple-view-template)
* [Generating a View from a Template] (#generating-a-view-from-a-template)

### Domain Model

Our domain model has a `League` object that represents a sports league.  A 
`League` is a POJO with just a few of properties.

```
public class League {
  private UUID id;
  private String name;
  private Set<Conference> conferences = new LinkedHashSet<>();
  
  public UUID getId() { return id; }  
  public void setId(UUID id) { this.id = id; }
  public String getName() { return name; }
  public void setName(String name) { this.name = name; }  
  public Set<Conference> getConferences() { return conferences; }
  
}
```

A `League` as a one-to-many association to `Conference`.  Let's suppose for
now that a conference just has an id and a name and a reference back to its
`League`.

```
public class Conference {
  private UUID id;
  private String name;
  private League league;

  public UUID getId() { return id; }
  public void setId(UUID id) { this.id = id; }
  public String getName() { return name; }
  public void setName(String name) { this.name = name; }
  public void getLeague() { return league; }
  public void setLeague(League league) { this.league = league; }

}
```

If we had an instance of `League` with a couple of associated `Conference`
instances, and we wanted to produce a JSON representation of it, we might
want the JSON to look something like the following.

```
{
  "id":"6c48b5b6-04b6-11e6-a3b7-53a6bfbe9ea9",
  "name":"NCAA Softball",
  "conferences":[
    {
      "id":"74bc7ef8-04b6-11e6-9845-53c2208b3d58",
      "name":"Southeastern Conference"
    },
    {
      "id":"84394e06-04b6-11e6-b845-a3dad8d7aea9",
      "name":"Atlantic Coast Conference"
    }
  ]
}
```

Similarly, we might want an XML representation to look something like this:

```
<league>
  <id>6c48b5b6-04b6-11e6-a3b7-53a6bfbe9ea9</id>
  <name>NCAA Softball</name>
  <conferences>
    <conference>
      <id>74bc7ef8-04b6-11e6-9845-53c2208b3d58</id>
      <name>Southeastern Conference</name>
    </conference>
    <conference>
      <id>84394e06-04b6-11e6-b845-a3dad8d7aea9</id>
      <name>Atlantic Coast Conference</name>
    </conference>
  </conferences>
</league>
```

### A Simple View Template

The central concept in Prospecto is the _view template_. A view template
describes a hierarchical structure of information from your domain model.  

The following shows how we might construct a view template for a `League`.

```
ViewTemplate leagueDetail = ViewTemplateBuilderProducer
  .object(League.class)
      .value("id")
      .value("name")
      .arrayOfObjects("conferences", Conference.class)
          .value("id")
          .value("name")
          .end()  
      .end()
  .build();
```

View templates are created using a `ViewTemplateBuilder`. The 
`ViewTemplateBuilderProducer` class provides several static methods that are
used to obtain a template builder.  In this example, we used the `object`
method to get a builder for a template whose root is a single object of 
`League` type.  As you can see, our `leagueDetail` template includes the 
`id` and `name` properties of the subject league, and an array which will 
include the details for each conference in the league.

### Generating a View from a Template

Using an instance of `League` and our template, we can generate a 
`View` containing the details of our league as follows.

```
League league = new League();
league.setId(UUID.randomUuid());
league.setName("NCAA Softball");

Conference secConference = new Conference();
secConference.setId(UUID.randomUuid());
secConference.setName("Southeastern Conference");
league.getConferences().add(secConference);

Conference accConference = new Conference();
accConference.setId(UUID.randomUuid());
accConference.setName("Atlantic Coast Conference");
league.getConferences().add(accConference);

ViewContext context = ViewContextProducer.newContext();
View leagueView = leagueDetail.generateView(league, context);
```

After constructing and associating some model instances, we use the 
`leagueDetail` template to generate a `View` instance.  The view instance
contains all of the details that were extracted from the `league` model 
instance, and it knows how to build a hierarchical structure that is
consistent with the structure specified in the view template. 

In order to create a view from a view template, we need a _view context_. In 
this example, we simply create one using the provided producer. However, in 
a real application, the view context is a powerful object that you can use to
customize many aspects of the view generation and view application processes.
More on the power of the view context later.   

The `View` instance we generated is *not* JSON or XML or any other textual 
representation of the model data. We can easily create any supported textual
representation of our view using using a `ViewWriter` as shown in the 
following example.

```
ViewWriterFactory writerFactory = ViewWriterFactoryProducer.getFactory("JSON");
writerFactory.newWriter(leagueView, System.out).writeView();
```

We could also generate XML just as easily.

```
ViewWriterFactory writerFactory = ViewWriterFactoryProducer.getFactory("XML");
writerFactory.newWriter(leagueView, System.out).writeView();
```