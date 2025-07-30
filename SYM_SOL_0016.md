# Improper Access Control

| Property |  |
|:-----------|-------|
| Language | solidity |
| Severity | ![high](https://img.shields.io/badge/High-important) |
| CWE | [CWE-284: Improper Access Control](https://cwe.mitre.org/data/definitions/284.html) |
| Confidence Level | Medium |
| Impact Level | High |
| Likelihood Level | High |

## Description

The custom ERC721 contract's _transfer() function does not check if the caller is the owner or an approved account before transferring tokens. This lack of access control allows anyone to transfer NFTs without proper authorization.

## Impact

Without these checks, attackers could transfer or steal NFTs from any user, leading to unauthorized asset loss, financial damage, and loss of trust in the contract. This vulnerability puts all token holders at risk of having their NFTs taken without consent.

