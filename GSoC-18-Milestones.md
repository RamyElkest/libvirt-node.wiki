## GSoC 18 Milestones

### Setup
- [X] Create github napi project
- [X] High level research NAN vs NAPI
- [X] Define a list of APIs we want to have manually covered before generating
- [X] Set up `LICENSE`
- [ ] Set up `README.md`

### Generator
- [X] Implement manual MVP API
- [X] MVP API testing
- [X] Parser/Generator MVP API
- [X] Generate all wrappers
- [ ] Generate all enums
- [ ] Refactor into event-based generation (to allow overriding default generator)
- [ ] Refactor to not write directly to file (use file descriptors to dynamically deduce dependencies)
- [ ] Generate function doc
- [ ] Generator unit tests
- [ ] Support `vir.*ListAll.*`
- [ ] (Support `vir.*Callback`)

### Infrastructure
- [X] Setup `generator.js` insfrastructure based on libvirt-python (linked to build system)
- [X] Setup continuous integration (travis)
- [X] Add run clang-format on generated files
- [ ] Introduce jest for testing
- [ ] Integrate jsdoc
- [ ] Create `santiytest.js` for our API coverage

### Documentation
- [ ] Overall Code Architecture
- [ ] Build System Architecture / flow