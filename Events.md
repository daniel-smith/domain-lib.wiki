Events are at the heart of any event sourced aggregate. Domain-lib provides mechanisms to:
* Configure events to be applied to the state of an aggregate
* Serialize events to a wire format
* Persist serialized events to a suitable event store
* Load persisted events and deserialize to the appropriate runtime type.

### Defining an event

An event can be any object. Domain-lib does not provide any base class that you must derive from or any interface that you must implement.
The minimal criteria for an object to be used as an event are:
1. It must be able to be serialized/deserialized through an appropriate mechanism
1. It must be able to be named. That is, associated with a string-based key that is used to map the runtime event type to the serialized data.

If your application needs a specific interface for your events, domain-lib will happily work with that too.

#### Supplying a name for an event

There are multiple ways to provide a name for an event. In order of precedence, they are:
1. Decorating the event class with an `EventNameAttribute` that provides the name string.
1. Adding a public constant field called _EventName_.
1. If neither of these options are used, the class name will be used as the event name.

We do not recommend option 3. This option leaves the code easily susceptible to breaking if classes get renamed and no longer match the names of serialized events.
You may wish to to rename events that have been named via the attribute or constant, but it is a much more deliberate action. Note that if you do rename events in your application, you will need to also rename them in your event store so that they can be deserialized without error.

If both the attribute and a constant are used, the event name is based on the name in the attribute.

### Event serialization

The basic interface that a serialized event must conform to is detailed below

```
public interface IEventPersistenceData
{
    Guid EventId { get; }
    string EventName { get; }
    bool IsJsonBytes { get; }
    byte[] EventData { get; }
    byte[] EventMetadata { get; }
}
```

The `EventId` property is a unique identifier for that particular event.
The `EventName` property is the name as defined by one of the methods above.
The `EventData` and `EventMetadata` properties are byte arrays containing the serialized body of the event and, optionally, any additional metadata about the event. The `IsJsonBytes` tells us whether or not the byte arrays contain encoded JSON text.

The `IEventPersistenceData` interface is used by the `IEventSerializer` interface, which is shown fully below.

```
public interface IEventSerializer
{
    IEventPersistenceData GetPersistenceData(object @event);
    TEvent DeserializeEvent<TEvent>(byte[] eventData, string eventName);
    void RegisterEventTypeMappings(IEventNameMap eventNameMap);
}
```

The serializer must be able to convert an event object into something that implements `IEventPersistenceData`
It must also be able to deserialize the data into a typed event object. Only the `EventData` byte array and the `EventName` string are needed to deserialize the event data, so these are passed to the deserializer directly instead of constructing an object that implements `IEventPersistenceData` on the deserialization step.

The EventName is needed to be able to determine the appropriate runtime type into which to deserialize the data. Note that the `TEvent` type argument that you specify when deserializing does not need to be a concrete type. It can be a common interface that all of your events implement, or just an `object`.

To deserialize events, the serializer need to be aware of the mappings from event name to the runtime type so that it can use the EventName appropriately. You can register mappings with the serializer by calling the `RegisterEventTypeMappings` method.

#### JSON serialization

We provide a JSON event serializer as part of the domain-lib library that implements the `IEventSerializer` interface.
This serializer creates instances of `JsonEventPersistenceData`, which is a concrete type that implements `IEventPersistenceData`

Internally, this serializer uses [System.Text.Json](https://docs.microsoft.com/en-us/dotnet/api/system.text.json?view=netcore-3.1) to serialize and deserialize events.

Note, in .NET Core 3.1, System.Text.Json has a limitation that means it can only deserialize to objects with a default constructor.
If you wish to deserialize to objects without a default constructor, e.g. if your events are immutable objects, then you have two options:
1. Upgrade your client to .NET 5.0 or above as the issue is fixed there. See: https://github.com/dotnet/runtime/issues/29895
1. Create custom converters for your events. These can be registered with domain-lib's `JsonEventSerializer` by calling the `RegisterConverter` method.

### Persisting events

Events are persisted to a storage mechanism via a repository that implements `IEventsRepository`.
This interface is defined below:

```
public interface IEventsRepository
{
    Task<long> SaveEventsAsync<TEvent>(string streamName, long expectedStreamVersion, IEnumerable<TEvent> events);
    Task<IEnumerable<TEvent>> LoadEventsAsync<TEvent>(string streamName);
}
```

#### Saving events
When persisting events via the `SaveEventsAsync` method, we expect them to be stored in a stream. The configuration of streams is specific to individual implementations but the repository expects something to be provided. Similarly, it expects an expected stream version. This is for optimistic concurrency reasons and allows the underlying event store to reject an append if another client has written some events and moved the version of the stream forward. This value may or may not be used depending on the underlying event store, but it is in the domain-lib API so that the event store can use it if needed. If you don't need or want to use any optimistic concurrency provided by the underlying event store, pass `StreamVersion.Any` into the parameter.

The last parameter is the events that you wish to append to the stream. Typically, an implementation of an `IEventsRepository` will use an implementation of `IEventSerializer` to convert the event objects to persistable form, which it then appends to an event stream.

#### Loading events
The single parameter on the `LoadEventsAsync` method is a stream name. A repository loads all events for that stream, and typically uses the serializer to deserialize them into the appropriate runtime type specified in the serializer's event name to type map. The type parameter on this method allows the user to specify a common base type for the loaded events.
If there is no common base type in your application, use `object` to prevent any exceptions.

If the serializer cannot cast the deserialized event into the type specified by the type parameter, an `InvalidEventTypeException` is thrown.

#### EventStoreDB

We provide a repository for persisting events to [EventStoreDB](https://eventstore.com/), called `EventStoreEventsRepository`.
When constructing this repository, it takes a connection to EventStoreDB and a serializer implementing `IEventSerializer`.
It uses the serializer as detailed above to load and save events to the underlying event store.

#### Event metadata.
Not implemented yet.