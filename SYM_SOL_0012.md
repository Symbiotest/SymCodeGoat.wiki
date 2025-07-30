# Improper Access Control

| Property |  |
|:-----------|-------|
| Language | solidity |
| Severity | ![high](https://img.shields.io/badge/High-important) |
| CWE | [CWE-284: Improper Access Control](https://cwe.mitre.org/data/definitions/284.html) |
| Confidence Level | Low |
| Impact Level | High |
| Likelihood Level | High |

## Description

The contract allows anyone to update oracle price data without any access restrictions. This means that untrusted users can submit arbitrary price information to the system.

## Impact

An attacker could manipulate price data, leading to incorrect asset valuations, potential financial loss, and exploitation of trading or lending mechanisms reliant on these prices. This can result in stolen funds, market manipulation, or collapse of trust in the platform.

