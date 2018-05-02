# Requirements and challenges for a country blockchain network
# 1. OBJECTIVE
This document describes the requirements and challenges for a country blockchain network like Alastria. While the document tries to be as technology-agnostic as possible, there are subjects where we have to focus on a given technology, and when this is the case, we discuss the initial implementation using Quorum. However, the intention is to include specific analyses for other technologies like Hyperledger.  This document is live and continuously evolving, describing the current situation of the technology with respect to the requirements and the challenges that have to be solved.

# 2. INTRODUCTION
Alastria is a Spanish nonprofit association with the objective to create the first multi-industry national blockchain network, to support transactions with full legal validity, and with appropriate levels of privacy.

We are currently more than 200 companies and institutions from different sectors like banking, telco, energy, insurance, law firms, technology and services companies, research institutions, universities, etc.. The association is growing, because it is inclusive and open to anybody who would like to collaborate and participate in the initiative.

The associates of Alastria are collaborating with each other in the definition, deployment, operation and maintenance of the infrastructure, but will compete with each other in the specific use cases built on top of the network.

Being a country-wide blockchain network, Alastria is neither a public-permissionless network nor a private consortium (sometimes just referred to as permissioned network). Alastria shares some of the properties of both types of networks, but it has some requirements of its own. This document is structured as follows:
* The first two sections describe the general characteristics of Public-Permissionless and Consortium blockchains and the problems that they present for a network like Alastria
* Then we describe the specific requirements of Alastria, using as a scheme and guiding theme a general Reference Architecture of blockchains systems

# 3. THE PUBLIC-PERMISSIONLESS BLOCKCHAIN NETWORKS
Distributed fault tolerant protocols have been deployed traditionally at relatively small scale, and typically in a single administrative domain (that is, inside a single legal company) where adversarial attacks can be minimized and so they are not a primary concern.

Bitcoin was the first practical system to solve the problem of fault tolerant distributed computing in a completely public and anonymous environment where anonymous malicious adversaries could behave in a Byzantine way to try to make the network malfunction.

Possibly the major invention of the Bitcoin system was to design a consensus mechanism with an embedded digital currency, where agreement on the order of transactions is negotiated via an economically incentivized cryptographic random lottery based on partial hash collisions. This novel consensus algorithm was called Proof-of-Work (PoW), reflecting the idea that in order to win the lottery, the nodes had to use a lot of computational resources to solve the cryptographic puzzle used for the lottery.

Apart from enabling the consensus on the order of transactions, the PoW mechanism provides two additional benefits: on one hand it protects the system from Sybil attacks (especially difficult to avoid in public-permissionless networks), and on the other it creates a very good incentivisation mechanism for promoting anonymous participants to dedicate expensive computing resources to execute the consensus algorithm required for the operation of the network and ensuring safety.

The Bitcoin and Ethereum systems are very robust and they operate successfully in a highly adversarial environment, where highly-motivated and malicious attacks are commonplace, and does so in spite of the anonymity of the entities operating the nodes in a fully decentralized way. This is the reason why the system is many times referred to as the “Trustless machine”.

## 3.1. The problem of Scalability of Public-Permissioned blockchains
However, achieving this level of robustness in such a hostile environment can not be made without some compromises. Those compromises are better illustrated using the words of Vitalik Buterin describing the **“Blockchain trilemma”**. The trilemma claims that blockchain systems can only at most have two of the following three properties:
* Decentralization, defined as the system being able to run in a scenario where each participant only has access to O(c) resources, where c refers to the size of computational resources available to each node (ie. a regular laptop or small VPS).
* Scalability, defined as being able to process O(n) > O(c) transactions, where n refers to the size of the ecosystem in some abstract sense.
* Security (or Safety), defined as being secure against attackers with up to O(n) resources

For the reasons described above, Public-Permissionless blockchains have chosen Decentralization and Security over Scalability.

In general, we assume that in practice all useful implementations of blockchain systems will always want to stress Safety, so we are in reality faced with a dilemma between Decentralization and Scalability, which we call the “Trust continuum” as shown in Figure 1.

But it happens that these properties are not binary all-or-nothing, especially if we add permissioning into the picture, as it will be discussed below.

As Figure 1 describes, the prevailing public-permissionless blockchain networks currently in production like Bitcoin or Ethereum have the very desirable property of being “Trustless”, but due mainly to the characteristics of the consensus algorithms used to achieve that property, they suffer from very well documented scalability problems. There are a lot of efforts being made to solve or alleviate the scalability problem, but as of today, the problem still exists and permissioned networks will always have several orders of magnitude better performance.

***

![Trust Continuum](https://github.com/alastria/alastria-platform/blob/master/wikiassets/Trust%20continuum_%20trustless%20vs%20centralized%20(1).jpg)
<p align="center"><b>Fig1. - The Trust Continuum.</b></p>

***

## 3.2. The problem of Transaction Costs: High and Volatile
As we mentioned before, we expect that all practical implementations of blockchains would not compromise on Security.

In such a highly adversarial environment as a public anonymous fully decentralized network, there should be crypto-economic incentives for the miner nodes to perform their duties and ensure the security of the network. As Vitalik Buterin says in ["On Inflation, Transaction Fees and Cryptocurrency Monetary Policy"](https://blog.ethereum.org/2016/07/27/inflation-transaction-fees-cryptocurrency-monetary-policy/):
> The primary expense that must be paid by a blockchain is that of security. The blockchain must pay miners or validators to economically participate in its consensus protocol, whether proof of work or proof of stake, and this inevitably incurs some cost. There are two ways to pay for this cost: inflation and transaction fees. Currently, Bitcoin and Ethereum, the two leading proof-of-work blockchains, both use high levels of inflation to pay for security.

As described in Figure 1, those crypto-economic incentives for the miner nodes cause that the transaction costs for users of the network are very high and very volatile. While this is not a problem for some uses cases (specially ones requiring very low transaction volumes), high and unpredictable transaction costs constitute a critical limitation for a network like Alastria where we expect the provision of basic services and a very high number of transactions, many of them with low added-value for the originator but still required for the implementation of the commercial transactions.

Expected improvements to the current public-permissionless blockchain systems may alleviate somewhat this problem, but they will not solve the fundamental problem of securing the network in conditions of anonymity.

## 3.3. The problem of Privacy
By default, in public blockchains like Bitcoin or Ethereum, transactions are executed by all nodes in the network, transactions are globally published and state data is not encrypted in most applications, so all participants have access to all data stored in the ledger without any restriction.

In many cases, the only privacy mechanism is the pseudonymity nature of account addresses involved in the transactions, which is a poor method to provide real privacy.

There are many efforts to incorporate natively in the blockchain privacy-preserving technologies, with the promise that they will allow users to benefit from the security of a blockchain, using a decentralized network to process the transactions, but “encrypting” the data in such a way that even though everything is being computed in plain sight, the underlying “meaning” of the information is completely obfuscated.

This is what Vitalik Buterin calls the “holy grail” of blockchain privacy technology, and the technologies  are promising but currently they are either too cumbersome or too slow (or both) for widespread and immediate adoption by the majority of developers.

Discussing in detail the “holy grail” of privacy-enhancing technologies is out of scope for this document (but is the subject of a separate specific one in the future). In most cases, developers are currently forced to design partial, off-chain and ad-hoc solutions, many times specific to the use cases they are addressing. 

Privacy is a complex subject, but for the purposes of this document, we will describe two different aspects of privacy related to blockchain applications: Confidentiality of Data and Privacy of Transactional Activity.

### 3.3.1. Confidentiality of Data
This refers to the ability to keep data private, so unauthorized parties can not see it. This is especially relevant with personal data in the case of natural persons, where “personal data” has the meaning described in the GDPR.

Simple solutions like storing only encrypted data in the blockchain are very delicate, as they can create other problems: if the key to decrypt specific information is lost, the data may not be recovered in the future. Furthermore, if a key is stolen and published, all the data is forever decrypted in the blockchain since the data cannot be altered.

Storing data off-chain and using hashes on-chain can alleviate the second problem, but it comes with its own set of challenges. For example, in Ethereum, all data that is needed to execute a Smart Contract has to be on-chain at the moment of execution (either coming from the global state of the contract or via the payload of the transaction that triggered the execution). The Smart Contract executes inside the EVM and so it does not have access to the data which is stored off-chain at the moment of execution. Given that transaction payloads are stored in the blockchain, they are available to all participants. The same happens with the global state.

As will be seen later, blockchains designed for private consortiums try to solve this problem by storing private data only in the nodes which are party on the transaction, like Quorum, Hyperledger or Corda. However, in most cases this has to be complemented by the off-chain techniques mentioned above. More detailed information of the techniques that can be used is given in the appropriate section further in this document.

### 3.3.2. Privacy of Transactional Activity
Even though transaction payload and state data could be encrypted, the transactional activity in the blockchain produces metadata. In a public blockchain where the metadata is accessible to all parties, statistical analysis applied to this metadata could make pattern recognition and correlation possible, revealing some information, especially if complemented with external data.

One clear example of this is the “From” and “To” fields in the transaction header in the public Ethereum network. The “From” field is the same for all transactions initiated by a given account, and it is accessible to all participants in the network. Initially, nobody knows the association of a given account with a physical entity in the real world. But if someone, using external information, can derive the association for just one transaction, then they can know the whole transaction history of the associated entity. The same applies to the “To” field, even if it refers to a Smart Contract address.

In a context where members interacting to each other are executing legal transactions (like one company buying mechanical components to its suppliers), the on-chain addresses of each party should be associated to a real entity, and so well known by each party. That means that in a public network like Ethereum, once an entity has transacted with another one, each of the entities know each other’s full transaction history, both in the past and in the future. Even if the actual transaction data is encrypted, there is a lot of information that could be derived (by competitors, for example) from knowing the transactional activities and flows among the parties.

This is not acceptable in a real commercial setting, where the members should have total privacy of their activity with respect to the other members of the network. That is, a member should not be able to see the private activity of any other member if it does not participate itself in that activity. Again, this point does not refer just to data visibility, but also to the actual transactional activity.

Having said that, there may be some legal persons which (eg. for transparency reasons), voluntarily take the decision to make all metadata public (or even the whole data, if it is compatible with the law).

An even stricter scenario is when one of the parties in the transaction is a natural person, due to the required compliance to GDPR.  Even if the personal data is encrypted, leaking transactional metadata which makes statistical analysis possible is not just a commercial decision, but it carries legal and compliance implications.

Another example of leaking metadata is the following: a naive approach to data privacy is encrypting data and using just the hash in the transactions or storing it in the state. If the same hash is reused in many transactions, even if data is encrypted and stored off-chain (like in IPFS), correlation could be performed with the undesirable results just described above. If the source of the encrypted data is personal data, then the system is just pseudonymous and, according to GDPR, the hash in the blockchain should be treated as personal data. And storing personal data in the blockchain where it is accessible to everybody is a very bad idea if not just plain illegal.
As mentioned above, while waiting for  the “holy grail” of privacy-preserving technologies to be implemented natively in public blockchains and made practical to use by the general public, care should be taken to ensure privacy by using other not-so-fancy, but very well know mechanisms coming from the “traditional” world. Some possibilities (and challenges) will be described in a dedicated section below in this document.

# 4. THE PRIVATE CONSORTIUM BLOCKCHAIN NETWORKS
On the other side of the “Trust continuum” described in Figure 1, we find the traditional centralized systems and the Private Blockchain Consortiums. Given the different trust requirements in those Private Consortiums, they can implement much more efficient consensus algorithms, without requiring mining and with low and predictable transaction costs.

## 4.1. A different “Trust trade-off”
In public-permissionless networks like Bitcoin or Ethereum, the transacting identities are anonymous (strictly speaking they are pseudonymous, but in practice they do not know each other), so the task of the system is to achieve with an adequate level of trust that the transactions are valid and that each party will comply with its duties. This is a very difficult task to perform, and this is mainly the reason for the poor throughput observed in those public permissionless networks.
 
In private consortiums, the entities transacting have well-known identities, and they are subject to compliance to the law and to regulation. That means that there are lower requirements on “Trustless”, because system trust can be complemented and incremented via external mechanisms to the blockchain network. For example, it is expected that at the beginning of the adoption of blockchain technology, the on-chain transactions are covered by standard agreements negotiated and signed off-chain.

The objectives of using blockchain technology in a consortium are normally different than the objectives in a public-permissioned network of unknown participants. Rather than allowing operation among anonymous participants and being able to resist attacks from unknown malicious actors, the main benefit of blockchain technology in a consortium is to make more efficient the operation of the consortium without having to resort to, for example, a Joint Venture to which every participant would have to connect just for technical reasons.

The blockchain technology allows all parties to securely share data and transactional information in a way that avoids costly reconciliations. There are normally very strict governance rules that regulate the sharing of data and ensure the legal enforceability of the transactions that are recorded in the ledger.

By using blockchain technology, entities know that all transactions are if required fully traceable and can be easily audited ex post facto, so their incentives to cheat and commit fraud on the blockchain are very low, and in any case could be resolved applying the very well defined governance mechanisms of the consortium or, in extreme cases, via the standard legal mechanisms.

This property of traceability and ex post facto auditability should be enabled by the technical property of “immutability of blockchain data”. In the real world, immutability is not an absolute property, that is, in practice there are degrees of difficulty to modify the data without being noticed.  The question then can be reduced to how to achieve a “good enough” degree of immutability while at the same time achieve sufficient performance and throughput to make the system practical.

In summary, relaxing the level of “system trust” required to function (because we can complement it with external trust among transacting partners), enables us to implement other consensus algorithms which are more efficient and provide greater throughput, while keeping safety at an appropriate level for the purposes of the consortium.

Even in some cases where there are high levels of trust among the participants and the network is secured from external actions, the consortium may decide to implement consensus algorithms which are just CFT ( Crash Fault Tolerant) like Raft, which are more performant than those which are BFT (Byzantine Fault Tolerant).

More details about consensus algorithms will be discussed in the corresponding section below.

## 4.2. A different incentivisation model for operating nodes
As mentioned at the beginning of the document, in a public-permissionless network there should be an economic incentivisation mechanism for promoting anonymous participants to dedicate expensive computing resources to execute the consensus algorithm required for the operation of the network and ensuring safety.

In those networks the reward system is designed to be extremely short-term, that is, on every block creation event the miner or validator gets rewarded in the cryptocurrency that the network uses. Depending on the actual implementation of the network (eg. PoW, PoS, digital currency units created at launch or not, …) the rewards could be different, but they all share the feature of being very short-term and anonymous (strictly speaking, pseudonymous).

In a private consortium the incentivisation to operate the nodes is completely different, changing to a traditional investment model. The participants in the consortium want to operate the nodes in order to obtain benefits on a longer-term basis. The benefits could come from reduced costs due to increased efficiency, from better service to their customer, or even from new products or services that could be developed jointly.

But in any case, there is no need to use the very short-term incentivisation employed in the public-permissionless networks, so in these blockchains there is no need for embedded cryptocurrencies in order to ensure participation and safety of the network.

This longer-term incentivisation mechanism brings two major benefits:
* The nodes are operated as traditional infrastructure, with low and predictable costs over time. There is not a requirement for transactions fees (unless the members decide to have them because this is their agreed business model). In any case, the costs do not have the highly speculative nature we see currently in public-permissioned networks.
* Allows to use consensus algorithms which are much more efficient and provide higher throughput, and still providing an adequate level of safety.

## 4.3 A different Transaction execution model
In general, in public-permissionless blockchain networks like Bitcoin and Ethereum there are essentially two mechanisms that ensure the safety property of the network:
1. All transactions are executed and validated in all participating nodes in a deterministic way.
2. There is a consensus algorithm used to ensure that all nodes agree on the same order of transactions, so they are executed in exactly the same order in all the nodes.

For example, in Ethereum the transactions are first validated (via their execution) in the miner/minter nodes, the one node that wins the cryptographic lottery decides the order of transactions in the block, and then all the other nodes in the network execute all the transactions in the block in the order specified by the winner. This is referred to as the “order-execute” model.

Indeed, the existence of an algorithm to reach consensus on the order of transactions is not exclusive to public-permissionless networks and is required in all types of blockchain networks,  though they may differ in the implementation.
However, in private consortiums and in order to achieve privacy, among other things, it is not required that all transactions are executed in all nodes of the network.

For example, in Quorum, private transactions are only executed in the nodes which are privy to the transaction (those specified in the “privateFor” parameter). In addition, the payload of private transactions is only stored in those nodes and is never sent or replicated to any other node in the network, and private transactions can only modify the so-called “private state” which is different in each node and depends on the actual private transactions where each node has participated. Public transactions in Quorum follow exactly the same model as in standard Ethereum.

In contrast to public state, safety of private state data can only be ensured indirectly: even though private transactions are executed in just a reduced number of nodes in the network, the transactions are included in the blocks that are stored in the blockchain in all nodes. The transaction in the block does not include the payload nor the transaction results. A node that did not participate in the private transaction can not verify the transaction by executing it, but all nodes that did participate in the transaction can replay it and given the deterministic nature of the EVM, they can asume that if the initial states were the same

# 5. ALASTRIA: A PUBLIC-PERMISSIONED BLOCKCHAIN NETWORK
![Alastria in the Trust Continuum](https://github.com/alastria/alastria-platform/blob/master/wikiassets/Alastria%20in%20the%20Trust%20Continuum.jpg)
<p align="center"><b>Fig2. - Alastria in the Trust Continuum.</b></p>

***

As Figure 1 and Figure 2 describe, Alastria tries to be as public as possible, but without the disadvantages associated with public-permissionless networks.

As mentioned before, Alastria is not a Private Consortium but instead is a Public-Permissioned network compatible with regulation (more on this later). At a very high-level, the characteristics of Alastria are the following:
* It’s permissioned, so every participant node has to be identified before it can participate in the network
* No cryptocurrency embedded
* A more efficient consensus algorithm, enabling higher performance and scalability
* Transaction finality in one block, enabling legal validity of executed transactions
* Implements legal identities of all participants

# 6. GENERAL REQUIREMENTS ABOUT THE SOFTWARE
## 6.1. Based on OpenSource of wide acceptance in the market
This is in order to minimize as much as possible any dependencies on any specific vendor. In particular:
1. Alastria will not develop its own blockchain software, but will use a widely used one.
2. Alastria will not incorporate any proprietary components or force to the members to use any proprietary component.
3. The software used by Alastria should be built by an Open Source community as wide and as diverse as possible.

## 6.2. The ecosystem of users of the software should be as wide as possible
This is in order to minimize the risks of using software that will stop being developed in the future. It also makes sure that the innovation rate is high and is also evolving rapidly. In particular:
1. The ecosystem of developers using the software should be as wide as possible.
2. The ecosystem of applications using the software should be as wide as possible.
3. The ecosystem of knowledge about the software should be as wide as possible.

## 6.3. Alastria should be based on general-purpose and multi-industry platforms
Alastria has to support all the different use cases that can appear in a multi-industry country blockchain network, so Alastria will avoid any software which is specific to one industry or is too specialised. That means that there may be some very specialized use cases that are not supported directly by Alastria, at least at the beginning. The challenge here is to be able to interoperate between different blockchain networks. One possibility being actively investigated is the ability to run in parallel two (or more) blockchain networks with different technology, to be able to support a wider spectrum of use cases.

##6.4. Alastria will allow and facilitate regulatory compliance by the members, in particular:
(The list is in Spanish because we are currently focusing on the specific problems of Spanish regulation).
1. Reglamento General de Protección de Datos (RGPD)
2. Ley de Servicio de Sociedad de la Información y Comercio Electrónico (LSSI)
3. Reglamento de prevención del blanqueo de capitales y de la financiación del terrorismo
4. Normas y recomendaciones del Consejo Nacional de Ciberseguridad

The next section introduces a proposed reference architecture for blockchain systems or DLTs in general (in line with the Reference Architecture being developed in the ISO TC-307) and after that we will discuss the detailed requirements and challenges that a networks like Alastria has to solve.

# 7. REFERENCE ARCHITECTURE OF A BLOCKCHAIN
The reference architecture of blockchain and distributed ledger technology consists of five layers, as well as a cross-layer feature set across the layers. They are depicted in the following diagram, and the next sections describe the layers and each of the individual components.
