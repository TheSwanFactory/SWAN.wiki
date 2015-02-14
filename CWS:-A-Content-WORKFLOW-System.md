CWS is the world's first universal Content Workflow System. The ultimate goal is to provide a comprehensive web solution that is easier to use out-of-the-box than Wordpress, yet more developer-friendly than Ruby on Rails.

# SWAN
CWS is built on top of SWAN, a lightweight DSL designed for seamlessly abstracting and composing the full range of web technologies, including:
- HTTP
- HTML
- CSS
- JavaScript
- DNS
- Authentication
- Persistence

SWAN is:
* Built on top of Node.JS, allowing components to easily  move between the client and the server.
* Simple enough for non-programmers to learn in a week, yet scalable enough than experts should never need to drop down into JavaScript. 
* Designed around dependency management (effect). This allows hyper-intelligent caching that eliminates the need for reverse proxies, static site generation, and version control systems.

# NoSQL

CWS grew out of a project at The Swan Factory called **AWANA**: *Abstracting Wordpress Atop Node APIs* -- later changed to 'NoSQL APIs'. Using a NoSQL database makes it easy to store arbitrary metadata with every document object, which is traditionally the main barrier to extending a system like Wordpress.

Traditionally, the lack of referential integrity and formal schemas in NoSQL makes it difficult to use as the system of record for production environments.  CWS solves this problem by using a typed, versioned runtime, which mediates all data access to what are mostly immutable objects.  Every object tracks its dependencies in both directions, making it easy to recover from single points of failure. That way, most reads simply grab the latest cached document, but edits and writes always traverse the dependency graph to ensure either consistency or smart merging a la git.

# Philosophy

CWS is explicitly designed to directly tackle the "two hardest problems" in Programming:

* cache coherency (via explicit dependency tracking)
* naming things (via ubiquitous scope and write-time binding)
* off-by-one errors (via implicit parallelism for iteration)

