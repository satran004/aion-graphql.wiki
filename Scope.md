The release plan is divided into two major milestones.

* Milestone-1: All read operations
* Milestore-2: Write operations

## Milestone - 1

### Common Tasks:
1. Connection Pool for RPC connection to Aion Kernel
2. External Config file support
3. Logger implementation
4. Unit Tests

| Task # | Description    | Status |
| -------|----------------|--------|
| 1  | Connection Pool support      | Done    |
| 2  | External Config file support | In Progress|
| 3  | Logger implementation        | In Progress | 
| 4  | Unit Tests                   |             |             

### GraphQL Read Api

1. Admin / Block api
     * Blocks with pagination support  
     * Block details by hash
     * Block details by number
     * Get latest block

  Block info can contain transaction details based on client's request.

2. Transactions Api
     * Get Transaction by hash
     * Get Transactions by block
     * Get Transactions with pagination support
     * Get Transactions of an account / address (Pagination support)
     * Total count of transactions of an address

3. Address
     * Get Balance of a given address
     * Get Balance of a given address at certain block number
     * Get Nonce of an account address at the latest block number

4. Node
     * Get active nodes
     * Get peer count
     * Get static nodes
     * Get Sync Info

## Milestone-2 : Mutable Operations

1. Account
     * Account Create
     * Account Export
     
2. Transaction
     * Post singed transaction

3. Contract
     * Compile Contract from source
     * Get contract at an address
     * Deploy Contract
     * Call contract methods
      







