# Change Stream

## What is it
MongoDB has the ability to watch the database and send events on change.

## Installing

when you add MongoOptions to your DI just add this line to the registration, after your configuration Build()

```csharp
.AddMongoWatch();
```

## Implications

I have tried to keep this as performant as possible, it will only connect once for every database you use or your config files, so under most circumstances there is only one connection, if you so choose to assign more databases be aware that performance will start to take a hit the more databases you use.