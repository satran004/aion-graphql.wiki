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

## How to write GraphQL Queries
-----------------------------
## 1. Query 
 query listtxn {  
   txnApi {  
     transactions(limit: 5) {  
       from  
       to  
       value  
      txHash  
       blockNumber  
     }  
   }  
 }  
## 2. Mutation query

mutation unlock {  
  walletApi {  
    unlockAccount(accountAddress: "0x...", passphrase: "", duration: 360)  
  }  
}  
## 3. Subscription 

subscription {  
  registerEvents(
     contractAddres: "0x..."
     events: [...]
     ...
  }
}  

For detail api, visit this [link](https://satran004.github.io/aion-graphql-docs/).
