## Introduction
In April 2018 I was accepted as part of the [Google Summer of Code](https://summerofcode.withgoogle.com) program to work with libvirt on generating nodejs bindings for the C libvirt API based on libvirt's exported API XML (see [here](https://wiki.libvirt.org/page/Google_Summer_of_Code_Ideas#libvirt_bindings_for_node.js) and [here](https://summerofcode.withgoogle.com/projects/#6256462590902272) for more details).

With Martin Kletzander and Erik Skultety as my mentors, I've worked over the following three months on [this repository](https://github.com/RamyElkest/libvirt-node) aiming for our goal.

## Weekly updates
Weekly updates (including what was done and links to PRs) can be found [here](https://github.com/RamyElkest/libvirt-node/wiki/GSoC-18-Weekly-Updates). (thanks to a suggestion by mentors).

I've included it here for convenience

> ### Week 1 (May 14)
> * Created [a trello board](https://trello.com/b/QmWiRtZ5/libvirt-node)
> * Started playing around/looking into [NaN](https://github.com/nodejs/nan) vs [N-API](https://github.com/nodejs/abi-stable-node)
> 
> ***
> 
> ### Week 2 (May 21)
> * Deeper look into:
>   * [node_api](https://github.com/nodejs/node/blob/master/src/node_api.h) (C lib) vs [node-addon-api](https://github.com/nodejs/node-addon-api) (C++ lib)
>   * [libvirt-python's](https://github.com/libvirt/libvirt-python) client API
>   * [node-libvirt's](https://github.com/hooklift/node-libvirt) client API
> * [94e6131](https://github.com/RamyElkest/libvirt-node/commit/94e61312ebf3897136858c8e6cc3edc5843c127a): Added manual bindings for `virConnect`, `virDomainLookupByName`, `virDomainGetID` following libvirt-python's API style
> 
> ***
> 
> ### Week 3 (May 28)
> * Defined [an initial list proposal](https://github.com/RamyElkest/libvirt-node/issues/4) of the minimal manual bindings needed before starting with the generator.
>   * Covers the creation of each libvirt "class" (apart from secret, stream, and event)
>   * Attempts to cover **some** non uniform cases
> * Updated pull request for our [initial manual bindings](https://github.com/RamyElkest/libvirt-node/pull/1), getting us slightly closer to the target template.
> * Created [proof of concept](https://github.com/RamyElkest/libvirt-node/pull/2) for defining the js interface using the napi API
> * [Design Decisions: NodeJS Binding API](https://github.com/RamyElkest/libvirt-node/wiki/Design-Decisions:-NodeJS-Binding-API) writeup
> 
> ***
> 
> ### Week 4 (June 4)
> * Created a [PR](https://github.com/RamyElkest/libvirt-node/pull/5) to create generation infrastructure, this includes
>   * A generator script that (for now) just outputs the previous manual code to files
>   * A bunch of npm scripts to:
>     * check libvirt version / api xmls / etc.
>     * run the generate script
>     * install and test
>   * a makefile to wrap the npm scripts
> * Created [proof of concept](https://github.com/RamyElkest/libvirt-node/pull/6) for defining js interface using node-addon-api (wrapping c++ objects).
  > * My main aim was to highlight that we can arrive to something like [this](https://github.com/hooklift/node-libvirt/blob/master/src/domain.cc#L432) where with a bit of framework forwarding calls is a(n easily generatable) one liner
>   * However I still stand by our decision to expose the API as a JS API. I think we're now in a good position to fill out the JS vs. C(++) API design decision
> * I tried to get in touch with the node-libvirt contributors in hope to schedule a few minutes to discuss any difficulties/hacks they had etc. however no response just yet.
> 
> ***
> 
> ### Week 5 (June 11)
> * Repository (branch) cleanup to move things along
>   * Merged [PR1 Initial_code](https://github.com/RamyElkest/libvirt-node/pull/1) into master
>   * Merged [PR5 generator](https://github.com/RamyElkest/libvirt-node/pull/5) into master after resolving conflicts
>   * Closed [PR2](https://github.com/RamyElkest/libvirt-node/pull/2) and [PR6](https://github.com/RamyElkest/libvirt-node/pull/6) proof of concepts
> * Created [travis CI](https://github.com/RamyElkest/libvirt-node/pull/7) to run on PRs
> * Opened PR for initial [Override and manual infrastructure](https://github.com/RamyElkest/libvirt-node/pull/8) to enable overridding generated functions (although we don't have the generated stubs yet)
> * Committed manual implementation of `virConnectClose` and partial `virConnectRegisterCloseCallback` (but still requires some work before PR)..
> * (Started work on API parser, but nothing useful yet)
> 
> ***
> 
> ### Week 6 (June 18)
> * Created [Parser/Generator rough prototype](https://github.com/RamyElkest/libvirt-node/pull/9/commits/2eff1646f04be27e6e7afc460da006c46349fbd0)
>   * We're able to generate virConnectOpen
>     * pending one small (expected) issue: generalising checking for error returned from libvirt (be it null pointer or eg. -1)
> * Created [partial virConnectRegisterCloseCallback implementation](https://github.com/RamyElkest/libvirt-node/commit/bd97011f61c300052972a07bcdef78ce247181b8) pending some clarification on usage.
> 
> ***
> 
> ### Week 7 (June 25)
> 
> * Refactoring generators
> * Following functions are now generated using the parser and a whitelist with [Generating most manual functions](https://github.com/RamyElkest/libvirt-node/pull/14)
>   * `virConnectOpen`
>   * `virConnectClose`
>   * `virDomainLookupByName`
>   * `virDomainGetID`
>   * `virDomainGetURI`
> 
> ***
> 
> ### Week 8 (July 2)
> 
> * This week brings an important milestone -- End to End generation (js + C header + C impl + napi export)
>   * Example highlighted using [`virDomainGetVcpusFlags`](https://github.com/RamyElkest/libvirt-node/pull/15/commits/14df7415b7eb688f7fc58aaf1b92a19b9718ab05)
> * [Adding e2e generation for primitive types](https://github.com/RamyElkest/libvirt-node/pull/15) adds support for generating wrappers and napi exports
> 
> ***
> 
> ### Week 9 (July 9)
> 
> * Following from last week's [Adding e2e generation for primitive types](https://github.com/RamyElkest/libvirt-node/pull/15) we [added support for most **primitive** virDomain functions](https://github.com/RamyElkest/libvirt-node/pull/15/commits/6c15f57d2716d87cae3261e99ed78f158d8a2005) (untested)
> * [Added npm script to clang-format generated files](https://github.com/RamyElkest/libvirt-node/pull/20)
> * [Added generation of wrapper objects](https://github.com/RamyElkest/libvirt-node/pull/19)
> * https://repl.it/@relkest/libvirt-node-eventemitter communications sample for upcoming refactoring
> 
> ***
> 
> ### Week 10 (July 16) & Week 11 (July 23)
> 
> * [Major refactoring](https://github.com/RamyElkest/libvirt-node/pull/21) to allow:
>   * Adding file dependencies at runtime
>   * Adding ability to override default generators (and manual implementations)
>   * Adding support to generate library level functions (eg. libvirt.open, etc.)
>   * Adding support to generated enums at library level
> * Started [Architecture documentation](https://github.com/RamyElkest/libvirt-node/wiki/Architecture)
> 
> ***
> 
> ### Week 12 (July 30)
> * [Added sanitytest.js](https://github.com/RamyElkest/libvirt-node/pull/23) to track implemented function count
> * We now [generate all enums](https://github.com/RamyElkest/libvirt-node/pull/25)
> * Added support for [vir.*ListAll.* functions](https://github.com/RamyElkest/libvirt-node/pull/24)
> * [Whitelist all libvirt functions](https://github.com/RamyElkest/libvirt-node/pull/26) (failing functions are commented out with the error)
> 
> ***
> 
> ### Final Week (Aug 6)
> * Added [README.md](https://github.com/RamyElkest/libvirt-node/blob/master/README.md)
> * [Migrated tests to mocha and added some for reference](https://github.com/RamyElkest/libvirt-node/pull/28)
> * Published [libvirt-node](https://www.npmjs.com/package/libvirt-node) on npm!
> * Created [GSoC Summary](https://github.com/RamyElkest/libvirt-node/wiki/GSoC-18-Summary) for final submission.

## Current State / GSoC Deliverable
[The gsoc18 branch](https://github.com/RamyElkest/libvirt-node/tree/gsoc18) represents a frozen snapshot of the final deliverable for GSoC18.

On a high level what has been done:
* Some [initial research](https://github.com/RamyElkest/libvirt-node/wiki/Design-Decisions:-NodeJS-Binding-API) to decide on the direction to move in
* A [build system](https://github.com/RamyElkest/libvirt-node/blob/gsoc18/Makefile) (Make integrated with npm) that checks libvirt dependencies, compiles, runs tests, etc.
* [Continuous integration](https://travis-ci.com/RamyElkest/libvirt-node) via travis-ci to validate builds / pull requests
* [sanitytest.js](https://github.com/RamyElkest/libvirt-node/blob/gsoc18/tools/sanitytest.js) to report the API coverage
* Framework in place to easily override default implementations with a handwritten one
* Sample [tests](https://github.com/RamyElkest/libvirt-node/tree/gsoc18/test) for usage and sanity
* High level [documentation](https://github.com/RamyElkest/libvirt-node/wiki) on architecture and build process
* Generation of all enums at library level (similar to libvirt-python)
* Generation of all libvirt functions that use ~primitive types (eg. `int`, `const char *`) or one of the generated types eg. (`virInterface`)
* [published](https://www.npmjs.com/package/libvirt-node) npm module


## What's pending
Although this is a solid step in the right direction, there's still plenty to be done for this project.
* sanitytest.js currently reports ~65% of functions have been generated. We need more work to get this closer to 100%.
* Tested support for lxc and qemu APIs: The APIs are parsed and processed but not generated as the focus was on libvirt-api.
* [Issues](https://github.com/RamyElkest/libvirt-node/issues) that have been raised need to be addressed.
* It would be good to get it battle-tested before hitting `v1.0.0` through additional tests and additional users/contributors.
* Some potentially beneficial future improvements like an async API and typescript interface definitions.