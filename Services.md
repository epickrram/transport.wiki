# Overview

## Garbage-free, zero-copy messaging

Transport services are event-driven single-threaded components.

To create a service, supply implementations of one or more 
[topics](https://github.com/aitusoftware/transport/wiki/SchemaDefinition#topics)
to the `ServiceFactory`. These implementations will receive messages written
to the service's inbound [page cache](https://github.com/aitusoftware/transport/wiki/PageCache).

Non-primitive method arguments are zero-copy flyweights referencing data in the page-cache.
Due to this optimisation, service implementations are not able to keep references to arguments 
outside of the scope of a method invocation.

The excerpt below shows *incorrect* usage of method parameters:

```java
final Set<CharSequence> responseSet = new HashSet<>();
final Map<Long, OrderDetails> orderMap = new HashMap<>();

void sendData(final long id, final OrderDetails orderDetails,
              final ExecutionReport executionReport, 
              final CharSequence venueResponse,
              final long timestamp) {
    // don't do this, the CharSequence will be reused on the next invocation
    responseSet.add(venueResponse);
    
    // don't do this, the OrderDetails object will be reused on the next invocation
    orderMap.put(orderDetails.getId(), orderDetails);
}
```

### CharSequence parameters

If it is necessary to hold on to the value of a CharSequence parameter, either use the `@HeapCopy`
annotation:

```java
@Topic
public interface CompositeTopic
{
    void sendData(final long id, final OrderDetails orderDetails,
                  final ExecutionReport executionReport, 
                  // the @HeapCopy annotation creates a new instance per invocation
                  @HeapCopy
                  final CharSequence venueResponse,
                  final long timestamp);
...
```

or copy the value to the heap using the `toString()` method:

```java
final Set<String> responseSet = new HashSet<>();

void sendData(final long id, final OrderDetails orderDetails,
              final ExecutionReport executionReport, 
              final CharSequence venueResponse,
              final long timestamp) {
    // copy the value to the heap using `toString()`
    responseSet.add(venueResponse.toString());
```

### Message parameters

For [message](https://github.com/aitusoftware/transport/wiki/SchemaDefinition#messages) parameters,
add the `Copyable` interface to the message definition:

```java
@Message
public interface OrderDetails extends Copyable<OrderDetails>
```

now the `heapCopy()` method can be called to copy the value onto the Java heap:

```java
final Map<Long, OrderDetails> orderMap = new HashMap<>();

void sendData(final long id, final OrderDetails orderDetails,
              final ExecutionReport executionReport, 
              final CharSequence venueResponse,
              final long timestamp) {
    final OrderDetails allocatedCopy = orderDetails.heapCopy();
    orderMap.put(orderDetails.getId(), allocatedCopy);
}
```