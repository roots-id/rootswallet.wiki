**Version History:**  

| Version | Editor        | Changes                                        |
|---------|---------------|------------------------------------------------|
|1.0      |[Essbante](https://github.com/Essbante) | Initial Draft                                  |
|1.0.1    |[Essbante](https://github.com/Essbante) | Add credential formats and other corrections |
|1.0.2    |[Essbante](https://github.com/Essbante) | Include [rodolfomiranda](https://github.com/rodolfomiranda) feedback:<br>- add resolve DID<br>- add transport layers and basic message protocol |
|1.0.3    |[Essbante](https://github.com/Essbante) | - Spell corrections<br>- Add back an unintentional deleted paragraph<br>- remove draft status |

This is an implementation proposal for RootsWallet, inspired on the layered [Trust over IP model](https://trustoverip.org/toip-model/) and [Aries Interoperability Profiles](https://github.com/hyperledger/aries-rfcs/blob/main/concepts/0302-aries-interop-profile/README.md). The objective of this document is to present the scope for RootsWallet first release following the layers defined in the technology side of the dual stack ToIP model:
![](https://github.com/trustoverip/SC/blob/81396b5604b0d93754cfbfaccb531d9f0ab6c4b7/presentations/stack-diagrams/images/Trust%20over%20IP%20Stack%20-%20Diagrams.010.png)
## Layer 1: Utilities and Ledger Interface 

The lowest layer is about DIDs, DID methods, Credentials primitive operations and storage. The initial proposal is to use did:prism for credential related operations (interaction with the ledger) and did:peer to establish peer-to-peer wallet communication. 
Under this assumption the following functionality will be developed:
* **DID method operations for did prism:** Create, Update, Resolve, Deactivate and Publish
* **DID method operations for did peer:** Create, Update, Resolve, and Deactivate
* **Credential operations (only for prism):** Issue, Revoke and Verify
* **Key management service (KMS):** Ideally all information stored in the wallet is encrypted at rest, some exceptions may apply when a value needs to be queried with a ‘like’ type of expression. KMS service will handle the private keys used for encryption of wallet data; Private keys should not be available to wallet code, the idea of the KMS is to manage the keys in a hardware component or software secure enclave, secured with biometric capabilities on the device.  

* **Secure Storage**: a wallet is a repository of identity related information; we have identified the following storage objects that need to be stored and managed by the wallet:
  * **Credential:** Claims, proofs, and operation hashes
  * **Operational data:** DID (URI), key paths, key pairs, and operation hashes
  * **Seed**

Note: Aries wallets have the concept of Agent/Controller where the Agent is a standalone entity, and the controller can be a mobile/desktop/browser application that runs on top. Our implementation will have the agent and the controller fused together and we will call this entity _**the wallet**_. 

## Layer 2: DIDComm peer to peer Protocol

The second layer is about wallet-to-wallet communication, here we only care about sending messages between wallets without worrying about the content. The target is to use [DIDComm v2](https://identity.foundation/didcomm-messaging/spec/) for our implementation.  Besides conforming to DIDCom v2, the goal for this layer is to also implementation the following protocols: 

* **Out-of-band Protocol:** Is the protocol to initialize a secure communication connection. This is done by presenting an invitation (QR Code, url, or json file) that includes, in plain text, a public key and a service endpoint. The invitee can use the public key to send encrypted data to the inviter through the service endpoint. ([see 0434-outofband](https://github.com/hyperledger/aries-rfcs/tree/bed4989dd6517f7a9de3696800e57e4c6ef49231/features/0434-outofband))

* **DIDComm Transports:** DIDComm Messaging is designed to be transport independent, the target for the implementation is http(s) and websocket transport methods. ([see 0025-didcomm-transports](https://github.com/hyperledger/aries-rfcs/tree/b3a3942ef052039e73cd23d847f42947f8287da2/features/0025-didcomm-transports))

* **Route coordination**: To coordinate routing configuration when a mediator is needed. ([see 0211-route-coordination](https://github.com/hyperledger/aries-rfcs/tree/b3a3942ef052039e73cd23d847f42947f8287da2/features/0211-route-coordination))

* **DID Exchange Protocol:** this protocol is about establishing a pairwise connection between wallets. It happens after the out-of-band invitation has been accepted.  The outcome is an exchange of DIDs and DIDDocs between the parties that later can be used for async communication. ([see 0023-did-exchange](https://github.com/hyperledger/aries-rfcs/tree/b3a3942ef052039e73cd23d847f42947f8287da2/features/0023-did-exchange)) 

* **Basic message protocol:** Stateless basic messaging feature. ([see 0095-basic-message](https://github.com/hyperledger/aries-rfcs/tree/b3a3942ef052039e73cd23d847f42947f8287da2/features/0095-basic-message))

* **Secure Storage**: Layer 2 creates a need to store more data, namely a directory of DID Connections, Protocol State Machine, and transaction logs. By the async nature and potentially long reply times of DIDComm we believe is better to handle the protocol states on a db.

## Layer 3: Data Exchange Protocols

This layer is about managing verifiable credential formants and handling the negotiations required to perform higher level transactions. Here we deal with pre-defined protocols the participants need to follow to achieve a goal. Our target contemplates the implementation of:     
* **Issue Credential Protocol** ([see 0453-issue-credential-v2](https://github.com/hyperledger/aries-rfcs/tree/b3a3942ef052039e73cd23d847f42947f8287da2/features/0453-issue-credential-v2))
* **Present Proof Protocol** ([see 0454-present-proof-v2](https://github.com/hyperledger/aries-rfcs/tree/b3a3942ef052039e73cd23d847f42947f8287da2/features/0454-present-proof-v2))

Regarding the verifiable credential formats, we have identified the existence of the following ones:
* **Indy AnonCreds**, supports ZKP, ZKP predicates, selective disclosure, ZKP revocation, but doesn’t meet W3C standard
* **Json LD**, meets W3C standard, has two types of signatures:
  * **LD Signatures:** The presentation discloses the complete credential, no selective disclosure, no ZKP.
  * **BBS+:** Supports selective disclosure, there is not yet a ZKP revocation capability, ZKP predicates are theoretically possible
* **Plain Json**, no support for ZKP neither selective disclosure. It is the format currently used by Atala PRISM.

For the first release we will implement plain Json. On future releases we will consider supporting additional formats.

## Layer 4: UI/UX

The last layer is about user experience, UI design and additional functionalities like:
* Wallet backup/restore
* Internationalization 
* Mobile application UI/UX
