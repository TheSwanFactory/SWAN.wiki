Some notes on how SWAN might leverage [Ethereum](https://medium.com/@ethereumproject/ethereum-a-social-operating-system-4790bf5f7743).

Ethereum is a decentralized, singleton state-machine with first-order support for:

* Identity
* Cost

Every Ethereum VM and function call tracks these items, allowing trustless transaction. Because everything has a cost, and therefore someone paying for it with real [if volatile] money, it is very difficult to game the system.

The EVM is a stack-based architecture with a persistent key-value store.

[ETHEREUM: A SECURE DECENTRALISED GENERALISED TRANSACTION LEDGER](http://gavwood.com/Paper.pdf)

It is also the first byte code  I've seen that explicitly tracks the cost (not just time) associated with each operation. Every invocation must specify its "gas" limit for executing code, after which the operation fails with an exception (though the gas is still consumed).

In addition to the usual math, stack, and memory operations you would expect, EVM includes operations for:

* Managing gas and account balances
* SHA3 and other hash-related operations
* Extracting callee information
* Logging

There are also explicit operations for creating and invoking accounts (which are similar to contracts, being just a particular kind of execution context).


