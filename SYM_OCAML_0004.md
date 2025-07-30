# Resource Management Errors (4.12)

| Property |  |
|:-----------|-------|
| Language | ocaml |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-399: Resource Management Errors (4.12) |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

Creating a Hashtbl without enabling randomization makes it vulnerable to predictable hash collisions. This can allow attackers to intentionally create many keys that hash to the same value, slowing down table operations.

## Impact

If exploited, an attacker could degrade application performance or cause a denial of service by overloading the hash table, leading to slow responses or unavailability. This can affect the reliability and responsiveness of your service.

