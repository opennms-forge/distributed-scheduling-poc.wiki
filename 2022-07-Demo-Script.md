# Demo Steps
* Present Architecture Diagram (showing test-driver, minions, grpc, ignite)
* Show "kubectl get all" live view
* Spin up cluster with multiple minions
* Show metrics / logging UIs
* Load 64K Task Set (aka Workflow)
* PAUSE: show flow via metrics
* Reduce replica count to 2
* Show updated task distribution (verify all tasks migrated)
* Restore replica count to 3
* Show updated task distribution (verify rebalancing)
* Profit