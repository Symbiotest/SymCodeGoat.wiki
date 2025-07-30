# Improper Authentication

| Property |  |
|:-----------|-------|
| Language | ![javascript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000) |
| Severity | ![high](https://img.shields.io/badge/High-important) |
| CWE | [CWE-287: Improper Authentication](https://cwe.mitre.org/data/definitions/287.html) |
| Confidence Level | Medium |
| Impact Level | High |
| Likelihood Level | Medium |

## Description

The Intercom Messenger is being initialized with user identifiers (like email or user_id) but without a user_hash for identity verification. This leaves user sessions unprotected and allows anyone to impersonate another user by guessing or providing their identifier.

## Impact

Without a user_hash, attackers can easily access other users' Intercom conversations and sensitive information by supplying someone else's email or user_id. This can lead to unauthorized access, privacy breaches, and compromise of user data within your application.

