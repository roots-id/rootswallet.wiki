# RootsWallet Implementation Proposal – DRAFT

**Version History:**  

| Version | Editor        | Changes       |
|---------|---------------|---------------|
|1.0      |Esteban Garcia | Initial Draft |

This is an implementation proposal for RootsWallet, inspired on the ToIP layer model and Aries Interoperability Profiles.  

Note: Aries wallets have the concept of Agent/Controller where the Agent is a cloud entity, and the controller can be a mobile/desktop/browser application. Our implementation will have the agent and the controller fused together and we will call this entity wallet. 

## Layer 1: Utilities and Ledger Interface 

The lowest layer is about DIDs, DID methods, Credentials primitive operations and storage. The initial proposal is to use did:prism for credential related operations, interaction with the ledger, and did:peer to establish peer-to-peer wallet communication. 
Under this assumption the following functionality must be developed:
* **DID method operations for did prism:** Create, Update, Deactivate and Publish
* **DID method operations for did peer:** Create, Update and Deactivate
* **Credential operations (only for prism):** Isuue, Revoke and Verify
* **Key management service (KMS):** Ideally all information stored in the wallet is encrypted at rest, some exceptions may apply when a value needs to be queried with a ‘like’ type of expression. KMS service will handle the encryption of wallet data before it is stored on the local database. The keys for the KMS service should be secured with biometric capabilities on the device.  

* **Wallet data**: a wallet is a repository of identity related information; we have identified the following storage objects that need to be stored and managed by the wallet:
  * **Credential:** Claims, proofs, and operation hashes
  * **DID Data:** DID (URI), key paths, key pairs, and operation hashes
  * **Seed**

## Layer 2: DIDComm peer to peer Protocol

The second layer is about wallet-to-wallet communication, here we only care about sending messages between wallets without worrying about the content. The target is to use DIDComm v2 for our implementation.  The goal for this layer is the implementation of the following protocols: 

* **Out-of-band Protocol:** Is the protocol to initialize a secure communication connection. This is done by presenting an invitation (QR Code, url, or json file) that includes, in plain text, a public key and a service endpoint. The invitee can use the public key to send encrypted data to the inviter through the service endpoint. (https://github.com/hyperledger/aries-rfcs/tree/bed4989dd6517f7a9de3696800e57e4c6ef49231/features/0434-outofband) 

* **DID Exchange Protocol:** this protocol is about establishing a pairwise connection between wallets. It happens after the out-of-band invitation has been accepted.  The outcome is an exchange of DIDs and DIDDocs between the parties that later can be used for async communication. (https://github.com/hyperledger/aries-rfcs/tree/b3a3942ef052039e73cd23d847f42947f8287da2/features/0023-did-exchange) 

* **Storage**: Layer 2 creates a need to store more data, namely a directory of DID Connections and a Protocol State Machine. By the async nature and potentially long reply times of DIDComm we believe is better to handle the protocol states on a db.

## Layer 3: Data Exchange Protocols

This layer is about managing the negotiations required to perform higher level transactions. Here we deal with pre-defined protocols the participants need to follow to achieve a goal. Our target contemplates the implementation of:     
* **Issue Credential Protocol** (https://github.com/hyperledger/aries-rfcs/tree/b3a3942ef052039e73cd23d847f42947f8287da2/features/0453-issue-credential-v2) 
* **Present Proof Protocol** (https://github.com/hyperledger/aries-rfcs/tree/b3a3942ef052039e73cd23d847f42947f8287da2/features/0454-present-proof-v2) 

## Layer 4: UI/UX

The last layer is about user experience, UI design and additional functionality like:
* Wallet backup/restore
* Internationalization 
* Mobile application UI
