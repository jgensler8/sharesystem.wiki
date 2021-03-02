Note: ShareSystem is not a DeFi project and acts more like a centrally manage application using Solana as the database.

# Motivation

# Architecture

# What is Working

* integration test suite that details the order of most operations. Note that this requires the `solana-test-validator` to be running locally. see: [./src/lib/lib.integration.test.tsx](https://github.com/jgensler8/sharesystem/blob/master/src/lib/lib.integration.test.tsx) for more details.
* some parts of the UI when using a local `solana-test-validator`

# Unfinished Parts

## MVP

* claim and trust value calculation (would require listing accounts in the Resource contract's database and then passing all as args to the `claim` instruction)

## Extra features: "Bounty" contracts and Off-Chain data

I actually spent most of the hackathon reasearching how to run key validation algorithms inside of the BPF virtual machine. Initially, I tried porting the [ring](https://github.com/briansmith/ring) library but struggled due to some C code dependencies. I eventually looked into the dalek-cryptography libraries (which are already used in the solana project) and soon found that the algorithms would too great of a change on the Solana side to implement: see https://gist.github.com/jgensler8/ded6fef052a028c4db4c112e80a4833c for more details. With this knowledge, I then understood why the `Secp256k1` Program is "built in" (kind of like a standard library" at the program layer).

# Deployment

Unfortunately, I can't deploy to devnet due to insufficient funding (even though airdrops seem to work!)

The production website will be deployed to https://sharesystem.app/ . An intermediate deployment using some mock data is available at https://sharesystem-18be0.web.app/app