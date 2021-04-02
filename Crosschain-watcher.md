---
kip: 1
title: Crosschain watcher
author: 
type: Standards Track
category: Core
status: Draft
created: April 1st, 2021
---

## Simple Summary

A standard interface for tokens.

## Abstract

This KIP enables KardiaChain dual nodes to watch events emitted by smart contracts which are deployed on other blockchains. The old dual node infrastructure requires a `BaseAccount` for each node to execute crosschain transactions. We are planning to build a decentralized, crosschain communication method by deploying smart contracts in other chains and provide a watch-and-vote mechanism between dual node validators. 

The following standard allows for the implementation of a standard API for tokens within smart contracts.
This standard provides basic functionality to transfer tokens, as well as allow tokens to be approved so they can be spent by another on-chain third party.

## Motivation

In order to provide flexibility for other blockchains to join KardiaChain, especially EVM-compatible ones, we need a skeleton of a 3rd-party service for ease of implementation. 

## Specification

In general, the crosschain watcher includes of two core components:
1. Dual smart contracts deployed on the target chain: 

2. A target chain (light)node is dialed from the KardiaChain dual node:

## Implementation

## History

Historical links related to this standard:

- Original proposal from Vitalik Buterin: https://github.com/ethereum/wiki/wiki/Standardized_Contract_APIs/499c882f3ec123537fc2fccd57eaa29e6032fe4a
- Reddit discussion: https://www.reddit.com/r/ethereum/comments/3n8fkn/lets_talk_about_the_coin_standard/
- Original Issue #20: https://github.com/ethereum/EIPs/issues/20



## Copyright
Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
