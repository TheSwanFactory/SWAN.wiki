The ideal system for web development would:
- be completely modular in terms of being able to reuse, swap, and update at will
- feel monolithic in terms of presenting a simple, coherent interface to do everything

Our model is the UNIX shell
"Small pieces loosely joined" -- at its best, everything just snaps together.
Modules feel like they were all designed by the same creator.

# Themes

## Modular
* Extensible
* Evolvable
* Updates and packaging
* Encapsulation: Who has access to what

## Consistent / Uniform
* Methods and variables
* Interfaces and idioms
* Server vs. Client code
* Code / HTML / CSS / JavaScript

## Dynamic
* Flexible
* Inspectable / debuggable
* Responsive / Reactive

## Performant
* Static generation
* Low-latency
* Scalability
* Asynchronous execution
* Parallelism
* Easy way to collapse indirection

## Comprehensive
* Protocols
* Persistence
* Configuration
* Scaffolding (?)
* Documentation

## Accessible
* Trivial apps (PHP)
* Visual creation (Visual Basic, DreamWeaver)
* Portability
* Batteries included
* Infrastructure (Meteor, Heroku)

## Welcoming
* Community Culture
* Policies for Becoming a Contributor (cf. The Hammer Stack?)
* Size and Helpfulness
* Granularity of Authority
* Explicitness of Decision Making (cf. ZeroMQ http://rfc.zeromq.org/spec:16)

# Requirements

1. The key tension is between modularity and coherency
2. If we could solve (1) in a really fine-grained yet high-performance way, everything else is straightforward
3. This would enable low barriers to entry (innovation) with high barriers to exit (defect)
4. This requires a scalable mechanism for modularization all the way up and down
5. Requires uniform naming and strict access controls to ensure coherency
6. For performance, use link-time binding of names (vs. compile-time or run-time)
7. Requires rich metadata (annotations?) about who uses what, when and how
8. For maximal performance, need easy way to support multiple back-ends (asm.js, real ASM, etc.)

# Proposal

The central concepts we must tackle head on are:

* Naming and Interfaces
* Access Control
* Composition of Modules
* Interface Annotation

To enable us to focus on these semantics, we use a very lightweight syntax known as SWAN:

1. *Scoped* names
2. Self-contained *Worlds* 
3. *Abstraction* mechanisms
4. *Notation* describing effect

At this point, this is all just unsubstantiated dreaming. The goal is to actually implement this in time for the Onward! programming conference in October, 2015.

See also: http://www.quora.com/I-recently-noticed-that-some-companies-developers-migrated-or-adopted-Go-language-over-Node-js-Why-is-that