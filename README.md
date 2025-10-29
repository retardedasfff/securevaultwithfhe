# FHE Secure Vault

Encrypted file storage on blockchain using Zama FHEVM technology.

## Demo

**[Live Demo](https://securevaultfhe.vercel.app/)**

## Features

- Encrypted file storage with Zama FHEVM
- MetaMask integration
- Sepolia testnet support
- React frontend

## Quick Start

1. **Install dependencies**
   ```bash
   npm install
   cd frontend && npm install
   ```

2. **Configure environment**
   ```bash
   cp env.example .env
   cp frontend/env.example frontend/.env
   ```

3. **Deploy contract**
   ```bash
   npm run compile
   npm run deploy:sepolia
   ```

4. **Start frontend**
   ```bash
   npm run frontend:start
   ```

## Configuration

**Root .env:**
```bash
PRIVATE_KEY=your_private_key
SEPOLIA_URL=https://sepolia.infura.io/v3/YOUR_KEY
ETHERSCAN_API_KEY=your_etherscan_key
```

**Frontend .env:**
```bash
REACT_APP_CLOUDFHE_ADDR=0xYourContractAddress
```

## Usage

1. Connect MetaMask to Sepolia
2. Upload file (max 100KB)
3. Download with personal or public decrypt

## Security

- Demo only - use testnet
- Never use real private keys in production
- Store large files off-chain

## License

MIT