# Metadata #
Metadata is very useful for multi tenant applications, but for MongoOptions it does take small amount of setup to work correctly, then everything is fluent and works perfectly with intellisense.

## Setup ##
In the same place you define your [MongoOption] you also can define your metadata, you can use a record, or class, and it only needs to implement `IMetadataOptions` interface

``` csharp
public record FeatureMetadata(string owner, bool isPublic) : IMetadataOptions;
```
That is all there is to it, other one more minor think, you need to Annotate your `MongoOption` class with a new Annotation, `OptionsMetadata`.

``` csharp
[MongoOption]
[OptionsMetadata(MetadataRecord = typeof(FeatureMetadata))]
public partial class Feature()
{
}
```

## Usage ##
Accessing the Configuration Keys of a Config/Data Object can be filtered by Metadata

``` csharp
var profileIds = await manager.GetKeysAsyncFeature(f => f // <--- notice the name of the method, it is GetKeysAsync<name of mongo object>()
    .isPublic.Eq(false).owner.Eq(currentUser.UserId)
);
```
It currently uses a subset of filters that look and act like Normal MongoDB filters, Eq, Or, Lt, Gt, more will be added with time and if there is a need for them.

The main `manager.UpdateConfigAsync` method on `IConfigManager` has an overload that handles records or class as long as they have the required `IMetadataOptions` interface.

``` csharp
await manager.UpdateConfigAsync("some key", profile, new FeatureMetadata(userId, false));
```

## How it works ##
When you create the record, source generation builds the foundation of the class, which is mapped to reflect the properties of your record or class, this gives you intellisense and a very strongly typed environment so no more magic names in a Dictionary<string, object>. This also adds a layer or security that you can't accidently modify other properties on the Object used by MongoOptions to hold your document.