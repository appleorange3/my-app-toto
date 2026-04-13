# Integration Map

How components connect and what data flows between them.

### Erc721-stylus --> Frontend-scaffold

- **Source**: Erc721-stylus (`f181dfda`)
  - Output ports: NFT Contract (contract)
- **Target**: Frontend-scaffold (`93cfcf56`)
  - Input ports: Contract ABI (contract), Network Config (config)

### Frontend-scaffold --> Wallet-auth

- **Source**: Frontend-scaffold (`93cfcf56`)
  - Output ports: App Context (config)
- **Target**: Wallet-auth (`4c83e2ab`)
  
