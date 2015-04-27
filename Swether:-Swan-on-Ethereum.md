Some notes on how SWAN might leverage [Ethereum](https://medium.com/@ethereumproject/ethereum-a-social-operating-system-4790bf5f7743).

= Overview
Ethereum is a decentralized, singleton state-machine with first-order support for:

* Identity
* Cost
* Cryptographic Security

Every Ethereum VM and function call tracks these items, allowing trustless transaction. Because everything has a cost, and therefore someone paying for it with real [if volatile] money, it is very difficult to game the system.

= Operations

The EVM is a stack-based architecture with a persistent key-value store.

[ETHEREUM: A SECURE DECENTRALISED GENERALISED TRANSACTION LEDGER](http://gavwood.com/Paper.pdf)

It is also the first byte code  I've seen that explicitly tracks the cost (not just time) associated with each operation. Every invocation must specify its "gas" limit for executing code, after which the operation fails with an exception (though the gas is still consumed).

In addition to the usual math, stack, and memory operations you would expect, EVM includes operations for:

* Managing gas and account balances
* SHA3 and other hash-related operations
* Extracting callee information
* Logging

There are also explicit operations for creating and invoking accounts (which are similar to contracts, being just a particular kind of execution context).

= Usage

There are currently a range of languages for using the EVM. The simplest is the Lisp-like LLL, which serves as an intermediate representation for high-level languages inspired by C, Python, and JavaScript. The latter is the most popular, as the default use case at the moment is a web page calling EVM via JS APIs.

Because every contract must be run on all (or at least most) of the nodes in the network, executing such code is extremely expensive, and reserved for essential high-trust operations like payments. Instead, developers need to write a traditional application in their usual language, and specify the contracts in an EVM-specific dialect.

Thus, there appears to be room for a new general-purpose language that readily compiles to EVM byte code, but would also run efficiently on asm.js.  This would allow both aspects of the system to be coded in the same metaphor, and perhaps help with debugging and performance tuning.  I also like the idea of a language that treated identity, cost, and security as first-order concepts, while still mapping cleanly onto some sort of assembly.

= Thoughts on Assembly

== Why Assembly Sucks

1. Imperative statements vs. Composable Functions
2. No abstraction
3. Hardware-dependent
4. No stable ABI

== Why Assembly Rocks

1. Avoids ABI overhead for chaining functions together 
2. Transparent Performance Characteristics
3. Can take full advantage of hardware  
