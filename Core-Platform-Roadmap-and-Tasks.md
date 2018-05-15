These are the tasks that are currently planned in the Alastria Core Platform. The release strategy is ["Time-based Releases"](https://wiki.documentfoundation.org/ReleasePlan), and there is much more detail on the tasks for the immediately upcoming release than for the following ones. The current release is Release 0, which provides an initial Testnet stable enough for developing and testing Ethereum-compatible Dapps and Quorum-compatible Dapps.

# Release 1 (June 2018)
The details and the tracking of the tasks can be seen in the Alastria Core Platform project management tool: [Alastria Platform Core Team Epics](https://tree.taiga.io/project/marcossanlab-alastria-platform/epics)

## 1.1. Network Architecture

### 1.1.1. Overall network architecture
Describe the Alastria network architecture, based on a reduced set of Validator nodes and and extended set of Regular nodes.

Explain the roles of each type of node and why it has to be like that.

### 1.1.2. Throughput analysis
Perform detailed benchmarking experiments to determine the maximum throughput of the network and identify the bottlenecks, to be able to define a strategy and concrete actiosn to overcome the bottlenecks.

* With different validator set sizes
* With different block sizes
* With different size of validator machines

### 1.1.3. Regular node technical requirements
Define the Regular node technical requirements based on extensive testing.

* Compute
	* CPU and memory requirements
* Storage
	* Storage requirements
	* Checkpointing mechanism
* Network
	* Network requirements
	* Ports and firewall considerations

### 1.1.4. Validator node technical requirements

What are the technical requirements (sizing for CPU, memory, disk) for the Validator nodes. In general, the fastest the machine, the faster the consensus algorithm can run and greater the throughput of the network. However, a very big throughput on the validator set may require bigger machines in the Regular nodes, to keep up with the network. In other words, it could happen that a given regulator node can not execute transactions and commit blocks at the speed at which the validator set generates blocks.

* Compute
	* CPU and memory requirements
* Storage
	* Storage requirements
* Network
	* Physical structure of validator network

		What is the physical architecture of the communications network among validator nodes and what are the minimum requirements for speed, latency and reliability of the communication links among the Validator nodes? How does it affect the consensus algorithm, specifically to the ability of configuring low block making times?
	* Network requirements
	* Ports and firewall considerations

### 1.1.5. Number of Validator nodes

What is the right number of Validator nodes that Alastria should use? For example, the minimum number for having some BFT protection is 4, and this maximizes performance, but provides the minimum level of safety and decentralization.

## 1.2. Installation and Configuration

### 1.2.1. Documentation on Github
Improve documentation about all the subjects described below.

### 1.2.2. Regular node

* Node installation
* Request inclusion
* Verification that node works with network
	* At node level
	* At global network level

### 1.2.3. Validator node

* Node installation
* Request inclusion in Validator set
* Verification that node works in network
	* At node level
	* At global network level

## 1.3. Network Monitoring

### 1.3.1. Approach to network monitoring

* Cyber-security considerations
* Performance considerations
* Requirements on each node

### 1.3.2. Whole network

* Dashboard
* Detect violations of permissioning policy
* Check network health

### 1.3.3. Validator set

* Check validator set health
* Check throughput
* Detect validator node malfunctioning

### 1.3.4. Node

* Geth
	* Get logs and metrics
	* Get TxPool status
* Machine
	* Get versions of SW components of node
	* Get metrics (CPU, disk, network)
	* Update configuration files from repository

### 1.3.5. Self-update Monitor

## 1.4. Decentralized Network Administration (DNA)

### 1.4.1. Approach to network administration

* Cyber-security considerations
* Performance considerations
* Requirements on each node

### 1.4.2. Whole network

* Coordinate SW upgrade
* Coordinate inclusion of a new Regular node
* Coordinate exclusion of a Regular node

### 1.4.3. Validator set

* Add new node to validator set
* Remove a node from validator set

### 1.4.4. Regular Node

* Restart Geth
* Restart whole node

### 1.4.5. Validator node

* Start/Stop/Update everything

## 1.5. Validator SLA compliance

### 1.5.1. Detection and notification of SLA violations

### 1.5.2. Excluding a failing Validator node

### 1.5.3. Re-inclusion of Validator node

## 1.6. Global incident management

# 2. Release 2

## 2.1. Improve Permissioning mechanism

We require a node permissioning mechanism which can not be modified arbitrarily by participating entities

## 2.2. Improve Un-permissioning mechanism

We require an un-permissioning mechanism that is dynamic and that does not require a restart of all the nodes in the network.

## 2.3. Implement Validator Pool mechanism

Implement a Validator Pool bigger than the current Validator set running the IBFT consensus protocol. Periodically exclude a node from the current Validator set, and include a node taken from the Validator Pool. Initially the algorithm will be round-robbin.

## 2.4 Initial implementation of "bank of gas"

Implement an initial version, to be enhanced with experience, of the "ban of gas", that is the mechanism to assign gas to the accounts of the members so they can execute transactions, while at the same time protecting the network from spam and DoS at the transaction level.

## 2.4. Naming Service
