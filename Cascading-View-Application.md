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

