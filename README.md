# Blockchain File Registry

A blockchain-backed file registration and verification system that combines Ethereum, MongoDB GridFS, and a Node.js API.

When a file is submitted, the backend calculates its SHA-256 digest, stores the file in MongoDB GridFS, saves its metadata and a hashed access key, and records the digest plus storage reference in a Solidity smart contract. A file can later be re-verified by hashing it again and querying the contract.

> **Storage behavior:** the implemented API stores submitted files in MongoDB GridFS. The optional `backend/services/ipfs.js` module contains an Infura IPFS client, but it is not used by the current API routes.

## Features

- SHA-256 file fingerprinting
- Ethereum registration of file hashes and metadata
- MongoDB GridFS file storage
- Key-protected file downloads
- Public file verification by hash
- Contract-backed audit trail
- Express REST API with CORS support
- Hardhat deployment for local or Sepolia networks

## How It Works

```text
Client
  |
  | base64 file + metadata
  v
Express API
  |-- SHA-256 hash
  |-- MongoDB GridFS storage
  |-- random access key + SHA-256 key hash
  `-- Ethereum transaction
          |
          v
  FileRegistry smart contract
```

### Registration

1. The client sends the file and metadata to `POST /api/submit`.
2. The backend decodes the Base64 content and calculates a SHA-256 hash.
3. The original file bytes are stored in MongoDB GridFS under the `uploads` bucket.
4. A random 32-character hexadecimal access key is generated.
5. Only the SHA-256 hash of the access key is stored in MongoDB.
6. The backend sends `fileHash`, `gridFsId`, and JSON metadata to the smart contract.
7. The API returns the file hash, GridFS ID, transaction hash, database ID, and access key.

The access key is only returned by the submit response and can be reused until the MongoDB record is removed or changed. Store it securely: the backend cannot return the original key later.

### Verification

`POST /api/verify` hashes the submitted file and calls `verifyFile` on the contract. The contract returns whether the hash exists, the uploader address, registration timestamp, GridFS ID, and metadata.

### Protected Access

`POST /api/access` requires both the file hash and access key. It hashes the supplied key and compares it with the key hash stored in MongoDB. When the key matches, the file is streamed from GridFS.

## Project Structure

```text
.
├── backend/
│   ├── app.js                 # Express server entry point
│   ├── routes/api.js          # Submit, verify, access, and audit routes
│   ├── services/
│   │   ├── contract.js        # ethers contract calls
│   │   ├── db.js              # Mongoose connection and File model
│   │   ├── hash.js            # SHA-256 and access-key helpers
│   │   └── ipfs.js            # Optional, currently unused IPFS client
│   └── abi/FileRegistry.json  # Contract ABI used by the backend
├── smart_contract/
│   ├── contracts/FileRegistry.sol
│   ├── deploy.js
│   └── hardhat.config.js
├── frontend/                  # Reserved directory; no application exists yet
└── README.md
```

## Smart Contract

The `FileRegistry` contract in `smart_contract/contracts/FileRegistry.sol` provides:

| Function | Purpose |
| --- | --- |
| `logFileUpload(bytes32 fileHash, string gridFsId, string metadata)` | Registers a new file record |
| `verifyFile(bytes32 fileHash)` | Returns existence and registration details |
| `getAuditTrail()` | Returns all registered file hashes |

The contract rejects duplicate hashes through a `timestamp == 0` check and emits a `FileUploaded` event for each successful registration.

## Prerequisites

- Node.js 18 or newer
- npm
- MongoDB Atlas or a local MongoDB instance
- An Ethereum JSON-RPC endpoint
- A wallet private key funded for the deployment network
- MetaMask or another Ethereum client only if you extend the project with a wallet-enabled frontend

Sepolia is the default remote network in `smart_contract/hardhat.config.js`. Ganache is available as a local network at `http://127.0.0.1:8545`.

## Installation

From the repository root:

```bash
git clone <repository-url>
cd blockchain-file-registry
```

Install backend dependencies:

```bash
cd backend
npm install
```

Install smart-contract dependencies:

```bash
cd ../smart_contract
npm install
```

## Configuration

Create environment files locally and never commit private keys or credentials.

### Smart Contract

Create `smart_contract/.env`:

```dotenv
INFURA_ETH_URL=https://sepolia.infura.io/v3/<project-id>
PRIVATE_KEY=<deployer-private-key-without-0x>
```

For a local Ganache deployment, use:

```dotenv
INFURA_ETH_URL=http://127.0.0.1:8545
PRIVATE_KEY=<ganache-funded-private-key>
```

### Backend

Create `backend/.env`:

```dotenv
INFURA_ETH_URL=https://sepolia.infura.io/v3/<project-id>
PRIVATE_KEY=<backend-wallet-private-key-without-0x>
CONTRACT_ADDRESS=<deployed-contract-address>
MONGODB_URI=mongodb://127.0.0.1:27017/file_registry
PORT=3001
NODE_ENV=development
```

The backend wallet must be able to pay for `logFileUpload` transactions. All of the variables above are read during module initialization.

Optional IPFS variables are not required by the current API:

```dotenv
INFURA_IPFS_PROJECT_ID=<project-id>
INFURA_IPFS_PROJECT_SECRET=<project-secret>
```

If a private key or RPC credential is already exposed in a repository or deployment log, rotate it before running the application.

## Deployment

### Sepolia

```bash
cd smart_contract
npm run deploy
```

The command prints the deployed contract address. Copy it into `backend/.env` as `CONTRACT_ADDRESS`.

### Local Ganache

Start Ganache on `127.0.0.1:8545`, then run:

```bash
cd smart_contract
npm run deploy:local
```

Add the deployed address to `backend/.env`.

### Alternative Local Hardhat Network

Start an ephemeral Hardhat node:

```bash
cd smart_contract
npx hardhat node
```

In another terminal, deploy to Hardhat's built-in `localhost` network:

```bash
cd smart_contract
npx hardhat run deploy.js --network localhost
```

## Start the Backend

With MongoDB running and the contract address configured:

```bash
cd backend
npm start
```

The API listens on `http://localhost:3001` by default.

The repository does not currently contain a runnable React frontend under `frontend/` or `src/`. API requests can be sent directly with a client such as Postman, curl, or a future frontend.

## API Reference

Base URL: `http://localhost:3001/api`

### Register a File

```http
POST /api/submit
Content-Type: application/json
```

```json
{
  "user": {
    "email": "owner@example.com"
  },
  "file": {
    "filename": "example.pdf",
    "content": "<base64-encoded-file>"
  },
  "metadata": {
    "description": "Example document"
  }
}
```

Example success response:

```json
{
  "success": true,
  "fileHash": "<64-character-hex-sha256>",
  "gridFsId": "<mongodb-object-id>",
  "txHash": "<ethereum-transaction-hash>",
  "dbId": "<mongodb-document-id>",
  "accessKey": "<32-character-random-key>"
}
```

### Verify a File

```http
POST /api/verify
Content-Type: application/json
```

```json
{
  "file": {
    "content": "<base64-encoded-file>"
  }
}
```

Example registered response:

```json
{
  "exists": true,
  "uploader": "0x...",
  "timestamp": "1700000000",
  "gridFsId": "<mongodb-object-id>",
  "metadata": {
    "description": "Example document"
  }
}
```

### Access a Stored File

```http
POST /api/access
Content-Type: application/json
```

```json
{
  "fileHash": "<64-character-hex-sha256>",
  "accessKey": "<original-access-key>"
}
```

A successful request streams the file with `application/octet-stream`.

The route is also capable of these errors:

| Status | Meaning |
| --- | --- |
| `403` | The supplied access key does not match |
| `404` | No MongoDB record exists for the file hash |
| `500` | GridFS, MongoDB, or another server error occurred |

### Get the Audit Trail

```http
GET /api/audit
```

Example response:

```json
{
  "hashes": [
    "0x...",
    "0x..."
  ]
}
```

## Example Requests

Register a file:

```bash
FILE_B64=$(base64 -w0 ./example.pdf)
curl -X POST http://localhost:3001/api/submit \
  -H "Content-Type: application/json" \
  -d "$(jq -n \
    --arg content "$FILE_B64" \
    '{user:{email:"owner@example.com"},file:{filename:"example.pdf",content:$content},metadata:{description:"Example document"}}')"
```

Verify it:

```bash
FILE_B64=$(base64 -w0 ./example.pdf)
curl -X POST http://localhost:3001/api/verify \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg content "$FILE_B64" '{file:{content:$content}}')"
```

Download it:

```bash
curl -X POST http://localhost:3001/api/access \
  -H "Content-Type: application/json" \
  -d '{"fileHash":"<file-hash>","accessKey":"<access-key>"}' \
  --output downloaded-file
```

## Testing

This repository currently has no automated test suite or test scripts. Before using it for a new environment, at minimum verify:

1. A Hardhat compile succeeds.
2. The contract deploys and its address is configured in the backend.
3. MongoDB is reachable by the backend.
4. `POST /api/submit` creates one database record, one GridFS object, and one on-chain transaction.
5. `POST /api/verify` finds the exact file hash.
6. `POST /api/access` accepts the original key and rejects incorrect keys.

Useful contract checks:

```bash
cd smart_contract
npx hardhat compile
npx hardhat test
```

## Security and Operational Notes

- The smart contract stores file hashes, uploader addresses, timestamps, GridFS IDs, and metadata. It does not store or encrypt the file contents.
- MongoDB stores the file bytes and access-key hash.
- Access keys should be delivered to the file owner through a secure channel.
- The submit and access endpoints are not protected by authentication or rate limiting.
- CORS currently allows the requesting origin in the configured middleware.
- Request bodies are limited to 50 MB in `backend/app.js`.
- `PRIVATE_KEY` gives the backend wallet permission to spend funds and pay gas. Use separate, minimally funded keys for development and production.
- Environment files containing secrets must not be committed.
- Contract and database writes are not atomic: a transaction or database failure can leave a partial registration.
- Duplicate SHA-256 hashes are rejected by the contract.

## Troubleshooting

### Contract deployment fails

- Confirm `INFURA_ETH_URL` is valid.
- Confirm `PRIVATE_KEY` belongs to a funded wallet.
- Confirm the selected network is available in `hardhat.config.js`.
- For Sepolia, ensure the wallet has Sepolia ETH.

### Backend cannot connect

- Confirm MongoDB is running and `MONGODB_URI` is reachable.
- Confirm `CONTRACT_ADDRESS` points to the deployed contract on the configured chain.
- Confirm `PRIVATE_KEY` and `INFURA_ETH_URL` are set in `backend/.env`.
- Restart the backend after changing environment variables.

### Verification reports `exists: false`

- Confirm that the file bytes are identical.
- Confirm that the backend and contract are on the intended network.
- Confirm that the original submit transaction was mined.

### Access returns `403`

- Use the exact access key returned by the submit response.
- Ensure the key is not URL encoded or changed by the client.

## Technology

- Solidity 0.8.20
- Hardhat
- ethers.js
- Node.js
- Express
- MongoDB and GridFS
- Mongoose
- React scripts are installed at the repository root, but no React source application is present

## License

MIT
