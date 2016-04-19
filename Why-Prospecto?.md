This section might better be entitled "Why not _______?" where the blank is filled in with one of the following:

* [Domain Model Object Marshaling] (#why-not-domain-model-object-marshaling)
* [Data Transfer Object Marshaling] (#why-not-data-transfer-object-marshaling)
* [Textual Templates] (#why-not-text-templating)

Chances are quite good, if you've ever written a Java web application to expose a RESTful API for a rich persistent domain model, you've probably used one of these approaches. And you're probably already familiar with some of the shortcomings. But let's consider each of them to understand the context of the problems that Prospecto endeavors to address.

## Why Not Domain Model Object Marshaling

Many RESTful APIs produce views of the domain model for a client using a marshaling technology such as the Java API for XML Binding (JAXB) or the Jackson JSON Object Mapper. When using this approach, domain model classes are annotated to help the framework understand the structure of the XML or JSON that is to be produced. This works reasonably well in relatively small domain model. But it is often difficult to control in a complex object model, and it can thus lead to compromises in the model in order to handle limitations of the marshaller.

Let's look at a simple example from our demo domain.  Our domain model consists of both a `League` and a `Conference`.  The `League` type has bi-directional one-to-many association with the `Conference` type; i.e. a league has a set of member conferences, and a conference has a reference back to its league. 

Here's what these classes might look like, with JAXB annotations for XML marshaling.

```
@XmlRootElement
public class League {
  private UUID id;
  private String name;
  private Set<Conference> conferences = new LinkedHashSet<>();

  public UUID getId() { return id; }
  public void setId(UUID id) { return this.id; }
  public String getName() { return name; }
  public void setName(String name) { this.name = name; }
  public Set<Conference> getConferences() { return conferences; }
  public void setConferences(Set<Conference> conferences) { this.conferences = conferences; }  
}

public class Conference {
  private UUID id;
  private String name;
  private League league;

  public UUID getId() { return id; }
  public void setId(UUID id) { return this.id; }
  public String getName() { return name; }
  public void setName(String name) { this.name = name; }
 
  @XmlTransient
  public League getLeague() { return league; }
  public void setLeague(League league) { this.league = league; }
}
```

We could easily use a JAXB marshaller to produce an XML representation of a `League`. Note the because our object graph has a cycle, we've annotated the `league` property of `Conference` using `@XmlTransient`, so that JAXB won't try to follow this path in the graph.  That's great for an XML representation of a `League` but what if we also want to be able to produce an 
XML representation of a `Conference` -- we can't include any information about its conference. That sucks.

The Jackson JSON Object Mapper provides a slightly better solution for this particular problem. Using the `@JsonView` annotation, object properties can be associated with a logical view, offering a finer-grained control than `@XmlTransient` (or `@JsonTransient`).


Tends to expose too much knowledge of domain model to the client
breaks encapsulation
Difficult to control in a complex domain model
object graphs often have cycles that are inconvenient for marshaller
often end up compromising the domain model due to marshalling limitations
Difficult to produce different views of the same model information
different clients or different situations
e.g. contextual view filtering

## Why Not Data Transfer Object Marshaling

## Why Not Text Templating
