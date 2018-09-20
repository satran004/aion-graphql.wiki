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

`query {` 

  `txnApi {`

    `transactions(limit: 5) {`

      `from`

      `to`

      `value`

      `txHash`

      `blockNumber`

    `}`

  `}`

`}`

## 2. Mutation query
`mutation {`
  `walletApi {`
    `unlockAccount(`
        `address: "a0c0cc973a306d31320fe72cad62afaa799d076bbd492ca4d5d5d941adfa12a9"`
        `passphrase: "xxxx"`
        `duration: 360`
    `) `
  `}`
`}`
## 3. Subscription 
subscription {
    registerEvent(
       contractAddress: "0x..."
       abi: "{...}"
       events: ["..."]
       ...
    )
}

## Sample Queries

query accounts {
  walletApi {
    accounts
  }
}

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

query transaction {
  txnApi{
  transaction(txHash:"35c72fcfcc2c1b73e5124c577c74e5ea6073805156331ab6f9b970006c5d2200") {
    to
    from
    value
    data
    contract

  }
}}

mutation unlock {
  walletApi {
    unlockAccount(accountAddress: "a0c0cc973a306d31320fe72cad62afaa799d076bbd492ca4d5d5d941adfa12a9", passphrase: "", duration: 360)
  }
}

mutation lock {
  walletApi {
    unlockAccount(accountAddress: "a0c0cc973a306d31320fe72cad62afaa799d076bbd492ca4d5d5d941adfa12a9", passphrase: "", duration: 360)
  }
}

mutation compile {
  txnApi {
    compile(code: "contract Mortal { /* Define variable owner of the type address */ address owner; /* This function is executed at initialization and sets the owner of the contract */ function Mortal() { owner = msg.sender; } /* Function to recover the funds on the contract */ function kill() { if (msg.sender == owner) selfdestruct(owner); } } contract Greeter is Mortal { /* Define variable greeting of the type string */ string greeting; /* This runs when the contract is executed */ function Greeter(string _greeting) public { greeting = _greeting; } /* Main function */ function greet() constant returns (string) { return greeting; } }")
  }
}

mutation compilePersonnel {
  txnApi {
    compile(code: "contract Personnel { address public owner; modifier onlyOwner() { require(msg.sender == owner); _;} mapping(bytes32 => address) private userList; /** 3 LSB bits for each privilege type */ mapping(address => bytes1) private userPrivilege; function Personnel(){ owner = msg.sender; } event UserAdded(string _stamp); event AddressAdded(address indexed _addr); function getUserAddress(string _stamp) constant returns (address){ return userList[sha3(_stamp)]; } function addUser(string _stamp, address _addr, bytes1 _userPrivilege) onlyOwner{ userList[sha3(_stamp)] = _addr; userPrivilege[_addr] = _userPrivilege; UserAdded(_stamp); } function addAddress(string _stamp, address _addr) onlyOwner{ userList[sha3(_stamp)] = _addr; AddressAdded(_addr); } }")

    }
}

mutation contractDeploy {
  txnApi {
    contractDeploy(contractDeploy: {code: "contract Mortal { /* Define variable owner of the type address */ address owner; /* This function is executed at initialization and sets the owner of the contract */ function Mortal() { owner = msg.sender; } /* Function to recover the funds on the contract */ function kill() { if (msg.sender == owner) selfdestruct(owner); } } contract Greeter is Mortal { /* Define variable greeting of the type string */ string greeting; /* This runs when the contract is executed */ function Greeter(string _greeting) public { greeting = _greeting; } /* Main function */ function greet() constant returns (string) { return greeting; } }", data: "", from: "a0c0cc973a306d31320fe72cad62afaa799d076bbd492ca4d5d5d941adfa12a9", nrgLimit: 1000000, nrgPrice: 10000000000, value: 0}) {
      address
      txId
    }
  }
}

query estimateNrg {
  txnApi {
    estimateNrgByTxArgs(txArgs: {data: "0x605060405234156100105760006000fd5b5b3360006000508282909180600101839055555050505b61002c565b60998061003a6000396000f30060506040526000356c01000000000000000000000000900463ffffffff16806341c0e1b514603157602b565b60006000fd5b3415603c5760006000fd5b60426044565b005b600060005080600101549054339091149190141615606a57600060005080600101549054ff5b5b5600a165627a7a723058202d8ae54df479ab4cc3936d3e0ff769eca1c5ca09bc2e9c313c6204f4547fb61c0029", from: "a0c0cc973a306d31320fe72cad62afaa799d076bbd492ca4d5d5d941adfa12a9", to: "a0c0cc973a306d31320fe72cad62afaa799d076bbd492ca4d5d5d941adfa12a9"})
  }
}

mutation eventDeregister {
  txnApi {
    eventDeregister(evts: ["testddtt", "test1tt"], address: "a0c0cc973a306d31320fe72cad62afaa799d076bbd492ca4d5d5d941adfa12a9")
  }
}

mutation eventRegister {
  txnApi {
    eventRegister(evts: ["testdd", "test1"], eventFilter: {addresses: ["a0c0cc973a306d31320fe72cad62afaa799d076bbd492ca4d5d5d941adfa12a9"], fromBlock: "960999", toBlock: "1000000", topics: ["test", "tt"]}, address: "a0c0cc973a306d31320fe72cad62afaa799d076bbd492ca4d5d5d941adfa12a9")
  }
}

query code {
  txnApi {
    code(blockNumber: 400, address: "a02b815c7a8c442f9a47955da408da0bf8fb4b8f7240b2b4f126ce289cd24db9")
  }
}

mutation sendTransaction {
  txnApi {
    sendTransaction(txArgs: {
      from: "a0c0cc973a306d31320fe72cad62afaa799d076bbd492ca4d5d5d941adfa12a9",
      to: "a09194126e06f41d86d0cf1e2b6c9f9713d30e0c9ad16908003fc17ab115ed0f",
      value: 40000}) {
      status
      msgHash
      txHash
      txResult
      txDeploy
      error
    }
  }
}

query txReceipt {
  txnApi {
    txReceipt(txnHash: "35c72fcfcc2c1b73e5124c577c74e5ea6073805156331ab6f9b970006c5d2200") {
      blockNumber
      blockHash
      from
      to
      nrgConsumed
      contractAddress

    }
  }
}


mutation createGreetContractFromSource {
  contractApi {
    createMultiContractsFromSource(
      source:"contract Mortal { /* Define variable owner of the type address */ address owner; /* This function is executed at initialization and sets the owner of the contract */ function Mortal() { owner = msg.sender; } /* Function to recover the funds on the contract */ function kill() { if (msg.sender == owner) selfdestruct(owner); } } contract Greeter is Mortal { /* Define variable greeting of the type string */ string greeting; bytes32 constant _bytes = \"cryptopus.co Medium\"; /* This runs when the contract is executed */ function Greeter(string greet) public { greeting = greet; } /* Main function */ function greet() constant returns (string, bool, bytes32, uint[]) { uint[] memory a = new uint[](3); a[0] = 1; a[1] = 2; a[2] = 3; return (greeting, true, _bytes, a); } }"
      from: "a0c0cc973a306d31320fe72cad62afaa799d076bbd492ca4d5d5d941adfa12a9"
      value: 20000,
      constructorArgsList: [
        {
        	contractName: "Mortal",
          params: [ ]
        },
        {
          contractName: "Greeter",
          params: [
             {
               type: _string
               value:"Hello GraphQL"
             }
          ]
        }
      ]
    ) {
      contractName
      contractAddress
      from
      deployTxId
      encodedData
      abiDefToString
      abiDefinition {
        anonymous
        constant
        name
        payable
        type
        inputs {
          name
          paramLengths
          type
          indexed
        }
        outputs {
          name
          paramLengths
          type
          indexed
        }
      }
      source
      code
      compilerOptions
      compilerVersion
      developerDoc
      languageVersion
      userDoc
    }
  }
}

query callGreet {
  contractApi {
    call(
      from: "a0682911b79cb2a6ed8bfa6b962fe2b66cb86e0f51b04bba9a705815be58fd6f",
      contractAddress:"a0b6f8a6a0f3e5419b97c9fab1c197fde18998ed84958168a935dc8b1b573ef8",
      abi: "[{\"outputs\":[],\"constant\":false,\"payable\":false,\"inputs\":[],\"name\":\"kill\",\"type\":\"function\"},{\"outputs\":[{\"name\":\"\",\"type\":\"string\"},{\"name\":\"\",\"type\":\"bool\"},{\"name\":\"\",\"type\":\"bytes32\"},{\"name\":\"\",\"type\":\"uint128[]\"}],\"constant\":true,\"payable\":false,\"inputs\":[],\"name\":\"greet\",\"type\":\"function\"},{\"outputs\":[],\"payable\":false,\"inputs\":[{\"name\":\"greet\",\"type\":\"string\"}],\"name\":\"\",\"type\":\"constructor\"}]"
      function: {
        name:"greet",
        outputs: [
          {
            type: _string
            encoding: "BASE64"
          },
          {
            type: _bool
          },
          {
            type: _bytes
            encoding: "HEX"
           
          }, {
            type: _int
          }
  
        ]
      }
    ) {
      data
      constant
      txHash
      status
      msgHash
      error
    }
  }
}













 