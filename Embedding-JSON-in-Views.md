This section describes how to use the [Java JSON-P](https://javadoc.io/doc/javax.json/javax.json-api/latest/overview-summary.html) types to directly embed JSON in your views. The JSON-P types `JsonObject` and `JsonArray` are convenient mechanism to represent structures consisting of map-like _objects_ and _arrays_ whose elements are strings, numbers, booleans, nulls, as well as nested objects and arrays.

Prospecto's mechanisms for embedded JSON includes support in all of the provided `ViewWriter` and `ViewReader` implementations. For example,  when writing (or reading) views using XML, the underlying view writer and view reader implementations will translate embedded JSON into the equivalent XML representations for you.

There are two mechanisms you can use for embedding JSON in your views.

1. [Using `JsonObject` or `JsonArray` as a model property type](#using-jsonObject-or-jsonarray-as-a-model-property-type)
2. [Using `splice` with the `JsonSpliceHandler`](#using-splice-with-the-jsonsplicehandler)

## Using `JsonObject` or `JsonArray` as a Model Property Type

## Using `splice` with the `JsonSpliceHandler`