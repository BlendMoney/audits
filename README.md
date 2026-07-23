# Blend Protocol Security Audits

This directory contains all security audit reports for the Blend protocol. Blend is committed to the highest standards of security, and the protocol has undergone multiple independent security audits by reputable firms to ensure the safety and reliability of the codebase.

## Audit Reports

All audit reports are publicly available and can be found in this directory.

### 1. Initial Code Audit

- **Auditor**: Cantina
- **Date**: August 10, 2025
- **File**: `blend-25-08-10-0-cantinacode.pdf`
- **Scope**: Core protocol contracts, architecture, and smart contract security
- **Result**: No critical or high-risk vulnerabilities identified

### 2. Code Improvements Audit

- **Auditor**: Cantina (Sujith Somraaj)
- **Date**: September 29, 2025
- **File**: `blend-25-09-29-0-cantinacode.pdf`
- **Scope**: Intent Engine contract improvements (PR 47, 48, 49)
- **Result**: No critical, high, medium, or low severity issues

### 3. Cross-Chain Adapter Audit

- **Auditor**: Cantina (Rvierdiiev)
- **Date**: September 29, 2025
- **File**: `blend-25-09-29-1-cantinacode.pdf`
- **Scope**: Cross-chain infrastructure, `AcrossXChainAdapter` and `SwapAdapter` (PR 62)
- **Result**: No critical, high, or medium severity issues

### 4. Swap Adapter Security Assessment

- **Auditor**: Zellic
- **Date**: October 2, 2025
- **File**: `blend-25-10-02-0-zellic.pdf`
- **Scope**: Swap adapter implementations and temporal access controls (PR 68)
- **Result**: No critical, high, medium, or low severity issues

### 5. Swap Adapter Enhancement Audit

- **Auditor**: Cantina (Sujith Somraaj)
- **Date**: October 5, 2025
- **File**: `blend-25-10-05-0-cantinacode.pdf`
- **Scope**: Swap adapter enhancements and multi-hop swap functionality (PR 69)
- **Result**: No critical, high, or medium severity issues

### 6. Rate Limiting Enhancement Audit

- **Auditor**: Cantina (Sujith Somraaj)
- **Date**: October 10, 2025
- **File**: `blend-25-10-10-0-cantinacode.pdf`
- **Scope**: Rate limiting enhancements in Strategy Manager contract (PR 80)
- **Result**: No critical, high, medium, or low severity issues

### 7. Swap Adapter Security Review

- **Auditor**: Sherlock (PUSHO)
- **Date**: November 27-28, 2025
- **File**: `blend-25-12-05-0-sherlock.pdf`
- **Scope**: Swap adapter implementations (`SwapAdapter.sol` and `PriceLib.sol`)
- **Result**: 2 Low/Info issues identified and resolved (token sweeping functionality and code comment fixes)

### 8. Ostium Integration and Bundler3 Compatibility Audit

- **Auditor**: Sherlock (eeyore, montecristo)
- **Date**: January 12-15, 2026
- **File**: `blend-26-01-22-0-sherlock.pdf`
- **Scope**: Ostium vault controllers integration and Morpho Bundler3 adapter compatibility (`OstiumVaultController.sol`, `SwapAdapter.sol`, `VaultToVaultAction.sol`, `BalanceReplacementAdapter.sol`)
- **Result**: 2 Medium, 17 Low/Info issues identified and resolved (rebalance validation logic, pending order management, swap adapter improvements)

### 9. Cross-Chain Infrastructure Security Review

- **Auditor**: Sherlock (oot2k, thekmj)
- **Date**: March 3-5, 2026
- **File**: `blend-26-03-10-0.sherlock.pdf`
- **Scope**: Cross-chain infrastructure updates covering `AcrossXChainAdapter.sol`, `CCTPXChainAdapter.sol`, `XChainVaultAction.sol`, `BlendSafeFactory.sol`, `MorphoVaultLib.sol`, and `PriceLib.sol`
- **Result**: 5 Low/Info issues identified, with 3 resolved and 2 acknowledged (CCTP finality threshold, executor-controlled slippage assumptions, pragma consistency, adapter dust invariant, and `PriceLib.normalize()` cleanup)

### 10. User Withdraw Controller Security Review

- **Auditor**: Sherlock (oot2k, thekmj)
- **Date**: April 29 - May 1, 2026
- **File**: `blend-26-05-04-0.sherlock.pdf`
- **Scope**: User withdraw controller, delegate controller, and supporting libraries (`UserWithdrawController.sol`, `DelegateController.sol`, `MorphoVaultLib.sol`, `PriceLib.sol`, `StrategyManager.sol`, `RebalanceTypes.sol`, `StrategyTypes.sol`)
- **Result**: No critical, high, medium, or low severity issues

### 11. Cross-Chain Adapter and Withdraw Controller Security Review

- **Auditor**: Sherlock (deth, montecristo)
- **Date**: June 10-12, 2026
- **File**: `blend-26-06-12-0.sherlock.pdf`
- **Scope**: Cross-chain adapters and user withdraw infrastructure (`AcrossXChainAdapter.sol`, `CCTPXChainAdapter.sol`, `OFTXChainAdapter.sol`, `UserWithdrawVaultAction.sol`, `XChainVaultAction.sol`, `IXChainAdapterController.sol`, `DeallocateLib.sol`, `PriceLib.sol`, `UserWithdrawController.sol`)
- **Result**: 1 Medium, 1 Low/Info issue identified, all resolved (drain-mode cross-chain sweep DoS from refunded dust, expired Across fill deadline locking deposits)

### 12. AllowlistedSwapAdapter Security Review

- **Auditor**: yAudit (panda, adriro)
- **Date**: June 26, 2026
- **File**: `blend-26-06-26-0-yaudit.pdf`
- **Scope**: AllowlistedSwapAdapter contract (`AllowlistedSwapAdapter.sol`, `SwapAdapter.sol`)
- **Result**: No critical, high, medium, or low severity issues; 5 informational findings acknowledged (stale adapter balances, dusting DoS, persistent approvals, Bundler3 caller bypass, Safe withdrawal power)

## File Naming Convention

Audit reports follow the naming pattern: `blend-YY-MM-DD-N-auditor.pdf`

- `YY-MM-DD`: Date of the audit report
- `N`: Sequential number for audits on the same date (0, 1, 2, etc.)
- `auditor`: Name of the auditing firm (e.g., `cantinacode`, `zellic`)

## Security Summary

Across all audits, Blend has demonstrated:

- ✅ Zero critical or high-risk vulnerabilities across all audits
- ✅ All identified Medium and Low/Info findings resolved or acknowledged
- ✅ Prompt remediation of identified issues
- ✅ Mature and well-maintained codebase
- ✅ Strong security posture across all protocol components

## Additional Resources

For more detailed information about each audit, including key findings and areas reviewed, please see:

- **Documentation**: [https://docs.blend.money/resources/audits](https://docs.blend.money/resources/audits)
- **Public Website**: The audits page on the Blend documentation site

## Contact

For questions about security audits or to report security issues, please contact the Blend team through the appropriate security channels.
