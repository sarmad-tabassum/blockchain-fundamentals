# Bitcoin Transaction Flow

A Bitcoin transaction works through the following process:

1. **Sender:** Creates a transaction using a Bitcoin wallet.
2. **Digital Signature:** The wallet signs the transaction using the sender's private key.
3. **Broadcast:** The transaction is shared with the Bitcoin network.
4. **Nodes:** Nodes verify the transaction and check its validity.
5. **Miners:** Miners select valid transactions and create a candidate block.
6. **Proof of Work:** Miners perform computational work to propose a valid block.
7. **Block Verification:** Other nodes verify the proposed block.
8. **Confirmation:** The valid block is added to the blockchain, and the transaction gets its first confirmation.

## Simple Flow

```text
Bitcoin Wallet
      |
      v
Create Transaction
      |
      v
Sign Transaction
      |
      v
Broadcast to Network
      |
      v
Nodes Verify
      |
      v
Miners Create Block
      |
      v
Proof of Work
      |
      v
Block Verification
      |
      v
Blockchain Confirmation
```

## Final Note

Nodes verify transactions and blocks, while miners perform mining activities to propose new blocks. Both help maintain the Bitcoin network.
