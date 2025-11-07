# 🚀 คู่มือการสร้างเหรียญคริปโตและ Blockchain แบบครบวงจร

## 📋 ภาพรวมโปรเจกต์

ยินดีต้อนรับสู่คู่มือการเรียนรู้ **Blockchain & Cryptocurrency** ที่สมบูรณ์ที่สุด! คู่มือนี้ออกแบบมาเพื่อพาคุณจากผู้เริ่มต้นไปสู่ระดับผู้เชี่ยวชาญ ครอบคลุมทั้ง Bitcoin, Ethereum, Altcoins, DeFi, NFT, และอื่นๆ อีกมากมาย

### 🎯 เป้าหมายของคู่มือ

- **เรียนรู้แบบครบวงจร**: ตั้งแต่พื้นฐาน Blockchain ไปจนถึงการพัฒนา Smart Contract ระดับสูง
- **ภาคปฏิบัติจริง**: โค้ดตัวอย่างพร้อมใช้งานในหลายภาษา (Python, TypeScript, Solidity, Rust)
- **ความปลอดภัยเป็นหลัก**: เน้นการทดสอบบน Testnet ก่อนเสมอ พร้อม Security Best Practices
- **ใช้งานได้จริง**: Infrastructure, Monitoring, และการ Deploy แบบ Production-ready

## 🏗️ โครงสร้างโปรเจกต์

```
bitcoin_ethereum/
├── readme.md                    # ไฟล์นี้ - ภาพรวมโปรเจกต์
├── summary.md                   # สรุปภาพรวมทั้งหมด
├── task.md                      # รายการงานทั้งหมด
├── checklist.md                 # รายการตรวจสอบแต่ละขั้นตอน
├── todo.md                      # รายการงานที่กำลังทำ
├── tutorial.md                  # ลิงก์รวมทุก Part
│
├── parts/                       # เนื้อหาแบ่งเป็น 10 ส่วนหลัก (100 บทเรียน)
│   ├── part01-10.md            # บทที่ 01-10: พื้นฐาน Blockchain
│   ├── part11-20.md            # บทที่ 11-20: Bitcoin เชิงลึก
│   ├── part21-30.md            # บทที่ 21-30: Ethereum เชิงลึก
│   ├── part31-40.md            # บทที่ 31-40: Smart Contracts
│   ├── part41-50.md            # บทที่ 41-50: DeFi & NFT
│   ├── part51-60.md            # บทที่ 51-60: Infrastructure & Security
│   ├── part61-70.md            # บทที่ 61-70: Layer-2 & Advanced
│   ├── part71-80.md            # บทที่ 71-80: Data & Monitoring
│   ├── part81-90.md            # บทที่ 81-90: Production & Best Practices
│   └── part91-100.md           # บทที่ 91-100: Advanced Projects
│
├── blockchain-lab/              # โปรเจกต์ปฏิบัติการ
│   ├── docker-compose.yml      # ตั้งค่า Infrastructure
│   ├── .env.example            # ตัวอย่างการตั้งค่าสภาพแวดล้อม
│   │
│   ├── apps/                   # แอปพลิเคชันตัวอย่าง
│   │   ├── ts/                 # TypeScript/Node.js
│   │   │   ├── package.json
│   │   │   └── src/
│   │   │       ├── sepolia_report.ts
│   │   │       ├── erc20_transfer.ts
│   │   │       └── indexer_logs.ts
│   │   │
│   │   └── py/                 # Python
│   │       ├── requirements.txt
│   │       └── src/
│   │           ├── sepolia_report.py
│   │           ├── erc20_transfer.py
│   │           └── indexer_logs.py
│   │
│   ├── contracts/              # Smart Contracts
│   │   ├── foundry/            # Foundry Projects
│   │   │   ├── src/
│   │   │   └── test/
│   │   └── hardhat/            # Hardhat Projects
│   │       ├── contracts/
│   │       └── test/
│   │
│   ├── services/               # Backend Services
│   │   ├── geth/              # Ethereum Full Node
│   │   ├── anvil/             # Local Testnet
│   │   └── bitcoin-core/      # Bitcoin Full Node
│   │
│   ├── prometheus/             # Monitoring
│   │   ├── prometheus.yml
│   │   └── dashboards/
│   │
│   └── grafana/                # Visualization
│       └── provisioning/
│
└── exercises/                   # แบบฝึกหัดแต่ละบท
    ├── day01-10/
    ├── day11-20/
    └── ... (100 days)
```

## 📚 เนื้อหาครอบคลุม 100 บทเรียน

### 🔷 Part 1: พื้นฐาน Blockchain (บทที่ 1-10)
- บทที่ 1-2: แนะนำ Blockchain, Cryptography พื้นฐาน
- บทที่ 3-4: Consensus Mechanisms (PoW, PoS, PBFT)
- บทที่ 5-6: UTXO vs Account Model
- บทที่ 7-8: Tokenomics & Monetary Policy
- บทที่ 9-10: Transaction Lifecycle, Mempool

### 🔷 Part 2: Bitcoin เชิงลึก (บทที่ 11-20)
- บทที่ 11-12: โครงสร้างบล็อก Bitcoin, UTXO
- บทที่ 13-14: Bitcoin Script & OP_CODES
- บทที่ 15-16: การติดตั้งและใช้งาน Bitcoin Core
- บทที่ 17-18: การสร้างและส่ง Transaction
- บทที่ 19-20: Lightning Network พื้นฐาน

### 🔷 Part 3: Ethereum เชิงลึก (บทที่ 21-30)
- บทที่ 21-22: EVM Architecture, Gas Mechanism
- บทที่ 23-24: EOA vs Contract Accounts
- บทที่ 25-26: การติดตั้งและใช้งาน Geth/Reth
- บทที่  27-28: JSON-RPC API
- บทที่ 29-30: Events, Logs, และ ABI

### 🔷 Part 4: Smart Contracts (บทที่ 31-40)
- บทที่ 31-32: Solidity Basics
- บทที่ 33-34: ERC-20 Token Standard
- บทที่ 35-36: ERC-721 & ERC-1155 (NFTs)
- บทที่ 37-38: Foundry & Hardhat
- บทที่ 39-40: Testing & Debugging

### 🔷 Part 5: DeFi & NFT (บทที่ 41-50)
- บทที่ 41-42: AMM & Liquidity Pools
- บทที่ 43-44: Lending Protocols
- บทที่ 45-46: NFT Marketplace
- บทที่ 47-48: Yield Farming & Staking
- บทที่ 49-50: MEV & Arbitrage

### 🔷 Part 6: Infrastructure & Security (บทที่ 51-60)
- บทที่ 51-52: Running Full Nodes
- บทที่ 53-54: RPC Providers & Indexers
- บทที่ 55-56: IPFS & Decentralized Storage
- บทที่ 57-58: Docker & Kubernetes
- บทที่ 59-60: Security Best Practices

### 🔷 Part 7: Layer-2 & Advanced (บทที่ 61-70)
- บทที่ 61-62: Optimistic Rollups
- บทที่ 63-64: ZK-Rollups
- บทที่ 65-66: Bridges & Cross-chain
- บทที่  67-68: Solana & Alternative L1s
- บทที่ 69-70: Cosmos & Polkadot

### 🔷 Part 8: Data & Monitoring (บทที่ 71-80)
- บทที่ 71-72: The Graph Protocol
- บทที่ 73-74: On-chain Data Indexing
- บทที่ 75-76: Prometheus & Grafana
- บทที่ 77-78: Alerting & Incident Response
- บทที่ 79-80: Analytics & Reporting

### 🔷 Part 9: Production & Best Practices (บทที่ 81-90)
- บทที่ 81-82: Wallet Management
- บทที่ 83-84: Key Management & HSM
- บทที่  85-86: Compliance & KYC/AML
- บทที่ 87-88: Tax & Accounting
- บทที่ 89-90: Production Deployment

### 🔷 Part 10: Advanced Projects (บทที่ 91-100)
- บทที่ 91-92: Building a DEX
- บทที่  93-94: Creating an NFT Marketplace
- บทที่ 95-96: DeFi Aggregator
- บทที่ 97-98: Trading Bot
- บทที่ 99-100: Full-Stack DApp

## 🛠️ เครื่องมือและเทคโนโลジี

### Blockchain Nodes
- **Bitcoin**: Bitcoin Core, Electrs, BTCPay Server
- **Ethereum**: Geth, Reth, Erigon, Besu
- **Solana**: Solana Validator
- **Local Testnet**: Anvil (Foundry), Ganache, Hardhat Network

### Development Tools
- **Smart Contracts**: Foundry, Hardhat, Remix
- **Languages**: Solidity, Vyper, Rust (Solana)
- **Testing**: Forge, Hardhat Test, Tenderly

### SDK & Libraries
- **TypeScript/JavaScript**: ethers.js v6, viem, web3.js
- **Python**: web3.py, eth-brownie
- **Go**: go-ethereum
- **Rust**: ethers-rs, web3-rs

### Infrastructure
- **Containerization**: Docker, Docker Compose
- **Orchestration**: Kubernetes, Helm
- **Monitoring**: Prometheus, Grafana, ELK Stack
- **Storage**: IPFS, Arweave, Filecoin

### Security Tools
- **Auditing**: Slither, Mythril, Echidna
- **Wallet**: MetaMask, Ledger, Trezor
- **Testing**: Foundry Fuzzing, Echidna Property Testing

## 🚦 เริ่มต้นอย่างไร

### ขั้นตอนที่ 1: ติดตั้งเครื่องมือพื้นฐาน

```bash
# ติดตั้ง Node.js (v18+)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# ติดตั้ง Python (3.10+)
sudo apt-get install python3.10 python3-pip

# ติดตั้ง Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# ติดตั้ง Foundry
curl -L https://foundry.paradigm.xyz | bash
foundryup

# ติดตั้ง Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

### ขั้นตอนที่ 2: Clone โปรเจกต์

```bash
git clone <repository-url>
cd bitcoin_ethereum
```

### ขั้นตอนที่ 3: ตั้งค่าสภาพแวดล้อม

```bash
# คัดลอกไฟล์ .env
cd blockchain-lab
cp .env.example .env

# แก้ไข .env ใส่ RPC URLs และ Private Keys (Testnet เท่านั้น!)
nano .env
```

### ขั้นตอนที่ 4: เริ่มต้น Infrastructure

```bash
# เริ่ม Docker Services
docker compose up -d

# ตรวจสอบสถานะ
docker compose ps

# เข้าถึง Services:
# - Geth RPC: http://localhost:8545
# - Anvil: http://localhost:8546
# - Prometheus: http://localhost:9090
# - Grafana: http://localhost:3000 (admin/admin)
```

### ขั้นตอนที่ 5: เริ่มเรียนบทที่ 1

```bash
# อ่านบทเรียน
cat parts/part01-10.md

# หรือเปิดด้วย editor
code parts/part01-10.md
```

## 📅 แผนการเรียนรู้ 100 วัน

### Week 1-2: Foundations (วันที่ 1-14)
- **Day 1-2**: Blockchain Basics, Hash Functions
- **Day 3-4**: Consensus Mechanisms
- **Day 5-7**: Bitcoin Architecture
- **Day 8-10**: Bitcoin Node Setup & CLI
- **Day 11-14**: Bitcoin Transactions & Scripting

### Week 3-4: Ethereum Fundamentals (วันที่ 15-28)
- **Day 15-17**: Ethereum Architecture, EVM
- **Day 18-21**: Geth Setup, Web3 Basics
- **Day 22-24**: Solidity Introduction
- **Day 25-28**: ERC-20 Token Creation

### Week 5-6: Smart Contract Development (วันที่ 29-42)
- **Day 29-32**: Foundry Deep Dive
- **Day 33-35**: Testing & Debugging
- **Day 36-38**: ERC-721 NFTs
- **Day 39-42**: Advanced Solidity Patterns

### Week 7-8: DeFi Protocols (วันที่ 43-56)
- **Day 43-45**: Uniswap V2/V3 Architecture
- **Day 46-48**: Lending Protocols (Aave, Compound)
- **Day 49-52**: Building a Simple DEX
- **Day 53-56**: Yield Strategies

### Week 9-10: Infrastructure (วันที่ 57-70)
- **Day 57-60**: Full Node Management
- **Day 61-63**: Monitoring & Observability
- **Day 64-66**: IPFS & Decentralized Storage
- **Day 67-70**: Layer-2 Solutions

### Week 11-12: Security & Auditing (วันที่ 71-84)
- **Day 71-74**: Common Vulnerabilities
- **Day 75-77**: Security Tools (Slither, Mythril)
- **Day 78-80**: Fuzzing & Property Testing
- **Day 81-84**: Audit Preparation

### Week 13-14: Production & Advanced (วันที่ 85-100)
- **Day 85-90**: Production Deployment
- **Day 91-95**: Advanced Projects
- **Day 96-100**: Final Capstone Project

## 🎓 ผลลัพธ์การเรียนรู้

หลังจากเรียนจบคู่มือนี้ คุณจะสามารถ:

### ระดับพื้นฐาน (Foundation)
✅ เข้าใจโครงสร้างและการทำงานของ Blockchain
✅ ติดตั้งและใช้งาน Bitcoin/Ethereum Node
✅ สร้างและจัดการ Wallet
✅ ส่ง Transaction บน Testnet
✅ อ่านและวิเคราะห์ Transaction/Block Data

### ระดับกลาง (Intermediate)
✅ เขียน Smart Contract ด้วย Solidity
✅ สร้าง ERC-20/ERC-721 Token
✅ ใช้งาน Foundry/Hardhat สำหรับ Development
✅ Deploy Contract บน Testnet/Mainnet
✅ โต้ตอบกับ Contract ผ่าน ethers.js/web3.py
✅ ทำ Unit Testing และ Integration Testing

### ระดับสูง (Advanced)
✅ สร้าง DeFi Protocol (AMM, Lending)
✅ พัฒนา NFT Marketplace
✅ ทำ Security Audit พื้นฐาน
✅ ตั้งค่า Full Node พร้อม Monitoring
✅ Deploy Infrastructure ด้วย Docker/Kubernetes
✅ Indexing On-chain Data
✅ สร้าง Trading Bot และ Arbitrage System

### ระดับผู้เชี่ยวชาญ (Expert)
✅ ออกแบบและพัฒนา Layer-2 Solution
✅ ทำ MEV Strategy และ Flashbots
✅ Cross-chain Bridge Development
✅ Production-grade Security Implementation
✅ Full-stack DApp Development
✅ Blockchain Infrastructure Architect

## ⚠️ ข้อควรระวัง

### ความปลอดภัย
- ⚠️ **ใช้ Testnet เสมอ**: อย่าใช้ Private Key จริงในการทดสอบ
- ⚠️ **จัดเก็บ Seed Phrase**: ห้ามแชร์หรือเก็บในที่ไม่ปลอดภัย
- ⚠️ **Double Check Address**: ตรวจสอบ Address ก่อนส่ง Transaction ทุกครั้ง
- ⚠️ **Smart Contract Risk**: ตรวจสอบ Code ก่อน Approve หรือ Interact

### การเงิน
- ⚠️ **ไม่ใช่คำแนะนำการลงทุน**: คู่มือนี้เน้นด้านเทคนิค ไม่ใช่คำแนะนำทางการเงิน
- ⚠️ **DYOR**: ศึกษาและทำความเข้าใจก่อนลงทุนจริง
- ⚠️ **High Volatility**: Crypto มีความผันผวนสูง อาจขาดทุนได้
- ⚠️ **Scam Warning**: ระวัง Phishing, Fake Token, Rug Pull

### กฎหมาย
- ⚠️ **KYC/AML**: ปฏิบัติตามกฎหมายในประเทศของคุณ
- ⚠️ **Tax Compliance**: รายงานภาษีตามกฎหมาย
- ⚠️ **Securities Law**: โทเคนบางประเภทอาจถูกจัดเป็นหลักทรัพย์

## 📖 วิธีใช้คู่มือนี้

### สำหรับผู้เริ่มต้น
1. เริ่มจาก Part 1 (บทที่ 1-10) เพื่อทำความเข้าใจพื้นฐาน
2. ทำแบบฝึกหัดทุกบทให้ครบ
3. ติดตั้งเครื่องมือตามคำแนะนำ
4. เรียนไปทีละบท อย่าข้าม
5. ฝึกปฏิบัติบน Testnet ก่อนเสมอ

### สำหรับผู้มีพื้นฐาน
1. อ่าน Summary เพื่อประเมินระดับตัวเอง
2. ข้ามไปยังบทที่สนใจได้เลย
3. โฟกัสที่โค้ดตัวอย่างและโปรเจกต์
4. ทดลองปรับแต่งโค้ดเพื่อทำความเข้าใจลึกขึ้น

### สำหรับ Advanced
1. ใช้เป็น Reference สำหรับ Best Practices
2. ศึกษา Security Patterns และ Audit Checklist
3. ใช้ Infrastructure Template เป็นจุดเริ่มต้น
4. ดู Advanced Projects (บทที่ 91-100)

## 🔗 ลิงก์ที่เป็นประโยชน์

### เอกสารอย่างเป็นทางการ
- [Bitcoin Core Documentation](https://bitcoin.org/en/bitcoin-core/)
- [Ethereum Documentation](https://ethereum.org/en/developers/docs/)
- [Solidity Documentation](https://docs.soliditylang.org/)
- [Foundry Book](https://book.getfoundry.sh/)
- [ethers.js Documentation](https://docs.ethers.org/v6/)

### Tools & Services
- [Alchemy](https://www.alchemy.com/) - RPC Provider
- [Infura](https://www.infura.io/) - RPC Provider
- [The Graph](https://thegraph.com/) - Indexing Protocol
- [OpenZeppelin](https://www.openzeppelin.com/) - Secure Contracts
- [Tenderly](https://tenderly.co/) - Debugging & Monitoring

### Testnets
- [Bitcoin Testnet Faucet](https://testnet-faucet.mempool.co/)
- [Sepolia Faucet](https://sepoliafaucet.com/)
- [Holesky Faucet](https://holesky-faucet.pk910.de/)

### Community & Learning
- [Ethereum Stack Exchange](https://ethereum.stackexchange.com/)
- [Alchemy University](https://university.alchemy.com/)
- [Cyfrin Updraft](https://updraft.cyfrin.io/)
- [Secureum](https://secureum.xyz/)

## 🤝 การสนับสนุน

### เจอปัญหา?
1. ตรวจสอบ `checklist.md` สำหรับการแก้ปัญหาทั่วไป
2. อ่าน FAQ ในแต่ละบทเรียน
3. ตรวจสอบ Issues ใน Repository
4. สร้าง Issue ใหม่พร้อมรายละเอียด

### อยากมีส่วนร่วม?
- ✨ แนะนำปรับปรุงเนื้อหา
- 🐛 รายงาน Bug ในโค้ดตัวอย่าง
- 📝 เพิ่มแบบฝึกหัดหรือโปรเจกต์ใหม่
- 🌐 แปลเนื้อหาเป็นภาษาอื่น

## 📊 สถิติโปรเจกต์

- **จำนวนบทเรียน**: 100 บท
- **แบ่งเป็น**: 10 ส่วนหลัก
- **โค้ดตัวอย่าง**: 300+ ไฟล์
- **แบบฝึกหัด**: 100+ โจทย์
- **ภาษาโปรแกรม**: 5 ภาษา (Solidity, TypeScript, Python, Rust, Bash)
- **ไดอะแกรม**: 200+ ภาพ
- **เวลาเรียนรู้โดยประมาณ**: 400-600 ชั่วโมง

## 📜 License

คู่มือนี้จัดทำขึ้นเพื่อวัตถุประสงค์ทางการศึกษาเท่านั้น

---

## 🎯 เริ่มต้นเลยตอนนี้!

```bash
# เริ่มเรียนบทแรก
cat parts/part01-10.md | less

# หรือเปิดด้วย editor ที่ชอบ
code parts/part01-10.md
vim parts/part01-10.md

# ติดตาม Progress ของคุณ
cat todo.md
```

**สำคัญ**: จำไว้เสมอว่า "**Practice makes perfect**" - ลงมือทำจริง ทดลองจริง คุณจะเรียนรู้เร็วที่สุด!

---

**เวอร์ชัน**: 1.0.0
**อัปเดตล่าสุด**: 2025
**ผู้จัดทำ**: Blockchain Education Initiative
**ภาษา**: ภาษาไทย (Thai Language)

