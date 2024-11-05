# CoconutDB

## System Architecture and Concepts

CoconutDB is a distributed Key-Value pair In-Memory Data Store (Optional strong consultancy).

### Block-Shards Or Bucket

Data in **CoconutDB** Data Set, divided into many Block Shards to create performance and minimize the sync lock pauses.

Block Shards contains keys with the same **CRC16** hash.

| Block Shard of 0X0001                         |
|-----------------------------------------------|
| Key: `A-01 let's say CRC-16(A-01)` = `0X0001` |
| Key: `A-02 let's say CRC-16(A-02)` = `0X0001` |
| Key: `A-03 let's say CRC-16(A-03)` = `0X0001` |
| Key: `A-04 let's say CRC-16(A-04)` = `0X0001` |
| Key: `A-05 let's say CRC-16(A-05)` = `0X0001` |

Commands are send and stored as an instruction with respect of client location and create timestamp in nanosecond.

| hash key | Parent Key (string) | Sub Key (string) | Value (byte) | Creator (string) | Atomic Nano-Second (number) | Quorum (bool) |
|----------|---------------------|------------------|--------------|------------------|-----------------------------|---------------|
| 0x1EA0   | A                   | name             | Jay          | Client_1         | ............123             | true          |
| 0x1EA0   | A                   | last_name        | Ehsaniara    | Client_1         | ............123             | true          |
| 0x1EA0   | A                   | job              | Engineer     | Client_1         | ............123             | true          |
| 0x1EA0   | A                   | address          | `0x47C3`     | Client_3         | ............125             | true          |
| `0x47C3` | A::address          | city             | Los Angeles  | Client_3         | ............125             | true          |
| `0x47C3` | A::address          | state            | CA           | Client_3         | ............125             | true          |

once the instruction received it get sent to other replicas and flushed from instruction table to storage table (
in-memory) and once it got quorum, it will be removed from instruction table.

Commands (Instruction) are: _[SET]()_, _[GET]()_, _[DEL]()_

### Block-Shards Sync Replicas

1- Instruction received by client ie: `SET A=200` .
2- DB broadcasts the instructions to all replicas along with server's timestamp in nanosecond, through gRPC stream.
3- Re-Order the non-quorum record.

#### Shard Sync Lock

### Block-Shards Meta Space

Each **Block-Shard** has its own dictionary to use as look-up for Metadata. It is a Look-up key-value storage to store
Metadata related to records.

### Object Type

Supported data structures:

* Hash Table
* Sorted Table

### Data Structure

Client runs the following CLI commands:

````text
SET A::name=Jay , A::last_name=Ehsaniara , A::job=Engineer

SET A::address::city=Los Angeles
SET A::address::state=CA

SET A::job=Developer
SET A::job=Manager
SET A::job=Coder
SET A::job=Engineer
````

Data stored as instructions:

| hash key | Parent Key (string) | Sub Key (string) | Value (Node) | creator (Node)    | created timestamp (Node) | Modify Operation [SET,DEL] |
|----------|---------------------|------------------|--------------|-------------------|--------------------------|----------------------------|
| 0x1EA0   | A                   | name             | [Jay         | Host A / Client_1 | ............123 ]        | SET                        |
| 0x1EA0   | A                   | last_name        | [Ehsaniara   | Host A / Client_1 | ............123 ]        | SET                        |
| 0x1EA0   | A                   | job              | [Engineer    | Host A / Client_1 | ............123 ]        | SET                        |
| 0x1EA0   | A                   | address          | [[0x47C3]()  | Host A / Client_1 | ............125 ]        | SET                        |
| 0x47C3   | A::address          | city             | [Los Angeles | Host A / Client_1 | ............125 ]        | SET                        |
| 0x47C3   | A::address          | state            | [CA          | Host A / Client_1 | ............125 ]        | SET                        |
| 0x1EA0   | A                   | job              | [Developer   | Host B / Client_2 | ............126 ]        | SET                        |
| 0x1EA0   | A                   | job              | [Manager     | Host C / Client_3 | ............127 ]        | SET                        |
| 0x1EA0   | A                   | job              | [Coder       | Host B / Client_2 | ............128 ]        | SET                        |
| 0x1EA0   | A                   | job              | [Engineer    | Host A / Client_1 | ............129 ]        | SET                        |

Then Client runs the following CLI command:

````text
GET A
````

DB returns the latest attributes for given key sorted by arrival:

| Key (string) | Sub Key (string) | Value (Node) |
|--------------|------------------|--------------|
| A            | name             | Jay          |
| A            | last_name        | Ehsaniara    |
| A            | job              | Engineer     |
| A::address   | city             | Los Angeles  |
| A::address   | state            | CA           |

````text
GET A::address
````

DB returns the latest attributes for given key sorted by arrival:

| Key (string) | Sub Key (string) | Value (Node) |
|--------------|------------------|--------------|
| A::address   | city             | Los Angeles  |
| A::address   | state            | CA           |

#### Nods

Nodes are map of list which list is sorted by nanosecond timestamp

#### Memory Advice `madvise`

The madvise system call allows you to provide the OS with hints about memory usage, which can optimize how memory is
handled. For instance, `MADV_SEQUENTIAL` can inform the OS that memory will be accessed sequentially, potentially
improving read performance.

```go
// Size of memory to allocate
const size = 1024 * 1024

// Allocate and mmap memory
addr, err := unix.Mmap(-1, 0, size, unix.PROT_READ|unix.PROT_WRITE, unix.MAP_PRIVATE|unix.MAP_ANON)
if err != nil {
log.Fatalf("mmap failed: %v", err)
}

// Use madvise to give memory usage hints
if err := unix.Madvise(addr, unix.MADV_SEQUENTIAL); err != nil {
log.Fatalf("madvise failed: %v", err)
}

// Use the memory...

// Unmap memory when done
if err := unix.Munmap(addr); err != nil {
log.Fatalf("munmap failed: %v", err)
}
```

#### Locking Pages in Memory `mlock` and `munlock`

The `mlock` function locks specific pages in memory, preventing them from being swapped to disk. This can be important
for applications requiring low-latency access to data.

```go
// Size of memory to allocate
const size = 1024 * 1024

// Allocate a slice of bytes
mem := make([]byte, size)

// Lock the memory to prevent it from being swapped out
if err := unix.Mlock(mem); err != nil {
log.Fatalf("mlock failed: %v", err)
}

// Use the memory...

// Unlock the memory after use
if err := unix.Munlock(mem); err != nil {
log.Fatalf("munlock failed: %v", err)
}
```

### Hot and Cold Storage

### Commit and Flush

### Replication

### Leader Election

### Quorum (100% Consensus)

### Voting and Timeout

## CLI

### Create Cluster

#### Create custom Image on your AWS

#### Prevision through AWS On-Demand instances
