These are the tasks that are currently planned in the Alastria Core Platform. The release strategy is ["Time-based Releases"](https://wiki.documentfoundation.org/ReleasePlan), and there is much more detail on the tasks for the immediately upcoming release than for the following ones. The current release is Release 0, which provides an initial Testnet enough for developing and testing Ethereum-compatible Dapps.

# Release 1 (June 2018)
The details and the tracking of the tasks can be seen in the Alastria Core Platform project management tool: [Alastria Platform Core Team Epics](https://tree.taiga.io/project/marcossanlab-alastria-platform/epics)

# Release 2 (October 2018)

## 2.1. Improve Permissioning mechanism

We require a node permissioning mechanism which can not be modified arbitrarily by participating entities

## 2.2. Improve Un-permissioning mechanism

We require an un-permissioning mechanism that is dynamic and that does not require a restart of all the nodes in the network.

## 2.3. Implement Validator Pool mechanism

Implement a Validator Pool bigger than the current Validator set running the IBFT consensus protocol. Periodically exclude a node from the current Validator set, and include a node taken from the Validator Pool. Initially the algorithm will be round-robbin.

## 2.4 Initial implementation of "bank of gas"

Implement an initial version, to be enhanced with experience, of the "ban of gas", that is the mechanism to assign gas to the accounts of the members so they can execute transactions, while at the same time protecting the network from spam and DoS at the transaction level.

## 2.4. Naming Service
