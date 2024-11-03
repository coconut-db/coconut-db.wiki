# CoconutDB

## Proposal Concepts

CoconutDB is distributed Key Value pair In-Memory DataBase (Optional strong consultancy).

### Block-Shards Or Bucket

Data **CoconutDB** this DataBase divided into many Block Shards to create performance and minimize the syc lock pauses.

Block Shards are contains, keys with same **CRC16** hash.

| Block Shard of 0X0001                     |
|-------------------------------------------|
| Key: Jay-01 Which CRC-16(Jay-01) = 0X0001 |
| Key: Jay-02 Which CRC-16(Jay-02) = 0X0001 |
| Key: Jay-03 Which CRC-16(Jay-03) = 0X0001 |
| Key: Jay-04 Which CRC-16(Jay-04) = 0X0001 |
| Key: Jay-05 Which CRC-16(Jay-05) = 0X0001 |

Commands are send and stored as an instruction with respect of client location and nanosecond timestamp.

| hash key | Parent Key (string) | Sub Key (string) | Value (byte) | Creator (string) | Atomic Nano-Second (number) | Quorum (bool) |
|----------|---------------------|------------------|--------------|------------------|-----------------------------|---------------|
| 0x1EA0   | jay                 | name             | Jay          | Client_1         | ............123             | true          |
| 0x1EA0   | jay                 | last_name        | Ehsaniara    | Client_1         | ............123             | true          |
| 0x1EA0   | jay                 | job              | Engineer     | Client_1         | ............123             | true          |
| 0x1EA0   | jay                 | address          | [0x47C3]()   | Client_3         | ............125             | true          |
| 0x47C3   | jay::address        | city             | Los Angeles  | Client_3         | ............125             | true          |
| 0x47C3   | jay::address        | state            | CA           | Client_3         | ............125             | true          |

once the instruction received it get sent to other replicas and flushed from instruction table to storage table (
in-memory) and once it got quorum, it will be removed from instruction table.

Commands are: _SET_, _GET_, _DEL_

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
SET jay::name=Jay , jay::last_name=Ehsaniara , jay::job=Engineer

SET jay::address::city=Los Angeles
SET jay::address::state=CA

SET jay::job=Developer
SET jay::job=Manager
SET jay::job=Coder
SET jay::job=Engineer
````

Data stored as instructions:

| hash key | Parent Key (string) | Sub Key (string) | Value (byte) | creator  | Atomic Nano-Second (number) | Modify Operation [SET,DEL] |
|----------|---------------------|------------------|--------------|----------|-----------------------------|----------------------------|
| 0x1EA0   | jay                 | name             | Jay          | Client_1 | ............123             | SET                        |
| 0x1EA0   | jay                 | last_name        | Ehsaniara    | Client_1 | ............123             | SET                        |
| 0x1EA0   | jay                 | job              | Engineer     | Client_1 | ............123             | SET                        |
| 0x1EA0   | jay                 | address          | [0x47C3]()   | Client_1 | ............125             | SET                        |
| 0x47C3   | jay::address        | city             | Los Angeles  | Client_1 | ............125             | SET                        |
| 0x47C3   | jay::address        | state            | CA           | Client_1 | ............125             | SET                        |
| 0x1EA0   | jay                 | job              | Developer    | Client_2 | ............126             | SET                        |
| 0x1EA0   | jay                 | job              | Manager      | Client_3 | ............127             | SET                        |
| 0x1EA0   | jay                 | job              | Coder        | Client_2 | ............128             | SET                        |
| 0x1EA0   | jay                 | job              | Engineer     | Client_1 | ............129             | SET                        |

Then Client runs the following CLI command:

````text
GET jay
````

DB returns the latest attributes for given key sorted by arrival:

| Key (string) | Sub Key (string) | Value (byte) |
|--------------|------------------|--------------|
| jay          | name             | Jay          |
| jay          | last_name        | Ehsaniara    |
| jay          | job              | Engineer     |
| jay::address | city             | Los Angeles  |
| jay::address | state            | CA           |

````text
GET jay::address
````

DB returns the latest attributes for given key sorted by arrival:

| Key (string) | Sub Key (string) | Value (byte) |
|--------------|------------------|--------------|
| jay::address | city             | Los Angeles  |
| jay::address | state            | CA           |

### OS Level Memory Blocking

technics to use for block-Shards:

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
