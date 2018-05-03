These are the tasks that are planned. The release strategy is "Timed Releases", and there is much more detail on the tasks for the immediately upcoming release than for the following ones. The current release is Release 0, which provides an initial Testnet enough for developing and testing Ethereum-compatible Dapps.

# Release 1 (June 2018)

## Network Architecture

* Overall network architecture
* Throughput analysis
	* With different validator set sizes
	* With different block sizes
	* With different size of validator machines
* Regular node technical requirements
	* Compute
		* CPU and memory requirements
	* Storage
		* Storage requirements
		* Checkpointing mechanism
	* Network
		* Network requirements
		* Ports and firewall considerations
* Validator node technical requirements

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
* Number of Validator nodes

	What is the right number of Validator nodes that Alastria should use? For example, the minimum number for having some BFT protection is 4, and this maximizes performance, but provides the minimum level of safety and decentralization.

## Installation and Configuration

* Documentation on Github
* Regular node
	* Node installation
	* Request inclusion
	* Verification that node works with network
		* At node level
		* At global network level
* Validator node
	* Node installation
	* Request inclusion in Validator set
	* Verification that node works in network
		* At node level
		* At global network level

## Network Monitoring

* Approach to network monitoring
	* Cyber-security considerations
	* Performance considerations
	* Requirements on each node
* Whole network
	* Dashboard
	* Detect violations of permissioning policy
	* Check network health
* Validator set
	* Check validator set health
	* Check throughput
	* Detect validator node malfunctioning
* Node
	* Geth
		* Get logs and metrics
		* Get TxPool status
	* Machine
		* Get versions of SW components of node
		* Get metrics (CPU, disk, network)
		* Update configuration files from repository
* Self-update Monitor

## Decentralised Network Administration (DNA)

* Approach to network administration
	* Cyber-security considerations
	* Performance considerations
	* Requirements on each node
* Whole network
	* Coordinate SW upgrade
	* Coordinate inclusion of a new Regular node
	* Coordinate exclusion of a Regular node
* Validator set
	* Add new node to validator set
	* Remove a node from validator set
* Regular Node
	* Restart Geth
	* Restart whole node
* Validator node
	* Start/Stop/Update everything

## Validator SLA compliance

* Detection and notification of SLA violations
* Excluding a failing Validator node
* Re-inclusion of Validator node

## Global incident management

# Release 2

## Improve Permissioning mechanism

We require a node permissioning mechanism which can not be modified arbitrarily by participating entities

## Improve Un-permissioning mechanism

We require an un-permissioning mechanism that is dynamic and that does not require a restart of all the nodes in the network.

## Implement Validator Pool mechanism

Implement a Validator Pool bigger than the current Validator set running the IBFT consensus protocol. Periodically exclude a node from the current Validator set, and include a node taken from the Validator Pool. Initially the algorithm will be round-robbin.

## Naming Service

# Policies

## Selection policy of Validator nodes

What is the policy for determining the entities that operate Validator nodes in Alastria. The technical and operational requirements are not enough, and Alastria needs an additional â€œpoliticalâ€ policy. For example, it would not be desirable that all validator nodes are banks, as this could undermine the trust of the rest of the nodes in the true decentralized properties of the network. That is, diversity has to be maximized and the probability of collusion minimized, while complying with the technical and operational requirements. Additionally, if for example the optimum number of validator nodes is 20 and we have more than 20 entities willing to be a validator node, what is the policy for selecting just 20? As another example, if a better suited validator node (for â€œpoliticalâ€ reasons) asks at some time to become a validator, do we replace an existing one? What is the policy for doing the selection?

## Operating policy for a Validator node

## Operating policy for a Regular node