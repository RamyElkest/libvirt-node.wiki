## GSoC 18 Milestones

### Setup
- [X] Create github project
- [X] Define minimal API list `[virConnectOpen, virDomainLookupByName]`
- [X] Set up `LICENSE.md`
- [ ] Set up `README.md`

### Generator
- [X] Implement minimal API list manually
- [X] Generate minimal API list manually
- [ ] Generate function doc
- [X] Generate all wrappers
- [X] Generate all enums
- [X] Support ListAll functions
- [ ] Support Callbacks
- [ ] Support Events
- [ ] Support TypedParams
- [ ] Minimise [pending failures](https://github.com/RamyElkest/libvirt-node/wiki/Function-argument-types-pending-implementation)

### Infrastructure
- [X] Setup Makefile
- [X] Setup continuous integration (travis)
- [X] Add run clang-format on generated files
- [ ] Introduce mocha for testing
- [ ] Integrate jsdoc
- [X] Create `santiytest.js` for our API coverage

### Documentation
- [ ] Overall Code Architecture
  - [X] Overview
- [ ] Build System Architecture

### Future
- [ ] Expose Async version for all interfaces