This page details a summary of the activities undertaken for each week.

***

### Week 5 (June 11)

***

### Week 4 (June 4)
* Created a [PR](https://github.com/RamyElkest/libvirt-node/pull/5) to create generation infrastructure, this includes
  * A generator script that (for now) just outputs the previous manual code to files
  * A bunch of npm scripts to:
    * check libvirt version / api xmls / etc.
    * run the generate script
    * install and test
  * a makefile to wrap the npm scripts
* Created [proof of concept](https://github.com/RamyElkest/libvirt-node/pull/6) for defining js interface using node-addon-api (wrapping c++ objects).
  * My main aim was to highlight that we can arrive to something like [this](https://github.com/hooklift/node-libvirt/blob/master/src/domain.cc#L432) where with a bit of framework forwarding calls is a(n easily generatable) one liner
  * However I still stand by our decision to expose the API as a JS API. I think we're now in a good position to fill out the JS vs. C(++) API design decision
* I tried to get in touch with the node-libvirt contributors in hope to schedule a few minutes to discuss any difficulties/hacks they had etc. however no response just yet.

***

### Week 3 (May 28)
* Defined [an initial list proposal](https://github.com/RamyElkest/libvirt-node/issues/4) of the minimal manual bindings needed before starting with the generator.
  * Covers the creation of each libvirt "class" (apart from secret, stream, and event)
  * Attempts to cover **some** non uniform cases
* Updated pull request for our [initial manual bindings](https://github.com/RamyElkest/libvirt-node/pull/1), getting us slightly closer to the target template.
* Created [proof of concept](https://github.com/RamyElkest/libvirt-node/pull/2) for defining the js interface using the napi API
* [Design Decisions: NodeJS Binding API](https://github.com/RamyElkest/libvirt-node/wiki/Design-Decisions:-NodeJS-Binding-API) writeup

***

### Week 2 (May 21)
* Deeper look into:
  * [node_api](https://github.com/nodejs/node/blob/master/src/node_api.h) (C lib) vs [node-addon-api](https://github.com/nodejs/node-addon-api) (C++ lib)
  * [libvirt-python's](https://github.com/libvirt/libvirt-python) client API
  * [node-libvirt's](https://github.com/hooklift/node-libvirt) client API
* [94e6131](https://github.com/RamyElkest/libvirt-node/commit/94e61312ebf3897136858c8e6cc3edc5843c127a): Added manual bindings for `virConnect`, `virDomainLookupByName`, `virDomainGetID` following libvirt-python's API style

***

### Week 1 (May 14)
* Created [a trello board](https://trello.com/b/QmWiRtZ5/libvirt-node)
* Started playing around/looking into [NaN](https://github.com/nodejs/nan) vs [N-API](https://github.com/nodejs/abi-stable-node)