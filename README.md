<p align="center">
  <img src="https://img.shields.io/badge/version-2.2.1-blue" alt="version">
  <img src="https://img.shields.io/badge/platform-Java-red" alt="platform">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="license">
  <img src="https://img.shields.io/badge/use-authorized%20testing%20only-orange" alt="use">
</p>

<h1 align="center">👻 Ghost Bits</h1>
<p align="center"><strong>Java char→byte Truncation Research Tool · WAF Effectiveness Validation · Lightweight Cross-Platform Transcoder</strong></p>

---

> ⚠️ **Disclaimer**
>
> This tool is intended solely for **authorized security testing, security research, red-team exercises, and educational purposes**. Users must obtain explicit written authorization from the target system owner. Unauthorized use is strictly prohibited and may violate applicable laws.

---

## What is this?

Java's `char` (16-bit Unicode) to `byte` (8-bit) narrowing conversion **silently discards the upper 8 bits**, keeping only the lower byte. This low-level behavior can cause security devices (WAF/IPS) to miss threats at the Unicode layer while the Java backend reconstructs dangerous semantics at the byte layer.

This tool helps security researchers:
- **Validate WAF/IPS detection coverage against Unicode ghost characters**
- **Reproduce and analyze Java narrowing truncation risks**
- **Audit codebases for vulnerable `(byte)ch` patterns**

---

## Quick Start

```
Open Ghostbits2.2.1.html → Paste payload → Encode → Use in authorized tests
```

| Mode | Description |
|:---|------|
| Desktop | Fixed sidebar, 12 template groups, one-click generation |
| Mobile | Top bar + slide-out drawer, full translation features |

---

## How It Works

```java
// All of these Java patterns are at risk
(byte) ch
ch & 0xFF
OutputStream.write(ch)
ByteArrayOutputStream.write(ch)
```

```
Unicode U+0141 (L)  →  WAF sees: harmless character
                    →  Java (byte)ch: lower 8 bits = 0x41 = 'A'
                    →  Security semantics may be altered
```

---

## Template Matrix

| Scenario | Example Payload | Java Components |
|---------|---------------|----------------|
| SQL Keyword | `AND->ŅŎń`, `UNION->ŕŎŉŏŎ` | JDBC |
| File Extension | `.jsp->ŮŬŴŰ` | Servlet/Spring MVC |
| Path Traversal | `../->ĮĮį` (U+012E,012F) | File download endpoints |
| CRLF Injection | `\r\n->ÝŠ` (U+010D,010A) | Mail/HTTP headers |
| Script Tags | `script->ŴŨŲŪŰŵ` | XSS Filters |
| Expression RCE | `exec->ŅŸŤŨ` | OGNL/SpEL Engines |

---

## Related Research

| Reference | Component |
|-----|---------|
| CVE-2025-41242 | Spring Framework URI Decoding |
| CVE-2023-32315 | Openfire Admin Console |
| CVE-2024-36401 | GeoServer JXPath Expression |
| Black Hat Asia 2026 | *"Cast Attack: Ghost Bits in Java"* |

---

## Environment

Only applicable to **Java-based** targets (Tomcat / Jetty / Spring / Struts2 / GeoServer / Openfire). PHP, .NET, and Python stacks are not affected.

---

<p align="center">
  <sub>Author: <strong>Azursnow</strong> · Bug Reports: 1209643194@qq.com</sub><br>
  <sub>For authorized security testing and research only.</sub>
</p>
