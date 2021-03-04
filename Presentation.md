Note: ShareSystem is not a DeFi project and acts more like a centrally manage application using Solana as the database.

https://sharesystem.app/learn

# Motivation

While some systems exist in the United States for sharing food and shelter, these systems are usually in place for those in dire circumstances and aren't used by others in their day-to-day lives. ShareSystem aims to track and distribute these resources using participation and recording off-chain data to the best of its abilities ("best-effort").

# Architecture

There are two types of programs that are deployed:
* Search Engine: used to find and register Resources
* Resource: used to record data points, intents, challenges, and claims

Both contracts have a "database" Account that is used to persist state information.

The Search Engine program is owned and maintained by the ShareSystem team. The Resource programs are deployed and owned by the Resource Owners.

## Usage

There are two types of constituents in the ShareSystem ecosystem: Resource Owners and Recipients.

The usage of the system is as follows:

1. A Resource Owner deploys a Resource contract with corresponding database
2. The Resource Owner registers this contract with the Search Engine
3. A Recipient uses the Search Engine to find resources near them. They use the "intent" feature to signal that they wish to receive a share of the resources later.
4. Over some time, Resource Instances are recorded to the Resource contract. Anyone can submit data. Unfortunately, there isn't yet a ranking or certainty score nor is there a economic incentive for recording the "correct" number of resources. There are some details later in the document that can help increase certainty in the data.
5.
    * Eventually, the Resource Owner will decide that it is time for distribution. After a resource has moved into distribution, no more `intents` can be submitted. The number of resources is finalized and each recipient can eventually take their equal share of the final number.
    * All Recipients have a Trust Table that is a store in an Account owned by the Search Engine. The Trust Table includes the accounts you trust along with a Trust Value. Each value in the trust table is a number between 1 and 100 and the total trust that a table can contain is 100. Recipients can only claim resources if their Total Trust Score is above a threshold set by the Resource Owner. The trust score is calculated as `trust from Resource Owner to Recipient` * `sum of all "accepted" outbound trust from other Recipients to the "current" Recipient`. You can only receive resources if people trust you and and other's can only receive resources if you trust them. All recipients need to be trusted by the Resource Owner. There may be way in the future for the Resource Owner's trust table to be automated based on a series of checks.
    * After the resource has moved to distribution, Recipients can "Challenge" one another. This challenge is used to enable the trust score between particular members. Example: Person A challenges Person B. If Person B accepts the challenge, Person A's trust score increases by the trust value of `B -> A * ResourceOwner -> A`.
6. Eventually, enough challenges should be accepted to pass the threshold defined in the Resource. The Recipient is then allowed to claim the resource and this should happen around when the Recipient physically acquires the resources.

# What is Working

* integration test suite that details the order of most operations. Note that this requires the `solana-test-validator` to be running locally. see: [./src/lib/lib.integration.test.tsx](https://github.com/jgensler8/sharesystem/blob/master/src/lib/lib.integration.test.tsx) for more details.
* some parts of the UI when using a local `solana-test-validator`

# Unfinished Parts

* claim and trust value calculation (would require listing accounts in the Resource contract's database and then passing all as args to the `claim` instruction)

## Extra features: "Bounty" contracts and Off-Chain data

I actually spent most of the hackathon researching how to run key validation algorithms inside of the BPF virtual machine. Initially, I tried porting the [ring](https://github.com/briansmith/ring) library but struggled due to some C code dependencies. I eventually looked into the dalek-cryptography libraries (which are already used in the solana project) and soon found that the algorithms would too great of a change on the Solana side to implement: see https://gist.github.com/jgensler8/ded6fef052a028c4db4c112e80a4833c for more details. With this knowledge, I then understood why the `Secp256k1` Program is "built in" (kind of like a standard library" at the program layer).

Ideally, Resource Owner's can create "bounty" contracts to acquire data from off chain. The bounty contract has the following:
* HTTP request
* Public Certificate
* valid time start and valid time end
* bounty worth (either in $SOL or some other minted token)
* maybe a nonce

While the HTTP request can contain pretty much anything, the HTTP response should contain the following:
* the request
* the time on the server side
* maybe the nonce from above

As long as the contract can verify that the response and signature provided are from owner of the Private Key, any contract can asynchronously acquire data from off-chain.

The particular contract I would like to implement is one that calls out to the Helium network. The Helium network's blockchain has a "Challenge" transaction that was originally used to prove that a hotspot is providing wireless coverage. It would be nice to use this transaction to issue asynchronous requests to gate if a ShareSystem instruction should proceed or not. For example, registering a Resource in the Search Engine might require you to pass a Challenge transaction asserting that some associated device is where you wish to register. This device could later be used for Challenge requests against Recipients when attempting to submit challenges or claim resources.

# Deployment

Unfortunately, I can't deploy to `devnet` due to insufficient funding even though airdrops seem to work...

The production website is deployed to https://sharesystem.app/ and is currently using Mock data to simulate some of the look and feel.
