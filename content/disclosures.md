---
title: "Disclosures"
description: "Security vulnerabilities I found and reported, with CVE IDs, severity and status."
layout: single
ShowToc: false
ShowReadingTime: false
---

Vulnerabilities I have found and reported through coordinated disclosure. Each one was reported privately to the vendor and is listed here only after a fix shipped and the CVE was published. Scores are the CVSS 3.1 base scores CISA assigned on each CVE record (Apple does not publish scores). Follow each link for the canonical record.

## Apple Security Bounty

Credited by Apple for eight vulnerabilities across iOS, iPadOS, macOS, tvOS, visionOS and watchOS (2026).

| CVE | Component | Type | Severity | Fixed in | Record |
|---|---|---|---|---|---|
| <span class="cve">CVE-2026-64691</span> | GPU Drivers | Buffer overflow (CWE-120) | <span class="sev sev-critical">Critical 9.8</span> | macOS Tahoe 26.6 | [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-64691) |
| <span class="cve">CVE-2026-84607</span> | Kernel | Race condition (CWE-362) | <span class="sev sev-high">High 7.8</span> | iOS/iPadOS 26.7 & 27, macOS 15.8 / 26.7 / 27, tvOS / visionOS / watchOS 27 | [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-84607) |
| <span class="cve">CVE-2026-112536</span> | Kernel | Out-of-bounds write (CWE-787) | <span class="sev sev-high">High 7.7</span> | macOS Golden Gate 27.2, Sequoia 15.8.2, Tahoe 26.7.2 | [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-112536) |
| <span class="cve">CVE-2026-28983</span> | LaunchServices | Type confusion (CWE-843) | <span class="sev sev-high">High 7.5</span> | iOS/iPadOS 18.7.9 & 26.5, macOS 14.8.8 / 15.7.8 / 26.5, tvOS / visionOS / watchOS 26.5 | [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-28983) |
| <span class="cve">CVE-2026-64736</span> | Kernel | Out-of-bounds access (CWE-125/787) | <span class="sev sev-high">High 7.1</span> | iOS/iPadOS 26.6.1, macOS 15.8 / 26.6.2, tvOS / visionOS / watchOS 27 | [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-64736) |
| <span class="cve">CVE-2026-112525</span> | Kernel | Out-of-bounds read (CWE-125) | <span class="sev sev-high">High 7.1</span> | macOS Golden Gate 27.2, Sequoia 15.8.2, Tahoe 26.7.2 | [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-112525) |
| <span class="cve">CVE-2026-43739</span> | Kernel | Out-of-bounds write (CWE-787) | <span class="sev sev-medium">Medium 5.5</span> | iOS, iPadOS, macOS, tvOS, visionOS & watchOS 26.6 | [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-43739) |
| <span class="cve">CVE-2026-43816</span> | Kernel | Out-of-bounds write (CWE-787) | <span class="sev sev-medium">Medium 5.5</span> | iOS, iPadOS, macOS, tvOS, visionOS & watchOS 26.6 | [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-43816) |

## Disclosure policy

- I report to the vendor's security team and follow coordinated disclosure.
- I publish details only after a fix is released and the advisory is public.
- I only test systems I am authorised to test, and I do not retain any user data I come across.

To report an issue in one of my own projects, email [dautovri@outlook.com](mailto:dautovri@outlook.com).
