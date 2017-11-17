# The Page Cache

## Outline

One of the central components in Transport is the `PageCache`.
In essence, it is an infinite sequence of ordered pages of data,
stored on disk, and mapped into shared memory on demand via
the `mmap` system call (provided in Java by `FileChannel.map()`).

Each element within the `PageCache` is a fixed-size `Page`,
containing a header, and one or more _records_ of data.

A writer uses the `PageCache` API to allocate space for a 
_record_, writes data into the record's `ByteBuffer`, then
_commits_ the record once writing is complete.

If there is insufficient space in the current `Page` for the 
requested record size, then a new `Page` is allocated and 
used for the record.

The excerpt below shows the method used to write data to the current page:

```java
final WritableRecord record = pageCache.acquireRecordBuffer(24);
record.buffer().putLong(System.nanoTime());
record.buffer().putLong(userId);
record.buffer().putLong(operationId);
record.commit();
```

## Performance and thread-safety

### Lock-free by design

The `PageCache` and its underlying structures are 
lock-free. Normal intra-page operation is wait-free,
but a CAS loop is required when a writer detects that the
current page's space is exhausted.

In this scenario, it is possible for multiple writers to race 
to allocate the next page; the losing page(s) will need to wait
for the allocation of the new page to complete.

### Thread safety

Multiple threads can read and write to the `PageCache` concurrently.

A reader can detect whether a record is complete, or still in progress.
Readers use this mechanism to ensure that each record is viewed only once,
and only when the writer has completed writing data to memory.

### In-memory operation

Each `Page` is a chunk of memory mapped into the process address space.
Access times are typically very fast, but can occasionally suffer high
(10s of milliseconds) latencies if the loaded memory is _cold_ 
(i.e. it has not been accessed before).

Transport is able to _preload_ pages into memory ahead of any writers,
so that access latencies are experienced on the preloader thread,
rather than application threads.

Once a `Page` is no longer required (e.g. both readers and writers have moved
on to a subsequent `Page`), it is forcibly _unmapped_, instructing the 
operating system that the memory can be flushed to disk.

The _preload_ and _unmap_ functions help to keep system memory usage
roughly constant, while reducing harmful access latencies on 
important application threads.

## Uses of the PageCache

In the Transport framework, the `PageCache` is primarily used as a 
fast inter-process communication channel, with the added benefit of
being persisted to disk (asynchronously). This means that even in the event
of a process crash, data that has been committed to memory will be 
flushed to disk by the operating system.

The `PageCache` IPC is the primary method of communication between
instances of Transport _services_, single-threaded microservices
with built-in message send and receive.

Read more about these in [Services](https://github.com/aitusoftware/transport/wiki/Services).
