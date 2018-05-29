As of 2018 there are there are at least three main APIs to create node.js bindings.
* Node Native
* Native Abstractions for Node (nan.h)
* N-API

### Node Native
`node.h`
Provides an interface to the V8 node engine directly.

###### Pros
* Low level constructs will allow us to achieve any unusual flow we may need
###### Cons
* V8 Specific

### Native Abstractions for Node
`nan.h`
Provides a thin wrapper on top of node native to protect the client from breaking changes in V8 (node native)

###### Pros
* Shields our client from V8 changes
* Easier interface / development
###### Cons
* The wrapper limits our access to some core constructs (eg. no direct access to libuv, async via Workers) which may be needed
* V8 Specific

### N-API
`node_api.h`
The ABI Stable Node API project (N-API) is a new ~~experimental~~ [stable](https://github.com/nodejs/node/pull/19262) binary compatible node __C API__ that abstracts the underlying node VM (eg. V8 or ChakraCore).
> The goal of this project is to provide a stable Node API for native module developers. N-API aims to provide ABI compatibility guarantees across different Node versions and also across different Node VMs - allowing N-API enabled native modules to just work across different versions and flavors of Node.js without recompilations.

###### Pros
* API/ABI node compatibility
* Advocated/invested in by Node
* Direct access to core constructs (eg. libuv)
###### Cons
* As a new interface (although stable now) we might face some unmet issues.


### Node-Addon-API
`napi.h`
Node-Addon-API is a thin C++ wrapper on top of `node_api.h` that makes the interface easier to work with (similar to NaN).

###### Pros
* Easier interface / development
###### Cons
* The wrapper limits our access to some core constructs (eg. no direct access to libuv, async via Workers) which may be needed