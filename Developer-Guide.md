# Overview
Aion GraphQL project provides a GraphQL api layer for Aion blockchain. It is using Aion Java api internally.

The GraphQL apis are categorized into three categories

**1. Query**  - All read-only operations

**2. Mutation** - Operations which change the state in the blockchain

**3. Subscription** - Provides GraphQL subscription support for events. Example: Contract events. This apis can be called through websocket.

### The list of supported apis 
* txnApi
* adminApi
* chainApi
* netApi
* walletApi
* contractApi

Some additional helper apis which use above apis:
* blockApi   
* accountApi

## 1. Query Apis - Examples






 