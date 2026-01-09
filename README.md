# Truebit Post-Mortem Security Audit

This repository contains a comprehensive post-mortem analysis of a security incident involving the Truebit protocol smart contracts on the Ethereum blockchain.

## 📋 Overview

This security audit documents a real-world exploit that occurred on Truebit's smart contract system. The repository includes decompiled smart contracts, security analysis documentation, and methodology details for understanding how the attack was executed and how similar vulnerabilities can be prevented.

## 📂 Repository Contents

### Smart Contracts

- **`compromised_contract.txt`** - Decompiled bytecode of the Truebit contract that was exploited
  - Contract Address: `0xc186e6f0163e21be057e95aa135edd52508d14d3`
  - Contains TRU token purchase/sale mechanisms, role-based access control, and reserve management
  - Key functions: `buyTRU()`, `sellTRU()`, `getPurchasePrice()`, `getRetirePrice()`, `withdrawETH()`

- **`attacker_contract.txt`** - Decompiled bytecode of the malicious contract used in the exploit
  - Contract Address: `0x1De399967B206e446B4E9AeEb3Cb0A0991bF11b8`
  - Contains the attack logic that exploited vulnerabilities in the compromised contract

### Documentation

- **`truebit_security_audit.pdf`** - Main security audit report detailing findings and vulnerabilities
- **`truebit_security_audit_appendix.pdf`** - Supplementary information and detailed technical analysis
- **`truebit_methodology_appendix.pdf`** - Methodology used for the security audit and investigation

## 🔍 Attack Overview

The attack involved:

1. **Target Contract**: Truebit's smart contract managing TRU token economics and reserves
2. **Primary Vulnerability**: **Integer Overflow and Wraparound** - The main exploit exploited arithmetic operations that could overflow and wrap around to unexpected values, particularly in pricing calculations and reserve management
3. **Attack Vector**: The attacker deployed a malicious contract that triggered integer overflow/wraparound conditions in the pricing functions and reserve calculations, allowing manipulation of token economics

### Additional Vulnerabilities Discovered

During the security analysis, additional vulnerabilities were identified beyond the overflow/wraparound issue that was actively exploited. These findings are documented in the audit reports for comprehensive security assessment.

### Key Components of the Compromised Contract

- **Role-Based Access Control**: Implemented using OpenZeppelin's AccessControl pattern
  - `SOLVER` role
  - `SOLVER_ADMIN` role
  - `IPFS_ADMIN` role
  - `DEFAULT_ADMIN_ROLE`

- **Token Economics**:
  - Dynamic pricing based on token supply and reserve
  - OPEX (Operational Expenditure) cost mechanism
  - Reserve management system

- **Critical Functions**:
  - `buyTRU()` - Purchase TRU tokens with ETH
  - `sellTRU()` - Sell TRU tokens for ETH
  - `getPurchasePrice()` - Calculate token purchase price
  - `getRetirePrice()` - Calculate token sale price
  - `withdrawETH()` - Admin function to withdraw ETH from contract

## 🎯 Educational Purpose

This repository serves as:

- **Case Study**: Real-world example of smart contract vulnerabilities
- **Learning Resource**: Understanding attack vectors and exploitation techniques
- **Security Reference**: Best practices for auditing similar DeFi protocols
- **Post-Mortem Analysis**: Documentation of incident response and investigation

## 🛠️ Technical Details

### Technologies Involved

- **Blockchain**: Ethereum Mainnet
- **Language**: Solidity (contracts are provided as decompiled bytecode)
- **Standards**: ERC-20 token standard, AccessControl pattern
- **Tools Used**: Etherscan, Online Solidity Decompiler

### Contract Interactions

The attack exploited integer overflow/wraparound through complex interactions between:
- The Truebit contract's pricing mechanisms (arithmetic operations on reserves and token supply)
- Reserve calculations (addition/multiplication operations that could overflow)
- Token minting/burning functions (supply calculations vulnerable to wraparound)
- Price computation functions (`getPurchasePrice()`, `getRetirePrice()`) that performed unsafe arithmetic

The attacker's contract manipulated these calculations to trigger overflow conditions that resulted in favorable pricing, allowing them to extract value from the protocol.

### Vulnerable Code Path: getPurchasePrice Function Chain

The overflow vulnerability was specifically exploited through the `getPurchasePrice()` function and its call chain:

#### Function: func_1446 (getPurchasePrice)

**Price Calculation Function** that contained the vulnerable code path:

- **Bytecode Start**: `0x1446`
- **Decompiled Lines**: 1177-1222
- **Vulnerability**: Calls `func_18EF` (multiply) at line 1213, which inherits overflow vulnerability

**Function Call Chain:**

```
getPurchasePrice(uint256 amount) returns (uint256)
├── TRU_TOKEN.totalSupply()           // Get token supply
├── func_18EF(supply, supply)         // ⚠️ VULNERABLE: supply² (can overflow)
│   └── Multiplies supply by itself without overflow checks
├── func_150D(storage[0x98], var6)    // Multiply by amount
├── func_151B(supply, var4)           // Additional calculations
└── func_154F(amount, supply, var3)   // Final price calculation
```

**Critical Vulnerability Location:**

- **Bytecode Address**: `0x150C`
- **Opcode Sequence**:
  ```
  150C 60 PUSH1 0x18ef    // Push func_18EF address
  150E 56 JUMP            // Jump to multiply function
  ```

**The Vulnerability:**

The `func_18EF` function performs multiplication (`supply * supply`) without overflow protection. When the token supply reaches a certain threshold, squaring the supply value causes an integer overflow that wraps around to an unexpected value, leading to incorrect price calculations.

**Pseudo-code of the vulnerable operation:**

```solidity
function func_1446(uint256 amount) returns (uint256) {
    // Line 1177-1203: Get total supply from TRU token
    uint256 supply = TRU_TOKEN.totalSupply();
    
    // Line 1205-1216: Calculate price components
    // CRITICAL: This chain includes the vulnerable multiplication
    
    // Line 1213: Calls func_18EF (vulnerable multiply)
    var6 = func_18EF(supply, supply);      // supply² (can overflow)
    var4 = func_150D(storage[0x98], var6); // Multiply by amount
    var3 = func_151B(supply, var4);        // More calculations
    return func_154F(amount, supply, var3); // Final price
}
```

This vulnerable multiplication propagates through the entire price calculation chain, resulting in manipulated token purchase prices that the attacker could exploit.

## 🔐 Security Lessons

Key takeaways from this incident:

### Primary Lesson: Integer Overflow/Wraparound Protection

1. **Integer Overflow Protection**: **CRITICAL** - Always use SafeMath libraries or Solidity 0.8+ built-in overflow protection for all arithmetic operations
   - The main exploit leveraged integer overflow/wraparound in pricing calculations
   - Arithmetic operations on large numbers can wrap around to unexpected values
   - Always validate inputs and use checked arithmetic operations
   - Test edge cases with maximum/minimum values

### Additional Security Considerations

2. **Reentrancy Protection**: Ensure proper checks-effects-interactions pattern (identified during analysis)
3. **Price Oracle Manipulation**: Be aware of internal price calculation vulnerabilities (identified during analysis)
4. **Access Control**: Properly implement and test role-based permissions (identified during analysis)
5. **Economic Attack Vectors**: Consider game-theoretic implications of token economics (identified during analysis)
6. **Formal Verification**: Critical DeFi contracts should undergo formal verification
7. **Audit Importance**: Regular third-party security audits are essential to catch vulnerabilities before exploitation

## 📚 Further Reading

For detailed analysis of the vulnerability and attack methodology, please refer to the PDF documents included in this repository:

1. Start with `truebit_security_audit.pdf` for the main findings
2. Review `truebit_methodology_appendix.pdf` for investigation techniques
3. Consult `truebit_security_audit_appendix.pdf` for in-depth technical details

## ⚠️ Disclaimer

This repository is for **educational and research purposes only**. The contracts and analysis provided here are meant to:

- Improve understanding of smart contract security
- Help developers avoid similar vulnerabilities
- Contribute to the security knowledge base of the Web3 community

**Do not use this information for malicious purposes.** Always conduct security research ethically and responsibly.

## 🔗 Contract Links

- **Compromised Contract**: [0xc186e6f0163e21be057e95aa135edd52508d14d3](https://etherscan.io/address/0xc186e6f0163e21be057e95aa135edd52508d14d3)
- **Attacker Contract**: [0x1De399967B206e446B4E9AeEb3Cb0A0991bF11b8](https://etherscan.io/address/0x1De399967B206e446B4E9AeEb3Cb0A0991bF11b8)

## 📞 Contact & Contributions

This is a research and documentation repository. If you have additional insights or corrections regarding this security incident, contributions are welcome through pull requests.

## 📄 License

This repository is provided as-is for educational purposes. The smart contract bytecode is publicly available on the Ethereum blockchain.

---

**Note**: This is a post-mortem analysis of an actual security incident. Always practice responsible disclosure and ethical security research.
