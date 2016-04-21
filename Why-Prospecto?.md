This section might better be entitled "Why not _______?" where the blank is filled in with one of the following:

* [Domain Model Object Marshaling] (#why-not-domain-model-object-marshaling)
* [Data Transfer Object Marshaling] (#why-not-data-transfer-object-marshaling)
* [Textual Templates] (#why-not-text-templating)

Chances are quite good, if you've ever written a Java web application to expose a RESTful API for a rich persistent domain model, you've probably used one of these approaches. And you're probably already familiar with some of the shortcomings. But let's consider each of them to understand the context of the problems that Prospecto endeavors to address.

## Why Not Domain Model Object Marshaling?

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

Using un-marshalled domain model objects to update the domain model can be quite tricky. If it were just a matter of letting the un-marshaller instantiate the objects and inject properties, it wouldn't be too bad, but often domain model objects have inherent behaviors that might be bypassed by the un-marshaller.

## Why Not Data Transfer Object Marshaling?

The _data transfer object_ pattern arose from the early days of Java EE, when domain model types were serialized and transmitted over the network between EJBs. Domain model types were typically container-managed entities, and thus had framework-imposed complex behaviors and state that made them unsafe to share between systems directly. A simple and easily serialized data transfer object (DTO) was used instead. A typical DTO was a simple public bean with JavaBeans-style accessor methods.

DTOs are commonly used to produce client views of a complex domain model. The DTO's simplicity allows it to be easily marshaled using JAXB or the Jackson JSON Object Mapper. The DTO acts as a simple form of encapsulation around the domain model, since the DTO need not model every property of the domain or model each property in the same manner as the domain itself. Different DTOs can be created to produce different views for different situations. 

The fundamental problem with this approach is that the DTOs end up looking like a [parallel class hierarchy] (http://c2.com/cgi/wiki?ParallelClassHierarchies). Parallel class hierarchies can be expensive to maintain, because they are inherently coupled &mdash; a change in one hierarchy imposes a need to make corresponding changes in the other hierarchy.

The very nature and purpose of DTOs imposes a significant source of overhead to every change in the domain model. For each domain model class and its corresponding DTO, there must exist code to transfer properties to and from the DTO while properly maintaining relationships between model instances. Such code must have rigorous testing because of its error prone nature. Lastly, it is quite difficult to generalize the necessary code in a manner that honors the principle that classes should be closed for modification but open for extension.

## Why Not Text Templating?

Using a text templating toolkit such as [Velocity] (http://velocity.apache.org) or [Freemarker] (http://freemarker.org) is a straightforward way to generate a view for a model object, but it does suffer from a few drawbacks.

1. It can produce a view, but it offers no help in "consuming" a view to update your model.
2. If you want to produce more than one textual representation, you need a different template for each representation. Having multiple templates for the same conceptual view can be a bit of maintenance challenge &mdash; there's apt to be some occasional divergence between the two different representations.
3. There's no way to test your views apart from parsing the resulting representation.
