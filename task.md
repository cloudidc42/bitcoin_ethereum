# 📋 รายการงานทั้งหมด (Complete Task List)

## 🎯 ภาพรวมการทำงาน

เอกสารนี้รวบรวมรายการงานทั้งหมดที่ผู้เรียนต้องทำตลอดคอร์ส 100 บท แบ่งตามหมวดหมู่และระดับความยาก

---

## 📚 PART 1: พื้นฐาน Blockchain (บทที่ 1-10)

### บทที่ 1: แนะนำ Blockchain
**ภาคทฤษฎี**:
- [ ] อ่านและทำความเข้าใจ Bitcoin Whitepaper
- [ ] ศึกษาประวัติ Blockchain (2008-ปัจจุบัน)
- [ ] ทำความเข้าใจ Distributed Ledger Technology

**ภาคปฏิบัติ**:
- [ ] ติดตั้ง Python 3.10+
- [ ] ติดตั้ง Node.js 18+
- [ ] Setup Development Environment

**แบบฝึกหัด**:
- [ ] สร้าง Simple Blockchain ด้วย Python (10 blocks)
- [ ] เขียนโปรแกรมตรวจสอบ Chain Validity
- [ ] ทดลอง Modify Block และสังเกต Validation

**ส่งมอบ**:
- [ ] ไฟล์ `blockchain_simple.py` พร้อม Comment
- [ ] รายงานสรุป 1 หน้า

---

### บทที่ 2: Cryptography พื้นฐาน
**ภาคทฤษฎี**:
- [ ] ศึกษา Hash Functions (SHA-256, Keccak-256)
- [ ] เข้าใจ Collision Resistance
- [ ] ทำความเข้าใจ Digital Signatures (ECDSA)

**ภาคปฏิบัติ**:
- [ ] ติดตั้ง `hashlib`, `ecdsa` libraries
- [ ] เขียนโปรแกรมคำนวณ SHA-256
- [ ] สร้าง Private/Public Key Pair

**แบบฝึกหัด**:
- [ ] Hash ข้อความต่างๆ และสังเกตผลลัพธ์
- [ ] พิสูจน์ว่า Hash เปลี่ยนแม้ข้อมูลต่างกันนิดเดียว
- [ ] สร้างและตรวจสอบ Digital Signature

**โค้ดที่ต้องส่ง**:
```python
# hash_demo.py
# signature_demo.py
# merkle_tree.py
```

---

### บทที่ 3: Consensus Mechanisms - PoW
**ภาคทฤษฎี**:
- [ ] ศึกษา Proof of Work Algorithm
- [ ] เข้าใจ Mining Process
- [ ] ทำความเข้าใจ Difficulty Adjustment

**ภาคปฏิบัติ**:
- [ ] สร้าง Simple PoW Miner
- [ ] ทดลอง Mining ด้วย Difficulty ต่างๆ
- [ ] วัด Hash Rate

**แบบฝึกหัด**:
- [ ] สร้าง Miner ที่หา Nonce ให้ Hash ขึ้นต้นด้วย "0000"
- [ ] ทดลอง Mining 10 blocks
- [ ] Plot กราพ Time vs Difficulty

**Performance Metrics**:
- [ ] Hash Rate: ____ H/s
- [ ] Average Time per Block: ____ seconds
- [ ] Total Power Consumption: ____ watts

---

### บทที่ 4: Consensus Mechanisms - PoS
**ภาคทฤษฎี**:
- [ ] ศึกษา Proof of Stake
- [ ] เข้าใจ Validator Selection
- [ ] ทำความเข้าใจ Slashing Conditions

**ภาคปฏิบัติ**:
- [ ] จำลอง Simple PoS Network
- [ ] สร้าง Validator Nodes
- [ ] ทดลอง Staking และ Unstaking

**แบบฝึกหัด**:
- [ ] เปรียบเทียบ PoW vs PoS (Energy, Speed, Security)
- [ ] คำนวณ APY สำหรับ Staking
- [ ] Simulate Slashing Event

---

### บทที่ 5: UTXO Model
**ภาคทฤษฎี**:
- [ ] เข้าใจ UTXO (Unspent Transaction Output)
- [ ] ศึกษา Input/Output Structure
- [ ] ทำความเข้าใจ Coin Selection

**ภาคปฏิบัติ**:
- [ ] สร้าง UTXO Pool
- [ ] Implement Transaction Creation
- [ ] เขียน Coin Selection Algorithm

**แบบฝึกหัด**:
- [ ] สร้าง Transaction ด้วย Multiple Inputs/Outputs
- [ ] คำนวณ Change และ Fee
- [ ] Implement Greedy Coin Selection

**โค้ดที่ต้องส่ง**:
```python
# utxo_model.py
# transaction.py
# coin_selector.py
```

---

### บทที่ 6: Account Model
**ภาคทฤษฎี**:
- [ ] เข้าใจ Account-based Model
- [ ] ศึกษา Nonce Mechanism
- [ ] ทำความเข้าใจ State Management

**ภาคปฏิบัติ**:
- [ ] สร้าง Account State Manager
- [ ] Implement Balance Updates
- [ ] เขียน Nonce Tracking

**แบบฝึกหัด**:
- [ ] เปรียบเทียบ UTXO vs Account Model
- [ ] สร้าง Transaction ด้วย Account Model
- [ ] Handle Nonce Conflicts

---

### บทที่ 7: Tokenomics
**ภาคทฤษฎี**:
- [ ] ศึกษา Token Distribution Models
- [ ] เข้าใจ Supply Curves (Fixed vs Elastic)
- [ ] ทำความเข้าใจ Halving Events

**ภาคปฏิบัติ**:
- [ ] คำนวณ Bitcoin Supply Curve
- [ ] Plot Inflation Rate Over Time
- [ ] ออกแบบ Tokenomics สำหรับโปรเจกต์ใหม่

**แบบฝึกหัด**:
- [ ] คำนวณ Total BTC ที่จะถูก Mine หลัง 50 ปี
- [ ] เปรียบเทียบ Inflation: BTC vs ETH vs USD
- [ ] สร้าง Tokenomics Model ใน Excel/Python

---

### บทที่ 8: Monetary Policy
**ภาคทฤษฎี**:
- [ ] ศึกษา Issuance Schedule
- [ ] เข้าใจ Fee Mechanisms
- [ ] ทำความเข้าใจ EIP-1559 (Ethereum)

**ภาคปฏิบัติ**:
- [ ] Simulate Bitcoin Halving Schedule
- [ ] Calculate Fee Burn (EIP-1559)
- [ ] Analyze Net Inflation/Deflation

---

### บทที่ 9: Transaction Lifecycle
**ภาคทฤษฎี**:
- [ ] ศึกษา Transaction Creation
- [ ] เข้าใจ Broadcasting Mechanism
- [ ] ทำความเข้าใจ Mempool

**ภาคปฏิบัติ**:
- [ ] จำลอง Mempool
- [ ] Implement Priority Queue (by Fee)
- [ ] สร้าง Block Builder

**แบบฝึกหัด**:
- [ ] สร้าง 100 Transactions ด้วย Random Fees
- [ ] Select Top 10 Txs for Block
- [ ] Calculate Total Fee Revenue

---

### บทที่ 10: Mempool & Fee Estimation
**ภาคทฤษฎี**:
- [ ] ศึกษา Fee Market Dynamics
- [ ] เข้าใจ Replace-by-Fee (RBF)
- [ ] ทำความเข้าใจ Child-Pays-for-Parent (CPFP)

**ภาคปฏิบัติ**:
- [ ] สร้าง Fee Estimator
- [ ] Implement RBF
- [ ] Test CPFP Scenarios

**โปรเจกต์สรุป Part 1**:
- [ ] Simple Blockchain with PoW Consensus
- [ ] UTXO-based Transaction System
- [ ] Mempool และ Fee Estimation
- [ ] รายงาน 5-10 หน้า พร้อม Code

---

## 📚 PART 2: Bitcoin เชิงลึก (บทที่ 11-20)

### บทที่ 11: Bitcoin Block Structure
**ภาคทฤษฎี**:
- [ ] ศึกษา Block Header (80 bytes)
- [ ] เข้าใจ Merkle Tree
- [ ] ทำความเข้าใจ Block Validation

**ภาคปฏิบัติ**:
- [ ] Parse Bitcoin Block
- [ ] Verify Block Header
- [ ] Calculate Merkle Root

**แบบฝึกหัด**:
- [ ] Download Real Bitcoin Block (Testnet)
- [ ] Parse และแสดง Block Info
- [ ] Verify Merkle Proof

---

### บทที่ 12: UTXO Deep Dive
**ภาคทฤษฎี**:
- [ ] ศึกษา UTXO Set Management
- [ ] เข้าใจ UTXO Database
- [ ] ทำความเข้าใจ Pruning

**ภาคปฏิบัติ**:
- [ ] สร้าง UTXO Database (SQLite)
- [ ] Implement Add/Remove UTXOs
- [ ] Query UTXO by Address

---

### บทที่ 13: Bitcoin Script
**ภาคทฤษฎี**:
- [ ] ศึกษา Stack-based Language
- [ ] เข้าใจ Common OP_CODES
- [ ] ทำความเข้าใจ Script Validation

**ภาคปฏิบัติ**:
- [ ] สร้าง Bitcoin Script Interpreter
- [ ] Implement OP_CODES (10 opcodes)
- [ ] Validate Simple Scripts

**แบบฝึกหัด**:
- [ ] เขียน P2PKH Script
- [ ] เขียน P2SH Script
- [ ] Validate Script Execution

---

### บทที่ 14: Advanced Scripts
**ภาคทฤษฎี**:
- [ ] ศึกษา P2WPKH, P2WSH (SegWit)
- [ ] เข้าใจ Taproot (P2TR)
- [ ] ทำความเข้าใจ Time Locks

**ภาคปฏิบัติ**:
- [ ] สร้าง SegWit Transaction
- [ ] Implement CheckLockTimeVerify (CLTV)
- [ ] สร้าง Multisig Script (2-of-3)

---

### บทที่ 15: ติดตั้ง Bitcoin Core
**ภาคปฏิบัติ**:
- [ ] Download Bitcoin Core
- [ ] ติดตั้งบน Linux/Mac/Windows
- [ ] สร้าง Config File
- [ ] เริ่ม Testnet Node

**คำสั่งที่ต้องรัน**:
```bash
# Install
sudo apt install bitcoind bitcoin-qt

# Config
cat > ~/.bitcoin/bitcoin.conf <<EOF
testnet=1
server=1
rpcuser=user
rpcpassword=pass
txindex=1
EOF

# Start
bitcoind -daemon

# Check
bitcoin-cli -testnet getblockchaininfo
```

**Checklist**:
- [ ] Node เชื่อมต่อ Peers สำเร็จ
- [ ] Sync เริ่มต้นแล้ว (ดู Block Height)
- [ ] RPC Server ทำงาน

---

### บทที่ 16: Bitcoin CLI
**ภาคปฏิบัติ**:
- [ ] สร้าง Wallet ใหม่
- [ ] Generate Address
- [ ] รับ Testnet BTC จาก Faucet
- [ ] ส่ง Transaction

**คำสั่งที่ต้องรัน**:
```bash
# Create Wallet
bitcoin-cli -testnet createwallet "testwallet"

# Get Address
bitcoin-cli -testnet getnewaddress

# Check Balance
bitcoin-cli -testnet getbalance

# Send Tx
bitcoin-cli -testnet sendtoaddress <address> 0.001
```

**Tasks**:
- [ ] สร้าง 5 Addresses
- [ ] ส่ง Transaction 3 ครั้ง
- [ ] ดึง Transaction Details
- [ ] Export Private Key และ Import กลับ

---

### บทที่ 17: Raw Transactions
**ภาคปฏิบัติ**:
- [ ] สร้าง Raw Transaction
- [ ] Sign Transaction
- [ ] Broadcast Transaction

**คำสั่ง**:
```bash
# List UTXOs
bitcoin-cli -testnet listunspent

# Create Raw Tx
bitcoin-cli -testnet createrawtransaction \
  '[{"txid":"...","vout":0}]' \
  '{"address":0.001}'

# Sign
bitcoin-cli -testnet signrawtransactionwithwallet <hex>

# Send
bitcoin-cli -testnet sendrawtransaction <signed_hex>
```

**แบบฝึกหัด**:
- [ ] สร้าง Transaction ด้วย 2 Inputs, 2 Outputs
- [ ] คำนวณ Fee Rate (sat/vB)
- [ ] ทดลอง RBF (Replace-by-Fee)

---

### บทที่ 18: PSBT (Partially Signed Bitcoin Transactions)
**ภาคทฤษฎี**:
- [ ] ศึกษา PSBT Format
- [ ] เข้าใจ Use Cases (Multisig, Hardware Wallets)

**ภาคปฏิบัติ**:
- [ ] สร้าง PSBT
- [ ] Partially Sign
- [ ] Combine และ Finalize

**แบบฝึกหัด**:
- [ ] สร้าง 2-of-3 Multisig PSBT
- [ ] Sign ด้วย 2 Keys
- [ ] Broadcast

---

### บทที่ 19: Lightning Network - Setup
**ภาคปฏิบัติ**:
- [ ] ติดตั้ง LND
- [ ] สร้าง Lightning Wallet
- [ ] เชื่อมต่อ Bitcoin Core

**คำสั่ง**:
```bash
# Install LND
wget https://github.com/lightningnetwork/lnd/releases/...
tar -xvf lnd-linux-amd64-...
sudo install lnd lncli /usr/local/bin/

# Start LND
lnd

# Create Wallet
lncli create

# Check
lncli getinfo
```

**Tasks**:
- [ ] Fund LN Wallet ด้วย Testnet BTC
- [ ] เชื่อมต่อ Peer
- [ ] ดู Network Graph

---

### บทที่ 20: Lightning Network - Channels
**ภาคปฏิบัติ**:
- [ ] เปิด Payment Channel
- [ ] ส่ง Lightning Payment
- [ ] ปิด Channel

**คำสั่ง**:
```bash
# Open Channel
lncli openchannel --node_key=<pubkey> --local_amt=100000

# Create Invoice
lncli addinvoice --amt=1000

# Pay Invoice
lncli payinvoice <invoice>

# Close Channel
lncli closechannel <funding_txid> <output_index>
```

**แบบฝึกหัด**:
- [ ] เปิด 3 Channels
- [ ] ส่ง Payment 10 ครั้ง
- [ ] ดู Routing Fees
- [ ] ปิด Channel และตรวจสอบ Settlement

**โปรเจกต์สรุป Part 2**:
- [ ] Bitcoin Payment Processor (รับ/ส่ง BTC)
- [ ] Lightning Payment Gateway
- [ ] Fee Estimation Service
- [ ] รายงาน 10 หน้า

---

## 📚 PART 3: Ethereum เชิงลึก (บทที่ 21-30)

### บทที่ 21: EVM Architecture
**ภาคทฤษฎี**:
- [ ] ศึกษา Stack, Memory, Storage
- [ ] เข้าใจ Opcodes (PUSH, ADD, SSTORE, etc.)
- [ ] ทำความเข้าใจ Gas Metering

**ภาคปฏิบัติ**:
- [ ] สร้าง Simple EVM Simulator
- [ ] Implement 10 Opcodes
- [ ] Execute Simple Bytecode

---

### บทที่ 22: Gas Mechanism
**ภาคทฤษฎี**:
- [ ] ศึกษา Gas Cost per Opcode
- [ ] เข้าใจ EIP-1559 (Base Fee + Priority Fee)
- [ ] ทำความเข้าใจ Gas Limit

**ภาคปฏิบัติ**:
- [ ] คำนวณ Gas Cost สำหรับ Transaction ต่างๆ
- [ ] Simulate EIP-1559 Fee Market
- [ ] Optimize Contract เพื่อลด Gas

**แบบฝึกหัด**:
- [ ] เปรียบเทียบ Gas Cost: Storage vs Memory
- [ ] คำนวณ Total Fee ด้วย EIP-1559
- [ ] หา Gas-efficient Patterns

---

### บทที่ 23-24: EOA vs Contracts
**ภาคปฏิบัติ**:
- [ ] สร้าง EOA ด้วย ethers.js
- [ ] Deploy Simple Contract
- [ ] เปรียบเทียบ Account State

**โค้ดที่ต้องเขียน**:
```typescript
// create_eoa.ts
// deploy_contract.ts
// compare_accounts.ts
```

---

### บทที่ 25: ติดตั้ง Geth
**ภาคปฏิบัติ**:
- [ ] ติดตั้ง Geth
- [ ] Sync Sepolia Testnet
- [ ] เปิด HTTP RPC

**คำสั่ง**:
```bash
# Install
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt update
sudo apt install geth

# Run Sepolia
geth --sepolia \
  --http \
  --http.api "eth,net,web3" \
  --syncmode snap

# Check Sync
geth attach http://localhost:8545
> eth.syncing
```

**Checklist**:
- [ ] Geth Sync เสร็จ (หรือ Syncing)
- [ ] RPC ทำงาน (ทดสอบด้วย curl)
- [ ] Peers เชื่อมต่อสำเร็จ

---

### บทที่ 26: ติดตั้ง Reth (Rust Client)
**ภาคปฏิบัติ**:
- [ ] ติดตั้ง Rust
- [ ] Build Reth
- [ ] Run Sepolia Node

**แบบฝึกหัด**:
- [ ] เปรียบเทียบ Sync Speed: Geth vs Reth
- [ ] วัด Resource Usage (CPU, RAM, Disk)
- [ ] Benchmark RPC Response Time

---

### บทที่ 27: JSON-RPC API
**ภาคปฏิบัติ**:
- [ ] เรียก RPC Methods ด้วย curl
- [ ] ใช้ ethers.js Provider
- [ ] สร้าง RPC Client ด้วย Python

**คำสั่ง**:
```bash
# Get Block Number
curl -X POST http://localhost:8545 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'

# Get Balance
curl -X POST http://localhost:8545 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0x...","latest"],"id":1}'
```

**โค้ด**:
```typescript
// rpc_client.ts
import { ethers } from 'ethers';

const provider = new ethers.JsonRpcProvider('http://localhost:8545');

async function getInfo(address: string) {
  const balance = await provider.getBalance(address);
  const nonce = await provider.getTransactionCount(address);
  const code = await provider.getCode(address);

  console.log({ balance, nonce, code });
}
```

**Tasks**:
- [ ] ดึง Balance ของ 10 Addresses
- [ ] ดึง Transaction Receipt
- [ ] Query Latest Block
- [ ] Estimate Gas

---

### บทที่ 28: Advanced RPC
**ภาคปฏิบัติ**:
- [ ] Subscribe to New Blocks (WebSocket)
- [ ] Subscribe to Pending Transactions
- [ ] Query Historical Logs

**โค้ด**:
```typescript
// subscribe_blocks.ts
import { ethers } from 'ethers';

const provider = new ethers.WebSocketProvider('ws://localhost:8546');

provider.on('block', (blockNumber) => {
  console.log(`New block: ${blockNumber}`);
});

// subscribe_logs.ts
const filter = {
  address: '0x...',
  topics: [ethers.id('Transfer(address,address,uint256)')]
};

provider.on(filter, (log) => {
  console.log('Transfer event:', log);
});
```

---

### บทที่ 29: Events & Logs
**ภาคทฤษฎี**:
- [ ] ศึกษา Event Declaration
- [ ] เข้าใจ Indexed vs Non-indexed Parameters
- [ ] ทำความเข้าใจ Log Bloom Filters

**ภาคปฏิบัติ**:
- [ ] เขียน Contract ที่ Emit Events
- [ ] Query Logs ด้วย ethers.js
- [ ] Filter Logs by Topics

---

### บทที่ 30: ABI Encoding/Decoding
**ภาคปฏิบัติ**:
- [ ] Encode Function Call
- [ ] Decode Return Data
- [ ] Decode Event Logs

**โค้ด**:
```typescript
// abi_demo.ts
import { ethers } from 'ethers';

const abi = ['function transfer(address to, uint256 amount)'];
const iface = new ethers.Interface(abi);

// Encode
const data = iface.encodeFunctionData('transfer', [
  '0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb',
  ethers.parseEther('1.0')
]);

// Decode
const decoded = iface.decodeFunctionData('transfer', data);
console.log(decoded);
```

**โปรเจกต์สรุป Part 3**:
- [ ] Ethereum Block Explorer (Web UI)
- [ ] Transaction Monitor (Real-time)
- [ ] Event Logger Service
- [ ] รายงาน 10 หน้า

---

## 📚 PART 4: Smart Contracts (บทที่ 31-40)

### บทที่ 31-32: Solidity Basics
**ภาคทฤษฎี**:
- [ ] ศึกษา Data Types (uint, address, bytes, etc.)
- [ ] เข้าใจ Functions (public, private, view, pure)
- [ ] ทำความเข้าใจ Modifiers

**ภาคปฏิบัติ**:
- [ ] เขียน Simple Storage Contract
- [ ] Deploy บน Remix
- [ ] เรียก Functions

**แบบฝึกหัด**:
- [ ] สร้าง Counter Contract
- [ ] สร้าง Todo List Contract
- [ ] สร้าง Simple Voting Contract

---

### บทที่ 33-34: ERC-20 Token
**ภาคปฏิบัติ**:
- [ ] เขียน ERC-20 Contract
- [ ] Implement Transfer, Approve, TransferFrom
- [ ] เพิ่ม Mint และ Burn Functions

**โค้ด**:
```solidity
// MyToken.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract MyToken is ERC20 {
    constructor() ERC20("MyToken", "MTK") {
        _mint(msg.sender, 1000000 * 10**18);
    }
}
```

**Tasks**:
- [ ] Deploy บน Sepolia
- [ ] Transfer tokens ระหว่าง Addresses
- [ ] Approve และ TransferFrom
- [ ] ตรวจสอบบน Etherscan

---

### บทที่ 35-36: ERC-721 NFT
**ภาคปฏิบัติ**:
- [ ] เขียน ERC-721 Contract
- [ ] Implement Minting
- [ ] เพิ่ม Metadata (tokenURI)

**โค้ด**:
```solidity
// MyNFT.sol
import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/utils/Counters.sol";

contract MyNFT is ERC721 {
    using Counters for Counters.Counter;
    Counters.Counter private _tokenIds;

    constructor() ERC721("MyNFT", "MNFT") {}

    function mint(address to) public returns (uint256) {
        _tokenIds.increment();
        uint256 newTokenId = _tokenIds.current();
        _safeMint(to, newTokenId);
        return newTokenId;
    }
}
```

**Tasks**:
- [ ] Mint 10 NFTs
- [ ] Transfer NFTs
- [ ] Upload Metadata to IPFS
- [ ] Set tokenURI

---

### บทที่ 37: Foundry Setup
**ภาคปฏิบัติ**:
- [ ] ติดตั้ง Foundry
- [ ] สร้าง Project ใหม่
- [ ] เขียน Test แรก

**คำสั่ง**:
```bash
# Install Foundry
curl -L https://foundry.paradigm.xyz | bash
foundryup

# Create Project
forge init my-project
cd my-project

# Install Dependencies
forge install openzeppelin/openzeppelin-contracts

# Build
forge build

# Test
forge test
```

---

### บทที่ 38: Foundry Testing
**ภาคปฏิบัติ**:
- [ ] เขียน Unit Tests
- [ ] ใช้ Cheatcodes (vm.prank, vm.deal, etc.)
- [ ] Fuzzing Tests

**โค้ด**:
```solidity
// MyToken.t.sol
import "forge-std/Test.sol";
import "../src/MyToken.sol";

contract MyTokenTest is Test {
    MyToken token;
    address alice = address(0x1);
    address bob = address(0x2);

    function setUp() public {
        token = new MyToken();
        token.transfer(alice, 1000 ether);
    }

    function testTransfer() public {
        vm.prank(alice);
        token.transfer(bob, 100 ether);
        assertEq(token.balanceOf(bob), 100 ether);
    }

    function testFuzzTransfer(uint256 amount) public {
        amount = bound(amount, 0, 1000 ether);
        vm.prank(alice);
        token.transfer(bob, amount);
        assertEq(token.balanceOf(bob), amount);
    }
}
```

**Tasks**:
- [ ] เขียน Test ครอบคลุม 100%
- [ ] ทำ Fuzzing 1000 runs
- [ ] Test ทุก Edge Cases

---

### บทที่ 39: Deployment & Verification
**ภาคปฏิบัติ**:
- [ ] Deploy ด้วย Forge Script
- [ ] Verify บน Etherscan

**โค้ด**:
```solidity
// Deploy.s.sol
import "forge-std/Script.sol";
import "../src/MyToken.sol";

contract DeployScript is Script {
    function run() public {
        vm.startBroadcast();
        MyToken token = new MyToken();
        vm.stopBroadcast();
    }
}
```

**คำสั่ง**:
```bash
# Deploy
forge script script/Deploy.s.sol:DeployScript \
  --rpc-url $SEPOLIA_RPC \
  --private-key $PRIVATE_KEY \
  --broadcast

# Verify
forge verify-contract <address> MyToken \
  --chain sepolia \
  --etherscan-api-key $ETHERSCAN_KEY
```

---

### บทที่ 40: Hardhat Alternative
**ภาคปฏิบัติ**:
- [ ] สร้าง Hardhat Project
- [ ] เขียน Tests ด้วย Mocha/Chai
- [ ] Deploy Script

**Tasks**:
- [ ] Deploy ERC-20 ด้วย Hardhat
- [ ] เขียน TypeScript Tests
- [ ] Create Hardhat Task

**โปรเจกต์สรุป Part 4**:
- [ ] Full ERC-20 Token พร้อม Vesting
- [ ] NFT Collection พร้อม Whitelist
- [ ] Test Coverage 100%
- [ ] Deploy บน Sepolia และ Verify
- [ ] รายงาน 15 หน้า

---

## 📚 PART 5-10: สรุปย่อ

### PART 5: DeFi & NFT (บทที่ 41-50)
**Tasks รวม**:
- [ ] สร้าง AMM (Uniswap V2 Clone)
- [ ] สร้าง Lending Pool
- [ ] สร้าง NFT Marketplace
- [ ] Implement Staking Contract
- [ ] ทำ MEV Bot (Testnet)

**โปรเจกต์ใหญ่**:
- [ ] Mini DeFi Protocol
- [ ] NFT Launchpad
- [ ] รายงาน 20 หน้า

---

### PART 6: Infrastructure & Security (บทที่ 51-60)
**Tasks รวม**:
- [ ] Setup Bitcoin Full Node (Mainnet)
- [ ] Setup Ethereum Full Node (Mainnet)
- [ ] Setup IPFS Node
- [ ] Docker Compose สำหรับทุก Services
- [ ] Security Audit ด้วย Slither, Mythril

**โปรเจกต์ใหญ่**:
- [ ] Full Infrastructure Setup
- [ ] Monitoring Dashboard
- [ ] Security Report

---

### PART 7: Layer-2 & Advanced (บทที่ 61-70)
**Tasks รวม**:
- [ ] Deploy Contract บน Arbitrum
- [ ] Deploy Contract บน Optimism
- [ ] ใช้ Bridge (L1 ↔ L2)
- [ ] สร้าง Solana Program
- [ ] Interact with Cosmos Chain

---

### PART 8: Data & Monitoring (บทที่ 71-80)
**Tasks รวม**:
- [ ] สร้าง Subgraph (The Graph)
- [ ] Custom Indexer ด้วย TypeScript
- [ ] Setup Prometheus + Grafana
- [ ] Alert Rules
- [ ] Create Dashboard

---

### PART 9: Production & Best Practices (บทที่ 81-90)
**Tasks รวม**:
- [ ] Setup MPC Wallet
- [ ] KYC/AML Integration (Testnet)
- [ ] Tax Report Generator
- [ ] Production Checklist
- [ ] Incident Response Plan

---

### PART 10: Advanced Projects (บทที่ 91-100)
**Capstone Projects**:
- [ ] Full DEX (Frontend + Backend + Contracts)
- [ ] NFT Marketplace (Full-stack)
- [ ] DeFi Aggregator
- [ ] Trading Bot (Live Testnet)
- [ ] DAO Platform

**Final Deliverables**:
- [ ] Working Code (GitHub)
- [ ] Documentation
- [ ] Demo Video
- [ ] Final Report (50+ หน้า)

---

## 📊 Progress Tracking

### ความคืบหน้าโดยรวม
- [ ] Part 1: พื้นฐาน (0/10 บท)
- [ ] Part 2: Bitcoin (0/10 บท)
- [ ] Part 3: Ethereum (0/10 บท)
- [ ] Part 4: Contracts (0/10 บท)
- [ ] Part 5: DeFi (0/10 บท)
- [ ] Part 6: Infrastructure (0/10 บท)
- [ ] Part 7: Layer-2 (0/10 บท)
- [ ] Part 8: Data (0/10 บท)
- [ ] Part 9: Production (0/10 บท)
- [ ] Part 10: Projects (0/10 บท)

**Total Progress**: 0/100 บท (0%)

---

## 🎯 เป้าหมายรายไตรมาส

### Q1 (บทที่ 1-25)
- [ ] ทำความเข้าใจพื้นฐาน Blockchain
- [ ] ใช้งาน Bitcoin/Ethereum Node ได้
- [ ] เขียน Simple Smart Contract ได้

### Q2 (บทที่ 26-50)
- [ ] เขียน ERC-20/721 ได้คล่อง
- [ ] เข้าใจ DeFi Protocols
- [ ] Deploy Contract บน Testnet

### Q3 (บทที่ 51-75)
- [ ] Setup Infrastructure ครบ
- [ ] ทำ Layer-2 ได้
- [ ] Indexing และ Monitoring

### Q4 (บทที่ 76-100)
- [ ] Production Deployment
- [ ] Advanced Projects
- [ ] Portfolio ครบ 5 โปรเจกต์

---

**เวอร์ชัน**: 1.0.0
**อัปเดตล่าสุด**: 2025
**Total Tasks**: 1000+ tasks
