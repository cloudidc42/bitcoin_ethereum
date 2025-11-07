# 📝 TODO: รายการงานที่กำลังทำและต้องทำ

## 🎯 ภาพรวม

เอกสารนี้ติดตามงานที่กำลังดำเนินการ (In Progress) และงานที่ต้องทำถัดไป (Next Up) สำหรับคอร์ส Blockchain & Cryptocurrency

**อัปเดตล่าสุด**: 2025
**สถานะโดยรวม**: เริ่มต้นคอร์ส (0%)

---

## 🚀 สถานะปัจจุบัน

### ✅ งานที่เสร็จแล้ว (Completed)
- [x] ตั้งค่า Repository
- [x] สร้างโครงสร้างโปรเจกต์
- [x] เขียน README.md
- [x] เขียน SUMMARY.md
- [x] เขียน TASK.md
- [x] เขียน CHECKLIST.md
- [x] เขียน TODO.md (ไฟล์นี้)

### 🔄 งานที่กำลังทำ (In Progress)
- [ ] สร้างเนื้อหา Part 1 (บทที่ 1-10): พื้นฐาน Blockchain
  - สถานะ: 0%
  - ผู้รับผิดชอบ: ผู้เรียน
  - Deadline: สัปดาห์ที่ 1-2

### 📋 งานที่ต้องทำถัดไป (Next Up)

**Week 1-2**:
1. [ ] อ่าน Part 1 (บทที่ 1-10)
2. [ ] ทำแบบฝึกหัดบทที่ 1-2
3. [ ] ติดตั้งเครื่องมือพื้นฐาน (Python, Node.js)
4. [ ] สร้าง Simple Blockchain

**Week 3-4**:
1. [ ] อ่าน Part 2 (บทที่ 11-20)
2. [ ] ติดตั้ง Bitcoin Core
3. [ ] Setup Testnet Node
4. [ ] ทำ Bitcoin Transactions

---

## 📅 รายการงานรายวัน

### วันที่ 1: Introduction to Blockchain
**เป้าหมาย**: ทำความเข้าใจพื้นฐาน Blockchain

**TODO**:
- [ ] อ่านบทที่ 1: แนะนำ Blockchain
- [ ] อ่าน Bitcoin Whitepaper
- [ ] ดู Videos แนะนำ (ถ้ามี)
- [ ] บันทึกคำถาม/ข้อสงสัย

**Exercise**:
- [ ] Exercise 1.1: อธิบาย Blockchain ด้วยคำพูดของคุณเอง
- [ ] Exercise 1.2: วาด Diagram แสดง Block Structure

**Code**:
- [ ] ติดตั้ง Python 3.10+
- [ ] สร้าง Project Folder
- [ ] Setup Virtual Environment

**Deliverable**:
- [ ] บันทึกสรุป 1 หน้า

---

### วันที่ 2: Cryptography Basics
**เป้าหมาย**: เรียนรู้ Hash Functions และ Digital Signatures

**TODO**:
- [ ] อ่านบทที่ 2: Cryptography
- [ ] ศึกษา SHA-256 Algorithm
- [ ] ศึกษา ECDSA

**Exercise**:
- [ ] Exercise 2.1: คำนวณ SHA-256 Hash ด้วยมือ
- [ ] Exercise 2.2: สร้าง Key Pair
- [ ] Exercise 2.3: Sign และ Verify Message

**Code**:
- [ ] เขียน `hash_demo.py`
- [ ] เขียน `signature_demo.py`
- [ ] เขียน `merkle_tree.py`

**Deliverable**:
- [ ] โค้ด 3 ไฟล์
- [ ] Test Cases

---

### วันที่ 3: Proof of Work
**เป้าหมาย**: เข้าใจ Mining Algorithm

**TODO**:
- [ ] อ่านบทที่ 3: Consensus Mechanisms - PoW
- [ ] ศึกษา Mining Process
- [ ] ทำความเข้าใจ Difficulty

**Exercise**:
- [ ] Exercise 3.1: คำนวณ Difficulty Target
- [ ] Exercise 3.2: หา Nonce ด้วยมือ (Difficulty ต่ำ)

**Code**:
- [ ] เขียน Simple Miner
- [ ] Mine 10 Blocks
- [ ] วัด Hash Rate

**Metrics**:
- [ ] บันทึก Hash Rate: _____ H/s
- [ ] บันทึก Average Block Time: _____ sec

---

### วันที่ 4: Proof of Stake
**เป้าหมาย**: เปรียบเทียบ PoW vs PoS

**TODO**:
- [ ] อ่านบทที่ 4: Consensus Mechanisms - PoS
- [ ] เข้าใจ Validator Selection
- [ ] เข้าใจ Slashing

**Exercise**:
- [ ] Exercise 4.1: เปรียบเทียบ PoW vs PoS
- [ ] Exercise 4.2: คำนวณ Staking Rewards
- [ ] Exercise 4.3: Simulate Slashing Event

**Code**:
- [ ] จำลอง Simple PoS Network
- [ ] Implement Validator Selection
- [ ] Calculate Rewards

---

### วันที่ 5-7: UTXO Model
**เป้าหมาย**: เข้าใจ Bitcoin Transaction Model

**TODO**:
- [ ] อ่านบทที่ 5: UTXO Model
- [ ] เข้าใจ Input/Output Structure
- [ ] ศึกษา Coin Selection

**Exercise**:
- [ ] Exercise 5.1: สร้าง Transaction ด้วยมือ
- [ ] Exercise 5.2: คำนวณ Change
- [ ] Exercise 5.3: Implement Greedy Coin Selection

**Code**:
- [ ] `utxo_model.py`
- [ ] `transaction.py`
- [ ] `coin_selector.py`

**Deliverable**:
- [ ] UTXO Transaction System ที่ทำงานได้

---

### วันที่ 8-10: Account Model
**เป้าหมาย**: เข้าใจ Ethereum Account Model

**TODO**:
- [ ] อ่านบทที่ 6: Account Model
- [ ] เปรียบเทียบกับ UTXO
- [ ] เข้าใจ Nonce Mechanism

**Exercise**:
- [ ] Exercise 6.1: สร้าง Account-based Transaction
- [ ] Exercise 6.2: Handle Nonce Conflicts
- [ ] Exercise 6.3: Compare Storage: UTXO vs Account

**Code**:
- [ ] `account_model.py`
- [ ] `nonce_manager.py`
- [ ] `comparison.py`

---

### วันที่ 11-14: Tokenomics
**เป้าหมาย**: เข้าใจเศรษฐศาสตร์ของเหรียญ

**TODO**:
- [ ] อ่านบทที่ 7-8: Tokenomics & Monetary Policy
- [ ] ศึกษา Bitcoin Halving
- [ ] ศึกษา EIP-1559

**Exercise**:
- [ ] Exercise 7.1: คำนวณ Total BTC Supply
- [ ] Exercise 7.2: Plot Inflation Rate
- [ ] Exercise 7.3: ออกแบบ Tokenomics Model

**Code**:
- [ ] `bitcoin_supply.py`
- [ ] `inflation_rate.py`
- [ ] `tokenomics_model.py`

**Deliverable**:
- [ ] Tokenomics Model (Excel/Python)
- [ ] Charts/Graphs
- [ ] รายงาน 3 หน้า

---

### สัปดาห์ที่ 3: Bitcoin Deep Dive

**TODO**:
- [ ] ติดตั้ง Bitcoin Core
- [ ] Sync Testnet Node
- [ ] สร้าง Wallet
- [ ] ส่ง Transaction แรก

**Checklist**:
- [ ] Node Syncing: _____ %
- [ ] Peers Connected: _____
- [ ] Balance: _____ BTC (Testnet)

---

### สัปดาห์ที่ 4: Ethereum Setup

**TODO**:
- [ ] ติดตั้ง Geth
- [ ] Sync Sepolia Node
- [ ] สร้าง Account
- [ ] ทดลอง JSON-RPC

**Checklist**:
- [ ] Geth Version: _____
- [ ] Sync Progress: _____ %
- [ ] RPC Working: Yes/No

---

## 🗓️ รายการงานรายสัปดาห์

### สัปดาห์ที่ 1-2: Blockchain Fundamentals
**Focus**: Part 1 (บทที่ 1-10)

**Monday-Tuesday**:
- [ ] บทที่ 1-2: Blockchain & Cryptography
- [ ] แบบฝึกหัด 1-2

**Wednesday-Thursday**:
- [ ] บทที่ 3-4: Consensus Mechanisms
- [ ] แบบฝึกหัด 3-4

**Friday-Saturday**:
- [ ] บทที่ 5-6: UTXO vs Account Model
- [ ] แบบฝึกหัด 5-6

**Sunday**:
- [ ] บทที่ 7-8: Tokenomics
- [ ] Review Week 1

**โปรเจกต์สัปดาห์**:
- [ ] Simple Blockchain Implementation

---

### สัปดาห์ที่ 3-4: Bitcoin Mastery
**Focus**: Part 2 (บทที่ 11-20)

**Week 3**:
- [ ] บทที่ 11-14: Bitcoin Internals
- [ ] ติดตั้ง Bitcoin Core
- [ ] Setup Testnet Node

**Week 4**:
- [ ] บทที่ 15-18: Transactions
- [ ] บทที่ 19-20: Lightning Network
- [ ] โปรเจกต์: Payment Processor

---

### สัปดาห์ที่ 5-6: Ethereum Mastery
**Focus**: Part 3 (บทที่ 21-30)

**Week 5**:
- [ ] บทที่ 21-24: EVM & Accounts
- [ ] ติดตั้ง Geth
- [ ] Setup Sepolia Node

**Week 6**:
- [ ] บทที่ 25-30: RPC, Events, ABI
- [ ] โปรเจกต์: Block Explorer

---

## 📊 รายการงานรายเดือน

### เดือนที่ 1: Foundations
**Parts**: 1-2 (บทที่ 1-20)

**Week 1-2**:
- [ ] Part 1: Blockchain Basics
- [ ] โปรเจกต์: Simple Blockchain

**Week 3-4**:
- [ ] Part 2: Bitcoin Deep Dive
- [ ] โปรเจกต์: Bitcoin Payment Processor

**Deliverables**:
- [ ] 2 โปรเจกต์เสร็จ
- [ ] รายงานรวม 15 หน้า
- [ ] Code บน GitHub

---

### เดือนที่ 2: Smart Contracts
**Parts**: 3-4 (บทที่ 21-40)

**Week 5-6**:
- [ ] Part 3: Ethereum Deep Dive
- [ ] โปรเจกต์: Block Explorer

**Week 7-8**:
- [ ] Part 4: Smart Contracts
- [ ] โปรเจกต์: ERC-20 + NFT

**Deliverables**:
- [ ] 4 โปรเจกต์รวม
- [ ] Deployed Contracts
- [ ] รายงานรวม 30 หน้า

---

### เดือนที่ 3: DeFi & Infrastructure
**Parts**: 5-6 (บทที่ 41-60)

**Deliverables**:
- [ ] DeFi Protocol
- [ ] NFT Marketplace
- [ ] Full Node Setup
- [ ] Monitoring Dashboard

---

## 🎯 เป้าหมายรายไตรมาส

### Q1 (เดือน 1-3): Foundations + Smart Contracts + DeFi
**Parts**: 1-6 (บทที่ 1-60)

**Learning Outcomes**:
- [ ] เข้าใจพื้นฐาน Blockchain
- [ ] ใช้งาน Bitcoin/Ethereum Node ได้
- [ ] เขียน Smart Contract ได้
- [ ] สร้าง DeFi Protocol พื้นฐาน

**Portfolio**:
- [ ] 10 โปรเจกต์
- [ ] 20 Deployed Contracts
- [ ] GitHub Profile น่าสนใจ

---

### Q2 (เดือน 4-6): Advanced Topics
**Parts**: 7-8 (บทที่ 61-80)

**Learning Outcomes**:
- [ ] เข้าใจ Layer-2 Solutions
- [ ] ทำ Cross-chain ได้
- [ ] Setup Data Indexing
- [ ] สร้าง Monitoring System

---

### Q3 (เดือน 7-9): Production & Projects
**Parts**: 9-10 (บทที่ 81-100)

**Learning Outcomes**:
- [ ] Deploy to Production อย่างปลอดภัย
- [ ] ทำ Security Audit
- [ ] สร้าง Full-stack DApp

**Capstone Projects**:
- [ ] Full DEX
- [ ] NFT Marketplace
- [ ] Trading Bot

---

## 🔥 Priority Tasks (ต้องทำก่อน!)

### High Priority
1. [ ] ติดตั้งเครื่องมือพื้นฐาน (Python, Node.js, Rust)
2. [ ] สร้าง GitHub Account (ถ้ายังไม่มี)
3. [ ] อ่าน Bitcoin Whitepaper
4. [ ] Setup Development Environment

### Medium Priority
1. [ ] ศึกษา Git/GitHub พื้นฐาน
2. [ ] เตรียม Hardware (ตรวจสอบ RAM, Storage)
3. [ ] หา Testnet Faucets
4. [ ] Join Discord/Telegram Communities

### Low Priority (ทำได้ตอนว่าง)
1. [ ] อ่าน Ethereum Whitepaper
2. [ ] ดู Tutorial Videos
3. [ ] Join Hackathons
4. [ ] Write Blog Posts

---

## 🐛 ปัญหาที่พบและแก้ไข

### ปัญหาที่พบ
_(บันทึกปัญหาที่เจอระหว่างเรียน)_

**Example**:
- **ปัญหา**: Bitcoin Core ไม่ Sync
- **สาเหตุ**: Firewall Block Port 8333
- **วิธีแก้**: เปิด Port 8333 ใน Firewall
- **สถานะ**: ✅ แก้ไขแล้ว

---

### คำถามที่ยังไม่ได้คำตอบ
_(เก็บคำถามไว้ถามใน Community หรือ Research ต่อ)_

**Example**:
1. [ ] ทำไม Ethereum ใช้ Account Model แทน UTXO?
2. [ ] MEV คืออะไรและทำงานอย่างไร?
3. [ ] ZK-Rollup ต่างจาก Optimistic Rollup อย่างไร?

---

## 📝 บันทึกความคืบหน้า

### Week 1 Progress
- **บทที่เรียนจบ**: 0/10
- **แบบฝึกหัดที่ทำ**: 0/10
- **โค้ดที่เขียน**: 0 ไฟล์
- **เวลาที่ใช้**: 0 ชั่วโมง

---

### Week 2 Progress
- **บทที่เรียนจบ**: 0/10
- **แบบฝึกหัดที่ทำ**: 0/10
- **โค้ดที่เขียน**: 0 ไฟล์
- **เวลาที่ใช้**: 0 ชั่วโมง

---

## 🎓 Learning Goals

### Short-term (1 เดือน)
- [ ] เข้าใจพื้นฐาน Blockchain
- [ ] ติดตั้ง Bitcoin/Ethereum Node ได้
- [ ] สร้าง Simple Smart Contract ได้

### Mid-term (3 เดือน)
- [ ] เขียน Smart Contract คล่อง
- [ ] Deploy Contract บน Testnet
- [ ] มีโปรเจกต์ 10 โปรเจกต์

### Long-term (6 เดือน)
- [ ] เรียนจบทั้ง 100 บท
- [ ] มี Portfolio สมบูรณ์
- [ ] พร้อมทำงาน Web3

---

## 💪 Motivation & Accountability

### เป้าหมายส่วนตัว
- **ทำไมต้องเรียน**: _____________
- **เป้าหมายหลัง จบคอร์ส**: _____________
- **Accountability Partner**: _____________

### Weekly Reflection
**สิ่งที่เรียนรู้สัปดาห์นี้**:
- _____________

**Challenges**:
- _____________

**Plan for Next Week**:
- _____________

---

## 🔄 Regular Reviews

### Daily Review (5 นาที)
- [ ] Review TODO ของวันนี้
- [ ] บันทึกสิ่งที่เรียนรู้
- [ ] วางแผนวันพรุ่งนี้

### Weekly Review (30 นาที)
- [ ] Review ความคืบหน้าสัปดาห์นี้
- [ ] Update TODO List
- [ ] วางแผนสัปดาห์หน้า

### Monthly Review (2 ชั่วโมง)
- [ ] Review ความคืบหน้าเดือนนี้
- [ ] ประเมินตัวเอง
- [ ] ปรับแผนถ้าจำเป็น

---

## 🎯 Next Actions (ทำเลยตอนนี้!)

1. [ ] ติดตั้ง Python 3.10+
2. [ ] ติดตั้ง Node.js 18+
3. [ ] สร้าง GitHub Account
4. [ ] Clone Repository
5. [ ] อ่านบทที่ 1

---

**Last Updated**: 2025
**Current Progress**: 0/100 บท (0%)
**Next Review Date**: _____________
