# Why NoSQL

And how can we do better.  Another thought experiment.

## Definition

### NoSQL
http://en.wikipedia.org/wiki/NoSQL

>  a mechanism for storage and retrieval of data that is modeled in means other than the tabular relations used in relational databases. Motivations for this approach include:
* simplicity of design
* horizontal scaling
* finer control over availability. 
The data structures used by NoSQL databases (e.g. key-value, graph, or document) differ from those used in relational databases, making some operations faster in NoSQL and others faster in relational databases. The particular suitability of a given NoSQL database depends on the problem it must solve.

### CAP theorem
http://en.wikipedia.org/wiki/CAP_theorem

> it is impossible for a distributed computer system to simultaneously provide all three of the following guarantees:[1][2][3]
* Consistency (all nodes see the same data at the same time)
* Availability (a guarantee that every request receives a response about whether it succeeded or failed)
* Partition tolerance (the system continues to operate despite arbitrary message loss or failure of part of the system)

## Analysis
Relational is rigid
- fixed schemas
- joins between tables which created dependencies

NoSQL can be fragile:
- schemas guarantee consistency

NoSQL allows different tradeoffs than traditional RDMS (thought some actually add NoSQL features)

The things that We Swans are most interested in:

* Easy, automated setup
* Designed for networking and partitioning
* The ability to store arbitrary data painlessly
* We might want to manage dependencies at the language level
* SQL is possibly the worst language in widespread use

## What Would Be Better

* Very lightweight
* Can handle structured and unstructured data
* Has a robust mechanism for specifying invariants
* In particular, immutability is a first-class property

### Premises
- Most data is read-only
- Consistency is only a problem when writing
- RDMS ensure consistency with write locks across multiple tables
- NoSQL assumes readers can live with stale data

### Proposal
- All values are assumed immutable by default
- However, names can proxy to the latest version
- We have "dynamic properties" where the names compute the value only the fly (and cache)
- Therefore, we always write to mutable names but read immutable values
- All names know their dependency chain
- All generated values track their versioned dependencies

### Example
```
; .Foo "Bar"
; .Fubar {"Hello " Foo}
; Fubar
# "Hello Bar"

; .Foo "Gar"
# Foo [.0 "Bar, .1 "Gar"]
; Foo
# "Gar"

; Fubar
# "Hello Gar"
# Fubar [.0 "Hello Bar, .1 "Hello Gar"]
```
The trick is doing this efficiently across non-trivial dependencies.

### Reactive Databases

What we ideally want is just a fast in-memory cache of valid web pages.

Which are generated in advance if we know we'll need them, but lazily if they are rare.

In the default case, we generate web pages whenever the data changes (since we assume that is rare compared to reads).

Call it a "Reactive Database". Does anyone build this?  Is there a good reason nobody does this?
This basically FRP (Functional Reactive Programming)

Everyone's doing reactive UIs.  Is anyone doing reactive models?

* http://news.dice.com/2013/12/06/why-reactive-programming-for-databases-is-awesome/
* http://blog.couchbase.com/why-you-should-care-about-reactive-database-access
* http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.42.4053
A Calculus for Reactive Databases (2000)

See also: Constraint Datbases http://citeseerx.ist.psu.edu/viewdoc/summary;jsessionid=A2E3D438A6F8AC4DC2EF71FBEE8F27B8?doi=10.1.1.47.4578

Side note: Why does everyone build algebras instead of products?!?!
(Answer: to get tenure)

### Requirements

- WORM drive (Write Once / Read Multiple, aka Append-Only)
- Dynamic properties
- SWAN semantics for dependency resolution
- RESTful CRUD API
- Rock-solid totally awesome version management as good as git
- Really cheap faulting / dirty pages

Is that it?!?

## Why this is a bad idea

### No formal schemas screw up migration

1. We never care about the underlying data. 
2. We only care about the exposed names.
3. Legacy systems can continue to read data using older names

### Keeping data around forever gets expensive and slow

1. We keep in memory what we know we need, on disk what we know we want, archive the rest via a uniform high-latency interface
2. It won't be that hard to implement Git-style riffing
3. We don't need to store service quantities if we have the primitives

### Automatic subscription can make for really long writes
Example: multiple players in an MMO

1. Mostly bad for checking non-dependency
2. Push validation onto the client (view layer)
3. Handle exception after the fact rather than pre-checking
4. Lazy recalculation (just dirty the affected values)

### This takes over most of the stack

1. The goal is world domination after all
2. The premise is that the existing layering is fundamentally evil and must be destroyed
