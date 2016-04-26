This section describe the inherent type coercion capabilities for view value types as well as the use of custom `ValueTypeConverter` instances when the built-in support is not sufficient to meet the needs of your application.

* [What is a Value Type?] (#what-is-a-value-type)
* [Value Type Coercion] (#value-type-coercion)
* [Using Custom Value Type Converters] (#using-custom-value-type-converters)
* [Converters Included with Prospecto] (#converters-included-with-prospecto)
  * [Date Type Converter] (#date-type-converter)
  * [Calendar Type Converter] (#calendar-type-converter)
  * [Property-Extracting Value Type Converter] (#property-extracting-value-type-converter)

## What is a Value Type?

In Prospecto, a value type is anything that is represented in a view as a string, number, or boolean.  Using a combination of type _coercion_ and type _conversion_, Prospecto can treat a wide variety of Java types as value types.

## Value Type Coercion

In the textual representation of a view, all value types are represented as strings, numbers, or booleans; these correspond to the fundamental types supported by JSON, and are representable in virtually any other format (e.g. XML, YAML, etc).

When writing a view or reading a textual representation to create a view, Prospecto automatically coerces many value types automatically. _Coercion_ is a bi-directional mapping between a Java type and either a string, number, or boolean representation in a view.  Prospecto can automatically coerce any of these Java types:

* `String`, `Boolean`
* all JDK subtypes of `Number` (including `BigDecimal` and `BigInteger`)
* all Java primitive types (`int`,`long`, `boolean`, etc)
* all `enum` types
* `java.util.Date` and its subtypes
* `java.util.Calendar`
* `java.util.UUID`

Most of these types have obvious view representations using a string, number, or boolean. When coercing values from a view representation, Prospecto allows a string to be used in place of number or boolean, where the string contains a legitimate number, or the value "true" or "false", respectively.

Values of a Java `enum` are represented using a string containing the value of `name()` for an instance in the enumeration.

In JSON, `Date` and `Calendar` values are represented using the epoch offset in milliseconds. In XML, these values are represented using the XML Schema `dateTime` type. When coercing a view representation to model property for one of these types, if the view value is a number, it is assumed to be the epoch offset in milliseconds. If the view value is a string, it assumed to use the XML Schema `dateTime` type format.

In addition to the types above, Prospecto can treat as a value type almost any Java type that has a well-defined string representation and a means of creating a new instance given a string representation; either a public constructor or a public static `valueOf` method. 

If `MyValueType` has a public constructor that takes a string argument, given an instance _v_ of `MyValueType`, the following must hold true:

```
v.equals(new MyValueType(v.toString()))
```

Similarly, if `MyValueType` has a public static `valueOf` method that takes a string argument, given an instance _v_ of `MyValueType`, the following must hold true:

```
v.equals(MyValueType.valueOf(v.toString()))
```

## Using Custom Value Type Converters

Prospecto's automatic type coercion handles most value types automatically; even those defined in your model, assuming that you can meet the constraints specified in the previous section. However, there are some situations for which you'll need write a custom `ValueTypeConverter`.

* for whatever reason, the value type cannot easily satisfy the requirements for automatic coercion
* there is more than one legitimate view representation of a value type; e.g. dates, times
* conversion relies on context; e.g. a converter that needs to know the user's locale

Suppose our model defines a value type to represent monetary values, which includes both a numeric value and a currency. An example of a `Money` type appears below.

```
public class Money {
  private final BigDecimal value;
  private final Currency currency;

  public Money(BigDecimal value, Currency currency) {
    if (value == null || currency == null) {
      throw new NullPointerException("value and currency are required");
    }
    this.value = value;
    this.currency = currency;
  }

  public BigDecimal getValue() { return value; }

  public Currency getCurrency() { return currency; }

  @Override
  public int hashCode() { return Objects.hash(value, currency); }

  @Override
  public boolean equals(Object obj) {
    if (obj == this) return true;
    if (!(obj instanceof Money)) return false;
    Money that = (Money) obj;
    return Objects.equals(this.value, that.value)
        && Objects.equals(this.currency, that.currency);
  }
}
```

Like any good value type, an instance of `Money` is immutable after it is created, it exposes its component properties via accessors, and it implements `equals` and `hashCode` appropriately.

What about `toString`? Can't our `Money` type have an implementation that incorporates the value and the currency? The exact format of a monetary value varies a great deal depending on locale. In order to produce a proper string representation, we'll need the user's locale as context for choosing the right format.

If we wanted to write a custom `ValueTypeConverter` for our `Money` type, it could be written as follows.

```
public class MoneyConverter implements ValueTypeConverter {

  public static final char DEFAULT_DELIMITER = '|';

  private char delimiter = DEFAULT_DELIMITER;

  @Override
  public boolean supports(Class<?> type) {
    return Money.class.isAssignableFrom(type);
  }

  @Override
  public Class<?> getType() {
    return Money.class;
  }

  @Override
  public Object toViewValue(Object modelValue, ViewContext context)
      throws Exception {
    Money money = (Money) modelValue;
    Currency currency = money.getCurrency();
    Locale locale = context.get(Locale.class);
    StringBuilder sb = new StringBuilder();

    NumberFormat format = NumberFormat.getCurrencyInstance(locale);
    format.setCurrency(currency);
    sb.append(format.format(money.getValue()));
    sb.append(delimiter);
    sb.append(currency.getCurrencyCode());
    sb.append(delimiter);
    sb.append(currency.getSymbol());
    return sb.toString();
  }

  @Override
  public Object toModelValue(Object viewValue, ViewContext context)
      throws Exception {
    String text = (String) viewValue;
    int i = text.indexOf(delimiter);
    if (i == -1) {
      throw new IllegalArgumentException("invalid money representation");
    }
    String number = text.substring(0, i);

    int j = text.indexOf(delimiter, i + 1);
    if (j == -1) {
      j = text.length();
    }

    String currencyCode = text.substring(i + 1, j);
    Currency currency = Currency.getInstance(currencyCode);
    Locale locale = context.get(Locale.class);

    NumberFormat format = NumberFormat.getCurrencyInstance(locale);
    format.setCurrency(currency);
    Number value = format.parse(number);
    return new Money(BigDecimal.valueOf(value.doubleValue()), currency);
  }

  public char getDelimiter() { return delimiter; }

  public void setDelimiter(char delimiter) { this.delimiter = delimiter; }
}
```

This converter produces a view representation with a formatted currency value, along with additional details such as the international currency code, and the symbol used to represent the currency. When converting the view representation, it parses the input value to determine the numeric value and currency.

When formatting or parsing a value, it gets a `Locale` object from the view context. We could easily put the server's locale into the view context when we create it. Later, we'll see how to arrange to put the client's locale into the view context as we're processing a template to generate or apply a view.

> This example is a bit contrived. A client probably wouldn't want a formatted currency value, since the client will likely need to perform other calculations using the numeric value. We could make our `Money` type have a `toString` that produces a string representation containing the unscaled numeric value, along with the scale, and the international currency code. We could similarly make a `valueOf` that takes such a string representation and parses to create a `Money` instance. Then Prospecto's automatic type coercion would do all of the work for us.

If we want our converter to be used for all instances of the `Money` value type, wherever they appear in our model, we 
register our converter with the view context. As described in [Best Practices] (Best-Practices#use-a-cdi-producer-to-create-the-view-context), we typically create and configure the `ViewContext` using a CDI producer method.

```
@ApplicationScoped
public class ViewContextProducerBean {

  @Produces
  @ApplicationScoped
  public ViewContext newContext() {
    ViewContext context = ViewContextProducer.newContext();
 
    context.getValueTypeConverters().append(new MoneyConverter());

    // other configuration here

    return context;
  }

}
```

For situations in which we only want to use a converter for a specific value in a view template, the template builder provides the `converter` method.

```
ViewTemplate ITEM_DETAILS = ViewTemplateBuilderProducer
    .object(CatalogItem.class)
        .value("id")
        .value("description")
        .value("price")
            .converter(MoneyConverter.class)
        .end()
    .build()





### Date Type Converter

### Calendar Type Converter

### Property-Extracting Value Type Converter