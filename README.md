# 🏛️ Charity DAO

## 📌 Description
**Charity DAO** is a Web3 mini-project designed to bring transparency and democratization to the donation process.  
Through smart contracts, DAO members can submit donation proposals, vote using a governance token (**CHARITY token**), and automatically execute the winning proposal.  
All activities are recorded on the blockchain, ensuring **transparency, security, and immutability**.

---

## ✨ Benefits of Charity DAO
- **Transparency**: Every proposal, vote, and transaction is recorded on the blockchain and can be publicly verified.  
- **Decentralization**: Donation decisions are made collectively through voting, not by a single authority.  
- **Security**: Smart contracts enforce execution automatically without manual interference.  
- **Fairness**: Each member has equal voting power (1 token = 1 vote).  
- **Portfolio Value**: As a mini-project, this demonstrates knowledge of **DAO, smart contracts, and Web3 governance**.

---

## 🔄 Business Flow
1. **Member Creates Donation Proposal**  
   A DAO member submits a proposal with donation details and recipient wallet address (dummy/testnet).  

2. **Distribution of Voting Tokens (CHARITY Token)**  
   DAO distributes `CHARITY` tokens to members as voting rights.  

3. **On-chain Voting**  
   Members use their tokens to vote for submitted proposals.  

4. **Smart Contract Counts Votes**  
   After the voting period, the smart contract tallies votes for each proposal.  

5. **Winning Proposal Execution**  
   The proposal with the most votes is automatically executed.  

6. **Dummy Fund Transfer**  
   The smart contract transfers dummy funds from the DAO treasury to the winning proposal’s wallet address.  

7. **Blockchain Record**  
   The entire process (proposal → voting → execution) is permanently stored on the blockchain, ensuring transparency and immutability.  

---

## 🛠️ Tools for Development

### 🔧 Backend (Smart Contract)
- **Rust** → Main programming language for the smart contract.  
- **Frameworks/Platforms**:  
  - [**Near Protocol**](https://near.org/) → beginner-friendly, free testnet, decent documentation.  
  - [**Solana + Anchor Framework**](https://book.anchor-lang.com/) → high performance, slightly more complex.  

### 🎨 Frontend (User Interface)
- **Recommended Frameworks**:  
  - **Next.js (React Framework)** → modern, easy wallet integration.  
  - Styling: **TailwindCSS** with **Glassmorphism Dark Theme** for a futuristic look.  
  - Charts: **Recharts** or **Chart.js** to display voting results.  

### 🔗 Web3 Integration
- **Wallet Integration**:  
  - [**Near API JS**](https://docs.near.org/tools/near-api-js) (for Near).  
  - [**Solana Web3.js**](https://solana-labs.github.io/solana-web3.js/) (for Solana).  

### ⚙️ Development Tools
- **Remix IDE** (for Solidity experiments if comparing with Ethereum).  
- **Rust & Cargo** (for building smart contracts).  
- **GitHub** (for documentation and showcasing the project).  

---

## 🚀 Next Steps (Mini-Project Roadmap)
1. Setup environment (Rust + Near CLI).  
2. Develop a simple smart contract to:  
   - Create proposals.  
   - Vote on proposals.  
   - Execute winning proposals.  
3. Deploy to **Near Testnet**.  
4. Build a simple frontend (React/Next.js) for user interaction.  
5. Document results and demo as a **Web3 portfolio project**.  

---

## 📖 References
- [NEAR Protocol Documentation](https://docs.near.org/)  
- [Solana Anchor Book](https://book.anchor-lang.com/)  
- [Rust Language](https://www.rust-lang.org/)  
