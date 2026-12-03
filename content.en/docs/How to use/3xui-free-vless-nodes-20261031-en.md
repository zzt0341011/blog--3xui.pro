---
title: "3x-ui Free VLESS Nodes Share (Last Updated December 3, 2026)"
description: "Risk analysis of free VLESS nodes, filtering recommendations, and the latest node list. Also includes recommended traffic-based paid airport services for long-term stable use."
keywords:
  - free VLESS nodes
  - 3x-ui free nodes
  - VLESS node share
  - free proxy risks
  - airport recommendation
  - traffic-based airport
weight: 10
---

# 3x-ui Free VLESS Nodes Share (Last Updated December 3, 2026)

## 1. Can You Use Free VLESS Nodes?

| Risk | Specific Manifestation | Severity |
| --- | --- | --- |
| Privacy leakage | Operator may record connection IP, time, target domain and other metadata | High |
| Traffic monitoring | Operator can observe unencrypted network communications | High |
| Malicious DNS | Domain names may be resolved to phishing or malicious websites | High |
| Man-in-the-middle attack | Insecure TLS configuration may allow communication to be intercepted or tampered with | High |
| Sudden node failure | Free nodes frequently change IP, port or password | Medium |
| Account security | May lure you to visit fake websites and enter account credentials | High |
| Unstable lines | Congestion, rate limiting and disconnections during peak hours | Medium |

**Special Reminder:**

The fact that VLESS uses encryption does **not** mean that free node operators cannot observe your network activities.

For example:

- The specific page content of HTTPS websites is usually protected by TLS.
- Node operators can still see connection time, traffic volume, target IP and other information.
- If DNS is not properly encrypted, domain queries may also be exposed.
- Plain HTTP traffic may be directly read or tampered with.

## 2. How Should You Filter Free VLESS Nodes?

It is recommended to check at least the following points:

| Check Item | Recommendation |
| --- | --- |
| security | Must have TLS or Reality |
| TLS certificate | Normal verification; do not skip verification |
| allowInsecure | Must be false |
| Node source | Prefer projects with maintenance records |
| DNS | Use trusted encrypted DNS |
| Client | Use official Shadowrocket |
| Permissions | Do not install unknown certificates or configuration profiles required by the node provider |

**Special Notes:**

Do not assume a node is safe just because it can connect.  
Also, do not install root certificates, unknown VPN configuration files, or mobile management profiles required by free node providers.

The following nodes are collected from the internet. Please use them with caution:

```text
vmess://ew0KICAidiI6ICIyIiwNCiAgInBzIjogIlx1RDgzQ1x1RERGOFx1RDgzQ1x1RERFQyBTR+aWsOWKoOWdoSIsDQogICJhZGQiOiAiMjAwMTpiYzg6MzJkNzoyMjU6OjMiLA0KICAicG9ydCI6ICI1NTAwOSIsDQogICJpZCI6ICJjZDgwZDBhNC1hOGVmLTQ0OTItYjk1Ni1kYTgyYTZjZWNhZjkiLA0KICAiYWlkIjogIjAiLA0KICAic2N5IjogImF1dG8iLA0KICAibmV0IjogIndzIiwNCiAgInR5cGUiOiAibm9uZSIsDQogICJob3N0IjogIiIsDQogICJwYXRoIjogIi8wek5XNTZzRiIsDQogICJ0bHMiOiAiIiwNCiAgInNuaSI6ICIiLA0KICAiYWxwbiI6ICIiLA0KICAiZnAiOiAiIiwNCiAgImluc2VjdXJlIjogIjAiLA0KICAidmNuIjogIiIsDQogICJwY3MiOiAiIg0KfQ==
vless://9977ba41-b6aa-4033-9492-2f6abfcade31@206.223.249.90:33891?encryption=none&flow=xtls-rprx-vision&security=reality&sni=browser.yandex.com&fp=chrome&pbk=fj5f0rWTOAgd2gqCCWgag3oAGwb6MCef3OFNdnQLWW8&sid=f5bc6788&spx=%2Fapi&type=tcp&headerType=none#%F0%9F%87%B0%F0%9F%87%BFKZ%E5%93%88%E8%90%A8%E5%85%8B%E6%96%AF%E5%9D%A6%E4%B8%A8yoyapai.com
vless://55a5044d-5b35-405f-971c-ea7aacaafcb4@185.137.157.72:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.nvidia.com&fp=chrome&pbk=z6_OFl0jskilOOxkQcUcdQOCS4-LVndwFF9i7kIOPzg&sid=d23753491eefde7e&type=tcp&headerType=none&host=www.nvidia.com#%F0%9F%87%B7%F0%9F%87%B4%E7%BE%85%E9%A6%AC%E5%B0%BC%E4%BA%9E%E4%B8%A8yoyapai.com
ss://YWVzLTI1Ni1nY206N2UxZGQ0YzU1YmY4NWRhNQ@212.192.13.91:30129?#%F0%9F%87%B7%F0%9F%87%BA%20RU%E4%BF%84%E7%BE%85%E6%96%AF%E4%B8%A8yoyapai.com
vless://3e7cede4-721a-4807-b0a2-5fe6586af907@45.194.10.217:8443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=storage.yandex.net&fp=firefox&pbk=L3X1eh1Jq_6PKJ6LlwjgiWq0XNaDOqCVKgIElJ5nkVA&sid=2cfb5a0ae8ab0cb0&type=tcp&headerType=none#%F0%9F%87%B1%F0%9F%87%B9LT%E7%AB%8B%E9%99%B6%E5%AE%9B%E4%B8%A8yoyapai.com
vless://7f89560c-b9f0-4c56-b3e0-1b1bdafe0b08@45.195.137.109:8443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=storage.yandex.net&fp=chrome&pbk=IdqrygjwHBEMCOamBl7a504TVk6uMAtTRj0xLWcFcxY&sid=e3d38cee79d4f94c&type=tcp&headerType=none#%F0%9F%87%A8%F0%9F%87%ADCH%E7%91%9E%E5%A3%AB%E4%B8%A8yoyapai.com
vless://12e35bfe-1e79-4cf1-8a8e-22a242e97408@64.176.62.54:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.amazon.com&fp=chrome&pbk=d1LjsQHtTCj7kHx2LHFisVDPc_xOtKnugy5YRFKXqUs&sid=39&spx=%2FKGzzROSyLM9Q6SK&type=tcp&headerType=none#JP%E6%97%A5%E6%9C%AC%E4%B8%A8yoyapai.com
vless://5dc56757-458e-4df2-9e71-2a14ce47e8af@217.60.193.4:443?encryption=none&security=tls&sni=ddc-akn.astralweb.tech&fp=chrome&type=tcp&headerType=none#%F0%9F%87%A6%F0%9F%87%AA_%E9%98%BF%E6%8B%89%E4%BC%AF%E8%81%94%E5%90%88%E9%85%8B%E9%95%BF%E5%9B%BD%E4%B8%A8yoyapai.com
vless://5d577f62-28a8-4b7e-9441-9307b6132065@2.27.56.216:443?encryption=none&security=reality&sni=sun10-67.vkuserphoto.ru&fp=safari&pbk=8R416wHsKA_fipQLIw2gceCaTTBJIZRMwGjNTURAx3I&sid=ad55857184e91aad&type=xhttp&path=%2Fapi%2Fv1%2Fevents&mode=auto#%F0%9F%87%B8%F0%9F%87%AE%E6%96%AF%E6%B4%9B%E6%96%87%E5%B0%BC%E4%BA%9A%E4%B8%A8yoyapai.com
trojan://humanity@104.18.152.208:443?security=tls&sni=www.ignitelimit.com&fp=chrome&type=ws&path=%2Fassignment#%F0%9F%87%A8%F0%9F%87%A6CA%E5%8A%A0%E6%8B%BF%E5%A4%A7%E4%B8%A8yoyapai.com
```

## 3. Using Airport Proxy Services

The following airports charge by traffic. The websites include software usage and installation tutorials.  
After purchasing traffic, there is no time limit — traffic lasts until it is used up.  
If a website becomes inaccessible, it means it has been blocked; switch to another site.

| Name | Price | Traffic | Nodes |
| :--- | :--- | :--- | :--- |
| [魔戒](https://1.jnk.ink/L4q20S) | 1 CNY | 1G | 30 |
| [网际快车](https://1.jnk.ink/ad2RVl) | 7 CNY | 20G | 54 |
| [牛逼](https://1.jnk.ink/LYet7x) | 14 CNY | 200G | 31 |
| [飞鸟](https://1.jnk.ink/i7OhaC) | 10 CNY | 200G | 25 |
| [happy猫](https://1.jnk.ink/5KiTxY) | 20 CNY | 200G | 27 |
| [农夫山泉](https://1.jnk.ink/i1fXTMYk) | 45 CNY | 200G | 40 |
| [宝贝云](https://1.jnk.ink/xxPwfy) | 55 CNY | 600G | 64 |
| [飞兔](https://1.jnk.ink/bbXkiN) | 30 CNY | 100G | 80 |
| [fscloud](https://1.jnk.ink/nKXcqQ) | 14 CNY/year | 100G/month | 30 |
| [冲上云霄](https://1.jnk.ink/gXM8T) | 7 CNY/month | 50G | 28 |
