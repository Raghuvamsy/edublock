# EduBlock – NFT Certificates with EduCoin  

A Blockchain-based solution for **tamper-proof academic certificates** and **decentralized education transactions** using **NFTs and cryptocurrency (EduCoin)**.  

---

## 🚀 Problem Statement  
- Certificates today are **easily forged**.  
- Verification is **time-consuming** and **manual**.  
- No standardized system for secure **cross-college transactions**.  

---

## 💡 Proposed Solution  
EduBlock is a **Web + Blockchain application** where:  
- Certificates are issued as **NFTs (ERC-721)** stored on the blockchain.  
- Verification and re-issuance use **EduCoin (ERC-20)** as a transaction token.  
- Certificates are **immutable, instantly verifiable, and globally accessible**.  

---

## 🛠️ Tech Stack  

**Frontend (UI/UX)**  
- React.js / Next.js  
- Tailwind CSS / Bootstrap  
- Web3.js / Ethers.js  

**Backend (API Layer)**  
- Node.js with Express OR Python Flask/FastAPI  
- JWT authentication  
- Blockchain interaction via Ethers.js/Web3.py  

**Blockchain Layer**  
- Smart Contracts on Ethereum/Polygon  
  - `CertificateNFT.sol` → NFT certificate issuance  
  - `EduCoin.sol` → ERC-20 token for payments  
- IPFS / Pinata / Filecoin → Off-chain certificate storage  

**Database (Optional – Off-chain)**  
- MongoDB / PostgreSQL → metadata caching & indexing  

**Wallet Integration**  
- MetaMask / WalletConnect  

---

## 🏗️ System Architecture (Workflow)  

1. **User Access**  
   - Students, Employers, Universities login with wallet (MetaMask).  

2. **University Issues Certificate**  
   - Upload certificate → stored on IPFS.  
   - Backend calls smart contract → Mint NFT with IPFS hash.  
   - Student receives NFT in wallet.  

3. **Student Dashboard**  
   - View NFT certificates.  
   - Share verification link/QR code.  

4. **Employer Verification**  
   - Employer pastes NFT ID → contract checks authenticity.  
   - Pays small fee in EduCoin for verification.  

5. **EduCoin Transactions**  
   - Students pay EduCoin for transcript reissue, services.  
   - Employers pay EduCoin for verification.  
   - Transactions stored immutably on blockchain.  

---

## 📐 Component Diagram  

