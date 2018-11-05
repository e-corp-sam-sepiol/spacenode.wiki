<p align="center">
  <img src="https://hspace.app/assets/front_page_key_image-5a470a8b8457728d34904f3f99f0f28f43e254ceed9743f73566bd2a52df3da5.png" width="300" height="300" />
</p>

## What is Hyperspace?
> Hyperspace is a fork of Sia, a network of decentralized storage created by Nebulous Labs. Using a peer-to-peer decentralized network, it creates a marketplace of cloud storage where some users act as hosts that offer free space in their disks and other users act as renters that pay for using that storage space. 

> Sourced from https://siawiki.tech/about/introduction_to_sia

## [Hyperspace Emerging In The Decentralized Storage Marketplace](https://thebitcoinmag.com/2922-2/2922/)
### Origins of Hyperspace

>Mark developed an interest in Sia in 2017 and made a number of code contributions to the project during that year.  He had some interest in contributing to further potential changes and with that, some ideas related to it which could potentially enable a business.

>He had a couple of concerns with regard to contributing code.  Firstly, he felt that some of his ideas may not be interpreted by the Sia team as compatible.  Secondly, even in the event that they were deemed to be compatible, merging any contributed code may take an inordinately long time.

>Mark explains that Nebulous – the Sia development team – has a very high standard of code and rightly so.  However, it means sometimes that merges from external contributors into their codebase are very slow.  That led to his initial thoughts about forking away from the network.

>January rolled around and with that, the controversy emerged surrounding Bitmain – who launched a miner compatible with Sia with very little in the way of notice.  Nebulous had involved themselves in mining through a wholly owned subsidiary company – Obelisk.  With the launch of Bitmain’s Antminer, Obelisk machines became obsolete.  With that, the investment that had been made in developing the Obelisk miner and the revenue stream from sales and use of those machines for mining disappeared.

>A debate emerged within the Sia community about whether it was necessary to fork the network to exclude Bitmain’s Antminer.  Mark felt that it seemed inevitable that Nebulous would decide to fork the network and exclude that specific ASIC miner.  Similarly, he felt that this would lead to disagreement within the Sia community – resulting in a fork away from the main project.

>Given that he already had an interest in implementing changes via code contributions, it seemed logical to him that this would be the ideal opportunity to implement those changes.  If there was going to be a fork, he felt he may as well be the one to be involved in it.

>Mark explains "I kind of relished this idea where we can be the Litecoin to their Bitcoin and we can do more experimental stuff as a new chain and not go as slowly perhaps.”

>The team consists of Mark, a former Stanford computer science graduate and former Xaomi software engineer Wang Chao whom he knew from involvement within the Sia community.  Other than the two core developers, another person helps them out with design as needed.  Furthermore, a community is starting to develop around the project – resulting in code contributions from HyperStats and others.  The project is based out of Shanghai, China. 

>As per the nature of a fork, the project has benefited from the bulk of the source-code that it inherited from the Sia network.  Whilst only a short time has passed since that fork, the project has already differentiated itself from Sia.

>Mark points out that between January and July of this year, one contribution has been developed which he believes will benefit both Sia and Hyperspace.  He explains that one major reason why nobody had previously forked away from the Sia project was due to the fact that there was little in the way of open source mining pools.  Previous contributors had coded the stratum part of the open source mining pool but not the front end, not the payout code.

>In terms of differences between the two projects, Hyperspace have implemented a new type of atomic swap between it and Sia.  The mechanism that facilitates this incorporates schnorr signature aggregation resulting in scriptless atomic swaps.  With an atomic swap between Bitcoin and Litecoin, It’s easy to tell that there’s an atomic swap going on.  With the atomic swap implemented by Hyperspace, it just looks like any other transaction giving it a distinct advantage in terms of privacy.

>Mark explains that it brings additional advantages:

>“What’s neat about that is that it’s actually a very similar technique to something that Blockstream has developed called MuSig.  This concerns schnorr signature aggregation for transactions, it’s about shrinking transaction size on the blockchain.  That is a technology that we will be forking to implement over the next couple of months”.

>Hyperspace are primarily interested in implementing MuSig as it will lead to a reduction in the size of the blockchain as it grows.  Syncing a full node takes a long time and eats into disk space.  Any means that can reduce the overall size of the blockchain lessens this burden.

>Another point of differentiation between Hyperspace and Sia is light node support.  Hyperspace have just finished this upgrade and it means that their lightweight spv nodes will be able to run easily on mobile.  From it’s perspective, Hyperspace feels that people want light wallets due to usability.

>Newly forked projects are often more prone to security issues due to the initial size of the network.  Mark is mindful of a 51% attack.  He hopes that with the Sia fork, many ASIC miners will start to mine Hyperspace instead – thus increasing the hash rate.

>He also has an interest in implementing a feature which appears on the Hyperspace roadmap (and will feature in the whitepaper) as hypernodes.  This, he explains, is inspired to some degree by the Decred project.  It implicates a hybrid model where proof of work (PoW) provides for a certain degree of security whilst proof of stake (PoS) adds an additional layer.

`Source: https://thebitcoinmag.com/2922-2/2922/`

---------------------

Hyperspace is a trustless, decentralized platform built with the intention of allowing users to maintain control of their data. Unlike traditional cloud storage providers, the Hyperspace protocol is blind to what data is stored on it, and the design of Hyperspace contracts mean that price and duration of your storage agreement cannot change once locked in. You don't risk losing your data because a company decides it's objectionable, or because of an increase in price halfway through the storage term.

To date, Hyperspace is one of only a few storage platforms that is truly decentralized - there is no third party that has the ability to modify storage contracts or erase your data. All agreements are controlled between the renter, the host(s), the decentralized autonomous network, and the blockchain. Another benefit of Hyperspace is that it's significantly cheaper than traditional cloud-based storage solutions, but with comparable uptime and fault tolerance characteristics.

Hyperspace allows anyone with spare hard drive space to rent it out on the Hyperspace network. Anybody anywhere in the world can add their storage to the Hyperspace network, and get paid to do so. 

**_On the renter end, Hyperspace aims to be more consumer friendly than Sia, though the project is still in relatively early stages today._**

> Sourced from https://hyperspace.guide/learn/hyperspace

* **_SpaceCash_** - Space Cash is the fuel that powers the Hyperspace Cloud Storage network. Hosts earn Space Cash by renting out storage space and renters on the storage network pay Space Cash to hosts.
* **_How to Mine_** - Miners using specialized ASIC hardware for the Blake2b hashing algorithm can mine newly minted Space Cash at a number of pools: [Space Cash Mining Pools](https://hspace.app/mining)
* **_Development Fund_** - 90% of all newly minted Space Cash will go to the miners. The remaining 10% will go to the Hyperspace team. The Hyperspace team will use these tokens for funding of work related to the development of the project, such as software development, infrastructure, and awareness.
* **_Coin Supply_** - 3 billion Space Cash was generated before the network’s public launch for a founder’s reward, 600 million was generated in the genesis block for contributors to the Sia and Hyperspace ecosystems (as Hyperspace began as a fork of the Sia codebase), and another ~3.5 billion was generated as a 10:1 airdrop to holders of Siacoins. Additional Space Cash are generated via mining block rewards. Space Cash has a block time of 10 minutes and the first block of Space Cash upon public network launch had a block reward of 60,000. Each block thereafter has a block reward reduced by 0.2 Space Cash of the block prior until the block reward reaches 6,000 around September of 2023. After that, the block reward of Space Cash will be fixed at 6,000 indefinitely.
* **_Founder's Reward and Contributors' Airdrop_** - 3 billion of the total supply of roughly 16 billion Space Cash that will come into existence by September of 2023 have been mined by the initial developers of the Hyperspace network prior to the network’s public release. These tokens will not be sold until at least 3 years after the launch of the network and, at such a point in time in the future when they may be sold, their sale will be announced in advance and will occur in a regular manner over a lengthy period of time. Furthermore, 600 million Space Cash were created in the genesis block and distributed among 10 developers and 6 community contributors who expressed interest in actively participating in a contributors' airdrop. Each developer received 54 million Space Cash and each community contributor received 10 million Space Cash. Like the founder's reward, the contributor coins will be locked until block 157680 (~3 years from network launch).
> Sourced from https://hspace.app/space-cash

<p align="center">
  <img src="https://hspace.app/assets/space_cash_icon_coins-71faacbf05541633fc1101de6bc2ed11a50acfe7a8f5003926ec332bbb9cff16.png" width="200" height="200" />
</p>

## Blockchain
Hyperspace uses its own blockchain to store all token transactions, file contracts, the database of hosts and the proofs of storage hosts have to fulfill to demonstrate they are actually hosting the files. The blockchain also enforces the payments associated to the file contracts. 
> Sourced from https://siawiki.tech/about/introduction_to_sia

The blockchain is secured by the Proof of Work algorithm Blake2b, being miners rewarded with newly issued SpaceCash.

<p align="center">
  <img src="https://hspace.app/assets/space_cash_icon_future-c88a82d4edba1e9b81cf0e0b0aab67aeb7040c1fa71be24a09bc7e3a5013335f.png" width="200" height="200" />
</p>

## Features
* **_Low Cost_** - Hyperspace is the AirBnB for hard drive space. People all over the world who have extra hard drive space lying around can rent it out and earn Space Cash by being storage hosts. People looking for a place to store their data can easily upload it to the cloud through the Hyperspace app for a fraction of the price of traditional storage providers.
* **_Fast Transfers_** - Hosts on the Hyperspace Cloud Storage network are distributed all over the world. When you download a file through the Hyperspace app, you grab different pieces of the file from different hosts simultaneously, much like BitTorrent. This allows for blazingly fast transfer speeds.
* **_Privacy_** - All files stored on the Hyperspace Cloud Storage network are end-to-end encrypted. That means nobody, not even the hosts, can read the content unless you share your private key with them.
> Sourced from https://hspace.app/about