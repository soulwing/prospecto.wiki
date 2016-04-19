This page identifies several best practices for using Prospecto in your application.

### Declare View Templates as Interface Constants

View templates are immutable after construction. This allows them to be stored as static final references in your code.  A best practice is to declare your view templates as interface constants.

Here's an interface containing the league detail view we developed in [Getting Started] (Getting-Started).

    public interface LeagueViews {

      ViewTemplate LEAGUE_DETAIL = ViewTemplateBuilderProducer
          .object(League.class)
              .value("id")
              .value("name")
              .arrayOfObjects("conferences", Conference.class)
                  .value("id")
                  .value("name")
                  .end()
              .end()
          .build();

    }
