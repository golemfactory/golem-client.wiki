Project [WBS](https://docs.google.com/spreadsheets/d/1RGGj8ArXySmYVywczyXRAqiUrUlCA9VuhA81zGSUmiA/edit#gid=0)

* [ ] Golem Client Demo
   * [ ] Choose Use Case (Application) for API demo
   * [ ] daemon mode with REST server and RPC client 
   * [ ] Market API
      * [ ] REST Spec (align [swagger](https://github.com/golemfactory/golem-model/blob/market-api/market/spec/market-api.yaml) with latest [docs](https://docs.google.com/document/d/1Zny_vfgWV-hcsKS7P-Kdr3Fb0dwfl-6T_cYKVQ9mkNg)) [#35](https://github.com/golemfactory/golem-client/issues/35)
      * [ ] Mock for integration tests
        * [ ] skeleton / "shell"
        * [ ] persistence / sqlite for emulating network with multiple actors
        * [ ] consecutive commands: subscribe, collect, create/approveAgreement,...
        * [ ] Demand / Offer matching: [doc](https://docs.google.com/document/d/1yTupuRsN9DKVrK1TPhM6dBxKCAPk0wCB8KxRf57ZkV4) + [@stranger80 impl](https://github.com/stranger80/golem-market-api)
      * [ ] underlying protocol refresh and align [wip docs](https://github.com/golemfactory/golem-model/tree/market-api/market/spec/src)
      * [ ] Demand/offer spec for example Application [current standars](https://github.com/golemfactory/golem-architecture/blob/draft/standards/cheat_sheet.md)
      * [ ] Sample market strategy for requestor. (as Lib or Service?)
      * [ ] Market API on golem Brass
         * [ ] golemapp.py expose events on task as pub/sub service
         * [ ] golemapp.py expose demand createtion on brass protocol.
         * [ ] golem-client of Market API on golem Brass
      * [ ] doc pages
   * [ ] Activity API
      * TODO
      * ....
   * [ ] SDK for golem
      * [ ] Python SDK
      * [ ] Rust SDK
      * [ ] Java SDK
      * [ ] C#/Net SDK

 * [ ] New [golemcli](https://docs.google.com/document/d/1euDJ0hMnAs6zgdygefOc6obcgQDUcGWsuI1fw8AS0L8)
    * [ ] Documentation Update
    * [ ] Tests & Review
