# Contracts

<p align="center">
  <img src="https://hspace.app/assets/about_text_background-7d38b25b0fd9a50eb5eaf96564ff1718de35b9587852efe7c041f2a25e2dec5c.png" height=300 />
</p>

Storage contracts are one of the most significant safety features on the Hyperspace network. The contracts make it possible to interact safely with otherwise unknown hosts. Unlike traditional contracts, these contracts are cryptographically enforced by a blockchain, which means there is no legal paperwork, no jurisdiction conflicts, and no lawsuits. 

The most important part of Hyperspace storage contracts is the host collateral. When a contract is formed, the renter puts money into the contract to pay the host. The host **also** puts money into the contract, money which will be forfeit if the host loses the data. The host cannot leave the contract early - if they agree to store the data for 12 weeks they must hold the data for the full 12 weeks or face penalties. This financial incentive makes it easy for renters to do business with unknown hosts.

These contracts are also host friendly. The renter must put the money into the contract up-front. If the host stores the data for the agreed upon time, the host is guaranteed to get paid, even if the renter changes her mind about payment.
> Sourced from https://siawiki.tech/renter/contracts

### Creating Contracts 

Contracts are a separate type of transaction on the blockchain. This is an example of a contract being created on the blockchain: [Hyperspace Explorer](https://hyperstats.info/navigator?search=5c113e28dc4b8304618c7614ea7094927cd2c4b740e953abae2970fdf38cc808)

  `Hyperspace Inputs`
  ```
  Parent ID 72a21a12d5d412a61a635b3297d9f8504afa3a979b50c73fe8da0c4968fcee66
  Address   4a1ff60414579696c03353f5bab6a615c5bf72d79eb312c7130917ff75de1639241ca3b0ac3e
  Value     13.33 SPACE
  
  Parent ID 0c88d8a966d9f85a01eaf26d9d40854e68962cedee238d7150ec0427d92784e1
  Address   169afea2ee463cd0f8bf75d3ce52d22c1aa546f3a758474193d3cb73cddafe80514fb28df3a7
  Value     12.97 SPACE
  ```
  `File Contracts`
  ```
  ID               5c113e28dc4b8304618c7614ea7094927cd2c4b740e953abae2970fdf38cc808
  File Size        0 bytes
  File Merkle Root 0000000000000000000000000000000000000000000000000000000000000000
  Payout           13.27 siacoins
  Revision Number  0
  ```
This transaction has two coin inputs and, instead of a regular coin output, it outputs a file contract. The first input is the host putting up collateral money as a guarantee that data will not be lost, and the second input is the renter allocating money to spend on uploads, downloads, and storage. When the host fails to deliver a promise, their collateral will be voided and the host will suffer financial loss.

The host and the renter worked together to create a transaction, and signed it together. The finances in this contract can now be dynamically allocated to the host as the renter uploads, downloads, and stores content.

All unspent renter's money will be returned to him when the contract ends. On the other hand, if the money is entirely spent, the renter cannot upload / download / store anything until he forms a new contract.

The next interesting thing about this contract is that, like most contracts on Hyperspace, it starts at `0 bytes` and with an empty Merkle Root. And there is also a Revision Number that is set to `0`. Data is uploaded to the contract `4MB` at a time. Each time that data is uploaded, the Merkle root changes, the revision number is increased, and the money stored in the contract is moved from the renter to the host. 

So, for the duration of the contract, money is moved around inside the contract, and not on the blockchain. When the contract ends, the totals are committed to the blockchain, and that's when the renter pays and the host gets her revenue and collateral back. 
> Sourced from https://siawiki.tech/renter/contracts

### Revisions

File contract revisions in Hyperspace work much like payment channels in Bitcoin. All communication between a renter and a host is billed in a revision, which is essentially like a transaction that doesn't get logged in the blockchain. It allows for many transactions to be performed securely and instantly between two parties (in this case, the renter and the host) without ever needing to show the intermediate transactions to the blockchain. The only transactions that need to be shown to the blockchain are the setup transaction (which is the initial file contract) and the final revision (typically broadcast a few hours before the host performs the storage proof).

Each file contract revision has a revision number. If there is already a revision on the blockchain, a newly broadcast revision will only be accepted if the new revision has a higher revision number. If it is accepted, the new revision will entirely replace the old revision.

Using this method, once a renter and a host have set up a contract with each other, they can make instantly secure transactions hundreds of times per second. A single file contract can store a virtually unlimited amount of data (trillions of terabytes), meaning the real limit of the contract is almost always defined by how much storage the host actually has.
> Sourced from https://siawiki.tech/renter/contracts

### Storage Proofs

A few hours before the contract expires, the host will post the final revision to the file contract. Typically up to this point the on-blockchain contract will say `0 bytes`. (If the host ever goes offline, the renter will post the most recent revision, ensuring that the host is properly penalized for losing data). Once the revision has been posted, every data transaction performed between the renter and the host will be accounted for in a single small blockchain transaction.

The contract will then expire, and the host will have a small window of time (typically 24 hours, but often shorter) to prove that they still have the data. This is the storage proof. If the proof appears on the chain within this time, the host is paid. If the proof does not appear within this window, the host is penalized.

The proof itself is performed using the file size and the Merkle root. The file as seen by the blockchain consists of a bunch of tiny `64 byte` data segments. The blockchain will pick one at random (using the hash of the block prior to the contract expiration) and require the host to show the blockchain the data in that segment, alongside a Merkle tree proof that the data is in the Merkle root of the file. This is a probabilistic proof, requiring the host only to reveal a tiny bit of data. The host has no control over which piece of data she is required to reveal.

<p align="center">
  <img src="https://en.bitcoinwiki.org/upload/en/images/thumb/9/95/Hash_Tree.svg/500px-Hash_Tree.svg.png" />
</p>

If the host tries to cheat, there is a chance that the blockchain will select a piece of data that the host doesn't have, and the host will fail to provide the storage proof. Because the host will lose collateral as well as revenue, this is a bad deal for the host. Storing half the data means there is a 50% chance that the host will receive no revenue at all and forfeit all collateral. It is much cheaper (in the long run) for the host to store all of the data than to try to cheat. The expected financial benefit to cheating is always negative, as long as the host has put up collateral.
> Sourced from https://siawiki.tech/renter/contracts

<p align="center">
  <img src="https://hspace.app/assets/about_image_privacy-d848d71302081ef5384e33342c249cf984a9ad7c96fdb1efad43160e5577c2c4.png" height=400 />
</p>