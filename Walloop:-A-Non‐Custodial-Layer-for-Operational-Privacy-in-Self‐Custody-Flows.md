**Version:** 1.0 (Feb 13, 2026)  
**Author:** Walloop Core Team  

---

## Abstract
Public blockchains make transactions universally verifiable, but that same transparency enables **address, balance, and transaction-history correlation**. For self-custody users, this becomes a practical problem: when a “main” destination address is reused, it can unintentionally expose patterns and financial information that may be misused by third parties.

In parallel, it is common for ecosystem services to keep operational records and, in some cases, to associate account data with deposit and withdrawal flows. This is not inherently problematic; however, **exposure surface increases** when datasets and wallet endpoints become correlatable—meaning the impact of security incidents (such as data leaks or unauthorized access) can grow.

**Walloop** proposes a **non-custodial execution layer** that increases operational privacy by **preventing the user’s final destination address** from becoming a recurring public endpoint. For each transaction, Walloop issues a **unique sterile address**, orchestrates processing through infrastructures such as **Lightning and Liquid** (subject to availability and policy), and settles funds to the **destination address** controlled by the user. The goal is to enhance privacy and user security for legitimate self-custody use, while maintaining a posture consistent with sound risk and compliance practices.

---

## 1. Introduction
In traditional finance, transaction history is not publicly indexable by default. In public blockchains, it is. Addresses are pseudonyms, yet in practice they can become persistent identifiers when:
- they are reused;
- they receive recurring funds from multiple sources; or
- they appear in contexts that make identity linkage more likely (e.g., accounts, integrations, and operational workflows).

Most self-custody users are not seeking “anonymity.” They want **basic operational privacy**: not turning their wallet into a public profile of wealth and behavioral patterns.

Walloop is designed to reduce exposure caused by address reuse, without claiming to operate against laws or ecosystem protections. The focus is **security and privacy for legitimate users**.

---

## 2. Problem
### 2.1 Transparency and correlation
On public blockchains, any observer can:
- track inflows and outflows for an address;
- approximate balances; and
- build relationships between addresses using value and timing patterns.

When an address is reused as the recurring destination endpoint, it becomes an “anchor” for correlation.

### 2.2 Privacy is operationally costly
Best practices exist (new addresses, separating contexts, avoiding predictable patterns), but they require discipline and technical knowledge. For many users, that becomes a permanent cognitive and operational burden.

### 2.3 Exposure surface across ecosystem services (soft framing)
Services that process crypto flows often need operational records. In some cases, those records may include account data and transaction endpoints. As **address reuse** increases and **data centralization** grows, the user’s exposure surface can increase in the event of security incidents (e.g., leaks or unauthorized access).  
Walloop’s objective is to **reduce user-side exposure** by preventing the final destination address from becoming a recurring operational identifier.

---

## 3. Design Goals
1. **Non-custodial by design:** the user defines and controls the destination address.  
2. **One sterile address per transaction:** a new inbound address is issued for each operation.  
3. **Reduce correlation:** prevent the destination address from appearing as a recurring public endpoint.  
4. **Simplicity:** operational privacy without requiring expert behavior.  
5. **Data minimization:** collect and retain only what is necessary for safe and reliable operation.  
6. **Responsible posture:** the system is not designed to bypass controls; it is designed to protect legitimate users from unnecessary exposure.

---

## 4. System Overview
Walloop is a layer between a user’s intent and final settlement.

**Components (high level):**
- **Transaction Coordinator:** creates and tracks the lifecycle of each transaction.  
- **Sterile Address Factory:** issues a unique sterile address per transaction.  
- **Deposit Watcher:** detects deposits and required confirmations.  
- **Routing & Settlement Engine:** selects and executes processing and settlement routes.  
- **Policy Engine:** applies limits, technical rules, and anti-abuse controls.  
- **Audit & Observability:** logs and metrics focused on integrity and debugging, with minimal retention.

---

## 5. Trust and Threat Model
### 5.1 Actors
- **User (U):** controls keys of the destination address.  
- **Walloop (W):** coordinates sterile addresses and the execution flow.  
- **Networks (N):** settlement infrastructures (e.g., Lightning/Liquid).  
- **Observers (O):** third parties analyzing public data (blockchain and public metadata).

### 5.2 Relevant threat objective
An observer attempts to correlate:
- inbound address(es) ↔ the user’s final destination address; and/or  
- multiple transactions of the same user over time.

Walloop aims to make such correlation **less direct and less recurring**, primarily by removing the destination address from being a repeated public receiving endpoint.

---

## 6. Transaction Lifecycle
The description below is conceptual:

1. **Creation:** the user defines asset, amount, and destination address.  
2. **Issuance:** Walloop generates `A_sterile(Tx)` (a unique sterile inbound address).  
3. **Deposit:** the user deposits to `A_sterile(Tx)`.  
4. **Confirmation:** the system detects the deposit and applies confirmation/policy rules.  
5. **Processing:** the engine executes routing and required steps.  
6. **Settlement:** funds are delivered to the destination `A_dest`.  
7. **Closure:** `A_sterile(Tx)` is not reused.

---

## 7. Sterile Addresses
Sterilization is the primary mechanism:

- **Uniqueness:** `A_sterile(Tx_i) ≠ A_sterile(Tx_j)`  
- **No reuse:** each sterile address is disposable and bound to a single transaction  
- **Context separation:** the destination address does not need to be exposed publicly as a recurring endpoint

The practical effect is lowering the chance that a “main” wallet address becomes a stable identifier over time.

---

## 8. Routing and Settlement (Lightning and Liquid)
Walloop uses settlement infrastructures that may vary by availability, cost, and operational policy.

- **Lightning:** favors fast settlement and efficiency in certain contexts.  
- **Liquid:** may be used as an alternative route depending on technical and availability constraints.

This whitepaper does not mandate a single route. The implementation selects routes based on:
- network health and capacity;
- estimated cost;
- policy controls (limits, thresholds);
- reliability objectives.

---

## 9. Fee Model
Walloop may charge a convenience fee for services such as:
- issuing and managing sterile addresses;
- deposit detection and confirmations;
- multi-network orchestration and settlement;
- observability and operational guarantees.

Fees may be defined as:
- a percentage of volume,
- with per-transaction floors/ceilings, and
- adjustments by urgency and route.

---

## 10. Data Policy, Controls, and Compliance Posture
### 10.1 Principle: data minimization
Walloop is designed to operate with **minimal sensitive data**, reducing exposure surface. The focus is to keep only what is necessary for:
- flow integrity;
- abuse prevention;
- customer support and operational auditing.

### 10.2 Security and anti-abuse controls (responsible language)
The system applies technical controls such as:
- per-transaction and rolling-window limits;
- rate limiting and malicious automation detection;
- pipeline integrity validations (idempotency, state consistency);
- network/asset operational rules based on availability.

### 10.3 Interaction with regulated integrations
In scenarios where external rails or partners require additional procedures (for example, requirements from regulated providers), the recommended design is to address those needs **within the appropriate partner layer**, while keeping Walloop as a non-custodial operational privacy and orchestration engine.

**Stated objective:** protect legitimate users’ privacy and security, without positioning the product as an evasion mechanism.

---

## 11. Security
### 11.1 Objectives
- prevent accidental reuse of sterile addresses;
- preserve state integrity (deposit detected, processed, settled);
- mitigate network failures and event inconsistencies.

### 11.2 Measures (high level)
- **Idempotency:** each step can be safely retried without side effects.  
- **Separation of responsibilities:** components are isolated by function.  
- **Observability:** state auditing and alerting.  
- **Resilience:** safe reprocessing and route fallback where applicable.

---

## 12. Privacy Considerations
Walloop improves operational privacy primarily by:
- reducing recurrence of the destination address as a public endpoint; and
- reducing trivial direct links between transactions.

Walloop **does not promise absolute anonymity**. Privacy depends on the threat model, user behavior, and network properties. The goal is to reduce exposure and make correlation less direct, within a responsible design.

---

## 13. WALL Token (Optional Utility Appendix)
This appendix describes token utility within the Walloop ecosystem.

### 13.1 Primary utility
**Progressive fee discounts:** users holding WALL may receive discounts on convenience fees according to tiers.

### 13.2 Initial parameters (project reference)
- **Total supply:** 5,000,000 WALL  
- **Public Sale:** 15%  
- **Liquidity:** 20%  

Other allocations (team, treasury, ecosystem, advisors) should include clear vesting and transparency to align incentives and reduce volatility.

*(This document is not an offer or investment advice.)*

---

## 14. Roadmap (Macro)
1. **MVP:** sterile address per transaction + full deposit → settlement flow.  
2. **Optimization:** multi-route improvements, UX refinement, observability, reliability.  
3. **Scale:** broader network/asset coverage and finer-grained operational policies.  
4. **Utility:** WALL discount tiers and long-term sustainability mechanisms.

---

## 15. Conclusion
Walloop proposes a non-custodial system that increases operational privacy through a simple mechanism: **sterile addresses per transaction** and **orchestrated settlement**, so the user’s final destination address does not become a recurring public identifier. The focus is to protect legitimate self-custody users from unnecessary wallet exposure and financial pattern leakage, while maintaining a responsible posture aligned with security and operational best practices.

---

## Appendix A — Glossary
- **Self-custody:** the user controls private keys.  
- **Sterile address:** a disposable address used for a single flow.  
- **Correlation:** linking inputs/outputs/entities using public signals.  
- **Settlement:** final delivery of funds to the destination.
