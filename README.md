# Assignment 01: Blockchain Fundamentals

## Introduction

Blockchain is a digital system that stores data in blocks. These blocks are connected to each other, and the data is shared across multiple computers called nodes.

Blockchain is decentralized, which means it does not depend on a single central authority.

## 1. How Does a Bitcoin Transaction Work?

A Bitcoin transaction follows these basic steps:

1. The sender opens their Bitcoin wallet.
2. The sender enters the receiver's address and Bitcoin amount.
3. The wallet signs the transaction using the sender's private key.
4. The transaction is sent to the Bitcoin network.
5. Nodes check whether the transaction is valid.
6. Miners select valid transactions and add them to a block.
7. Miners perform Proof of Work to propose a valid block.
8. Other nodes verify the block.
9. The block is added to the blockchain, and the transaction gets its first confirmation.

## 2. What Do Nodes Do?

Nodes are computers connected to the blockchain network.

Their main responsibilities are:

- Checking whether transactions are valid.
- Checking digital signatures.
- Checking that Bitcoin is not being spent twice.
- Verifying blocks.
- Rejecting invalid transactions and blocks.

## 3. What Do Miners Do?

Miners collect valid transactions and put them into a block.

They perform a process called Proof of Work to find a valid block hash. After finding it, they share the block with the network.

## 4. What Is Ethereum?

Ethereum is a blockchain platform like Bitcoin, but it also supports smart contracts.

A smart contract is a program stored on the blockchain that executes according to predefined rules.

Ethereum uses the Ethereum Virtual Machine (EVM) to execute smart contract bytecode.

## 5. Bitcoin vs Ethereum

| Bitcoin | Ethereum |
|---|---|
| Mainly used for digital payments. | Supports digital payments and smart contracts. |
| Uses the UTXO model. | Uses an account-based model. |
| Supports peer-to-peer transactions. | Supports DApps, NFTs and DeFi. |

## Conclusion

Bitcoin allows people to send digital money without a central authority. Ethereum extends blockchain technology by allowing developers to create and use smart contracts.

## References

- https://bitcoin.org/bitcoin.pdf
- https://ethereum.org/en/developers/docs/
