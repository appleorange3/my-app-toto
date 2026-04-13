# Architecture

## Dependency Graph

```mermaid
graph TD
  f181dfda["Erc721-stylus (erc721-stylus)"]
  93cfcf56["Frontend-scaffold (frontend-scaffold)"]
  4c83e2ab["Wallet-auth (wallet-auth)"]
  f181dfda --> 93cfcf56
  93cfcf56 --> 4c83e2ab
```

## Execution / Implementation Order

1. **Erc721-stylus** (`f181dfda`)
2. **Frontend-scaffold** (`93cfcf56`)
3. **Wallet-auth** (`4c83e2ab`)
