---
title: DigiCert Global Root G2 与 TLS RSA4096 Root G5 证书及交叉签名
date: 2026-12-02 22:41:00
tags:
  - Linux
categories: IT-OS
keywords: TLS/SSL,Linux,HTTPS
description: G2 是 2013 年的「多用途老根」，G5 是 2021 年的「专用于 TLS 的新根」。两者密钥长度相同（都是 RSA 4096），真正差别在签名哈希、EKU 用途、信任库覆盖与生命周期阶段。
comments: true
toc: true
---




## 1. G2 与 G5 的核心区别

一句话概括：**G2 是 2013 年的「多用途老根」，G5 是 2021 年的「专用于 TLS 的新根」。两者密钥长度相同（都是 RSA 4096），真正差别在签名哈希、EKU 用途、信任库覆盖与生命周期阶段。**

| 维度 | DigiCert Global Root G2 | DigiCert TLS RSA4096 Root G5 |
|---|---|---|
| 发布年份 | 2013 | 2021-01-15 |
| 密钥 | RSA 4096 | RSA 4096（e=65537） |
| 自签名哈希 | SHA-256（`sha256WithRSA`） | **SHA-384**（`sha384WithRSA`） |
| 到期 | 2038-01-15 | **2046-01-14** |
| EKU 用途 | 历史多用途（TLS + 客户端认证 + 代码签名等） | **单一 EKU，仅服务端 TLS** |
| 配套中间 CA | `DigiCert Global G2 TLS RSA SHA256 2020 CA1` | `DigiCert G5 TLS RSA4096 SHA384 2021 CA1` |
| 当前角色 | **正在退役**（可显式选用至 2027-06-08） | **2026-11-12 起默认签发根** |

> 注意：「RSA4096」不是 G5 的特权，G2 也是 4096 位。G5 名字里强调 RSA4096 只是为了和同代 ECC 版 `DigiCert TLS ECC P384 Root G5` 区分。G5 相对 G2 的密码学升级点主要是**签名哈希从 SHA-256 提升到 SHA-384**，而非密钥变长。

### 三个实质差异

**① 单用途 vs 多用途（换根的根因）**

Google Chrome Root Program 要求每个 CA 在信任库里最多保留 2 张根证书，且根要「单一用途」。G2 是早期多用途根，还带 `clientAuth` EKU；G5 从设计上只签服务端 TLS，其他用途被拆到 `DigiCert CS` / `DigiCert SCA` 等专用根上。

> **2027-03-01 起，DigiCert 会移除所有公共 TLS 证书（含 G2、G3、两个 G5）的 `clientAuth` EKU**，做双向 TLS / mTLS 的场景需提前规划替代方案。

**② 老设备信任度：G2 明显更好**

这是唯一还需要 G2 的理由。G5 进入各信任库的时间：

- Apple：macOS 15 / iOS 18 才内置，之前系统不认
- Android：14（AOSP 2023-10）才带，13 及以下不认
- Java：需 2024-01 更新（8u401 / 11.0.22 / 17.0.10 / 21.0.2+）
- 嵌入式 / 无外网设备：拉不到新根，直接断链

G2 自 2013 年起就在各信任库中，覆盖极广。因此过渡期 DigiCert 用**交叉签名**把 G5 挂到 G2 下，让老客户端仍可验到 G2。

**③ 生命周期阶段不同**

G2 处于退役倒计时，G5 是新一代默认根（详见下一节时间线）。

---

## 2. 关键时间线与生命周期

| 日期 | 事件 | 影响 |
|---|---|---|
| 2026-03-31 | 交叉签名 `G5 under G2` 签发，有效期 10 年 | 交叉签名生效 |
| 2026-11-12 | DigiCert 默认从 G5 签发，G2/G3 需显式申请 | 交叉签名开始大规模使用 |
| 2027-02-28 | G2/G3 新签证书有效期被截断，最晚不得超过 2027-09-14 | 老体系证书进入倒计时 |
| 2027-03-01 | 移除公共 TLS 证书的 `clientAuth` EKU | mTLS 场景需迁移 |
| 2027-03-15 | 行业公共 TLS 证书最长有效期降到 99 天 | 影响所有 CA |
| 2027-06-08 | G2/G3 不再用于公共 TLS 签发 | 无法再新签 G2/G3 体系证书 |
| **2027-09-14** | G2/G3 体系已签发证书全部到期 | 借道 G2 的老证书消失 |
| **2027-09-15** | **Chrome Root Store 移除 G2/G3，仅留两张 G5** | **交叉签名在 Chrome/Edge 系失效** |
| 2027-10-15 | G5 中间 CA 开始年度轮换 | 与交叉签名无关 |
| 2036-03-30 | 交叉签名证书 `Not After` | 交叉签名在密码学层面真正过期 |
| 2038-01-15 | DigiCert Global Root G2 自身过期 | 根退出历史 |

**双重失效点**：交叉签名依赖的 G2 根于 2027-09-15 被 Chrome 移除信任，而借道 G2 的老证书最晚 2027-09-14 也全部到期——两条路在同一时间点一起断。

---

## 3. 交叉签名的作用与使用场景

### 3.1 什么是交叉签名

交叉签名**不是你生成的东西，而是 CA 已经替你签好的一张证书**。原理是：**用旧根（G2）的私钥对新根（G5）的公钥（同一 SPKI）再签一张证书**，其 Subject 与新根自签证书完全相同，Issuer 指向旧根。

对应证书：`DigiCert TLS RSA4096 Root G5 signed by DigiCert Global Root G2`（有效期 2026-03-31 至 2036-03-30）。

### 3.2 什么时候需要部署交叉签名

满足以下任一条件才需要，否则发「叶证书 + G5 中间 CA」两张即可：

- 需兼容 **iOS < 18 / macOS < 15 / Android ≤ 13 / 未打 2024-01 更新的 Java / 老旧嵌入式设备**
- 证书 `Issuer` 为 `DigiCert G5 TLS RSA4096 SHA384 2021 CA1`（G5 体系），且用户群中老系统占比不低

判断命令：

```bash
openssl s_client -connect your.domain:443 -servername your.domain -showcerts </dev/null 2>/dev/null | grep -E "^s:|^i:"
```

看到 `i: ... G5 TLS RSA4096 SHA384 2021 CA1` 即 G5 体系，需要交叉签名兜底。

### 3.3 交叉签名的局限性（重要）

交叉签名是**过渡桥**，不是永久方案：

- 它的价值完全建立在「客户端信任 G2/G3」这一前提上
- **2027-09-15 起 Chrome/Edge 系不再信任 G2**，交叉签名对公共 TLS 即失效（尽管证书本身到 2036 才过期）
- 对仍信任 G2 的老客户端（老 iOS/Android/Java/嵌入式），可一直用到 2036

**2027 之后仍在用老系统且不升级的客户端，必须走私有 PKI / 网关终结 TLS / X9 PKI 等非 WebPKI 方案，不能指望交叉签名续命。**

---

## 4. 交叉签名的部署操作

### 4.1 准备三份文件

1. 叶证书 `your_domain.crt`
2. G5 中间 CA：`DigiCert G5 TLS RSA4096 SHA384 2021 CA1`（RSA 用此张；ECC 用 `DigiCert G5 TLS ECC P384 SHA384 2021 CA1`）
3. 交叉签名根：`DigiCert TLS RSA4096 Root G5 signed by DigiCert Global Root G2`

你可以在[DigiCert Trusted Root Authority Certificates](https://knowledge.digicert.com/general-information/digicert-trusted-root-authority-certificates#cross-signed)找到对应的CRT文件。

也可以直接下载[G5 中间 CA](/assets/2026-DigiCert/RapidSSLG5TLSRSA4096SHA3842022CA1.pem)和[交叉签名根](/assets/2026-DigiCert/DigiCertTLSRSA4096RootG5_under_DigiCertGlobalRootG2_2026.pem)

### 4.2 拼链（顺序不能错）

```bash
# 先把 G5 中间 CA 与交叉签名合成「扩展中间包」
cat "RapidSSLG5TLSRSA4096SHA3842022CA1.pem" \
    "DigiCertTLSRSA4096RootG5_under_DigiCertGlobalRootG2_2026.pem" \
    > g5-intermediate-with-cross.pem

# 再拼完整链：叶在前，中间包在后；不要放入根证书
cat your_domain.crt g5-intermediate-with-cross.pem > fullchain.pem
```

最终 `fullchain.pem` 从上到下三块或以上 PEM：

```
-----BEGIN CERTIFICATE-----   ← 你的叶证书（可能有多个）
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----   ← DigiCert G5 TLS RSA4096 SHA384 2021 CA1
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----   ← DigiCert TLS RSA4096 Root G5 (signed by Global Root G2)
-----END CERTIFICATE-----
```

**要点**：

- 顺序为「叶 → 中间 → 交叉签名」，从近到远；反了直接链校验失败
- **不要把 `DigiCert Global Root G2` 本身拼进去**（客户端本地已有，重复发送只撑大握手）
- 部分老服务器（老 Tomcat / 某些 LB）要求倒序，以官方文档为准
- 证书的编码格式应为纯文本，而不是二进制
- 请确保你的 `fullchain.pem` 格式正确，避免出现 `-----END CERTIFICATE----------BEGIN CERTIFICATE-----` 这种首尾相连的情况

### 4.3 客户端侧（自管信任库时）

- **Java**：把 G2 + G5 根加入 `cacerts`，否则 8u400 之前的 JRE 报 `PKIX path building failed`
- **Android < 7.0 / 老 curl / Go crypto/tls**：不走 AIA 自动补链，需服务端发完整链，或手工将根加入根池
- **无外网 / 嵌入式设备**：手工刷入 G5 根

### 4.4 验证

```bash
# 服务端实际下发证书数量（期望 2 或 3）
openssl s_client -connect your.domain:443 -servername your.domain -showcerts </dev/null 2>/dev/null | grep -c "BEGIN CERTIFICATE"

# 用老根 G2 验新叶（关键验证）
openssl verify -CAfile DigiCertGlobalRootG2.crt \
               -untrusted g5-intermediate-with-cross.pem \
               your_domain.crt
# 期望：your_domain.crt: OK

# 用新根 G5 直接验
openssl verify -CAfile DigiCertTLSRSA4096RootG5.crt \
               -untrusted <(cat your_domain.crt DigiCertG5TLSRSA4096SHA3842021CA1.crt) \
               your_domain.crt
```

两条 `verify` 都 OK 才算新老客户端都能验过。外部可用 SSL Labs 复测，重点看「Chain issues」是否为 `None`。

### 4.5 交叉签名证书拼接工具

如果你嫌麻烦，可以使用 <a href="/assets/2026-DigiCert/cross-sign-util.html" target="_blank">交叉签名证书拼接工具</a>。

---

## 5. 交叉签名的有效期陷阱（2036 vs 2027-09-15）

**结论：2036-03-30 是交叉签名证书自己的 `Not After`；2027-09-15 是客户端对 G2 的信任撤销日期。两者不在同一维度，不能互相替代。**

- **2036-03-30**：交叉签名证书 `DigiCert TLS RSA4096 Root G5 signed by DigiCert Global Root G2` 自身的过期时间，签发时按 CA 惯例给了 10 年
- **2027-09-15**：Chrome Root Store 移除 G2/G3 的日期（客户端策略事件）；G2 证书本身到 2038-01-15 才过期，但「没过期」不等于「被信任」

**为什么 CA 不把有效期设成 2027-09-15**：

1. 交叉签名不只服务 Chrome，还覆盖所有「只认 G2、不认 G5」的老客户端，这些客户端的信任库不受 Chrome 策略约束
2. 10 年是根级 / 桥级证书的常见惯例，避免部署方频繁换链
3. CA 不会为单一根程序的日期裁剪交叉签名寿命

**X.509 路径验证的关键**：必要条件是信任锚在客户端本地信任库里。2027-09-15 后，客户端走到 G2 这一跳时验签算法通过、证书未过期，但 **G2 已不在 Chrome/Edge 信任库，找不到信任锚 → 断链** → `ERR_CERT_AUTHORITY_INVALID`。

> 类比：签证页有效期到 2036，但护照在 2027 被注销了——纸张没坏，已经没人认。

---

## 6. 证书文件识别：编码、类型与角色判断

### 6.1 判断 DER（二进制）还是 PEM（文本）

`.crt` / `.cer` 扩展名不记录编码，两种都可能。判断只看第一个字节：

```bash
head -c 1 your.crt | xxd -p
# 30 → DER（二进制 ASN.1，SEQUENCE 的 tag）
# 2d → PEM（0x2d 即 '-'，即 -----BEGIN CERTIFICATE-----）
file your.crt   # 也可辅助判断
```

DER 文件所有 `openssl x509` 命令都需加 `-inform DER`；不加会默认按 PEM 解析并报 `unable to load certificate`。

**读取 / 转换 DER**：

```bash
openssl x509 -inform DER -in your.crt -noout -text
openssl x509 -inform DER -in your.crt -noout -subject -issuer -dates -serial -fingerprint -sha256
openssl x509 -inform DER -in your.crt -outform PEM -out your.pem   # DER → PEM
```

### 6.2 判断叶证书 / 中间 CA / 根证书

**核心标准**：看 `Basic Constraints` 的 `CA` 字段 + Subject 是否等于 Issuer。

```bash
openssl x509 -in cert.pem -noout -subject -issuer -ext basicConstraints
```

| 现象 | 结论 |
|---|---|
| `CA:FALSE` | 叶证书（end-entity） |
| `CA:TRUE` + Subject == Issuer + 自签 | 根证书（信任锚） |
| `CA:TRUE` + Subject ≠ Issuer | 中间 CA |
| 无 `basicConstraints` | 极老 v1 证书，靠 Subject/Issuer 相等 + 自验签判断 |

**辅助证据（Key Usage）**：

```bash
openssl x509 -in cert.pem -noout -ext keyUsage,extendedKeyUsage
```

- 根 / 中间 CA：必含 `Certificate Sign, CRL Sign`，一般无 serverAuth
- 叶证书（TLS）：`Digital Signature, Key Encipherment` + `TLS Web Server Authentication`

**交叉签名证书的特殊识别**：`CA:TRUE`、Subject 像根但 Issuer 是另一个 CA 时，比对其 **SKI 是否等于「同名根」的 SKI**。相等 → 交叉签名版本；不等 → 普通中间 CA。


## 7. CSR / CRT / PEM 概念辨析

一句话：**CSR 是「申请单」，CRT 是「证书本身」，PEM 是「装东西的盒子」**——前两者说「这是什么」，PEM 说「怎么编码」。

| | 是什么 | 含私钥吗 | 谁签的 | 用途 |
|---|---|---|---|---|
| **CSR** | 证书签名请求（公钥 + 主体信息） | 否 | 自己用私钥自签 | 向 CA 申请证书 |
| **CRT / CER** | X.509 证书（公钥 + 主体 + 签发者签名） | 否 | CA 私钥签 | 部署到服务器 |
| **PEM** | 文本编码格式（Base64 + 头尾标记） | 视内容而定 | — | 承载证书 / 密钥 / CSR / 链 |

**流程**：

```
1. 生成密钥对    openssl genrsa -out key.pem 2048
2. 生成 CSR      openssl req -new -key key.pem -out req.csr
3. 提交 CA，CA 验证后用其私钥签发 CRT
4. 部署  your.crt + 中间 CA 链 + key.pem
```

- CSR 与 CRT 里的**公钥相同**（SPKI 一致），可用下面命令比对验证配对：
  ```bash
  openssl req  -in req.csr  -noout -pubkey | openssl sha256
  openssl x509 -in your.crt -noout -pubkey | openssl sha256
  ```
- CSR 无 CA 签名（仅自证持有私钥），CRT 有 CA 签名
- **私钥永不出现在 CSR / CRT 中**

**PEM 头标记决定内容**：

| 头标记 | 内容 |
|---|---|
| `BEGIN CERTIFICATE` | X.509 证书 |
| `BEGIN CERTIFICATE REQUEST` | CSR |
| `BEGIN PRIVATE KEY` / `BEGIN RSA PRIVATE KEY` | 私钥 |
| `BEGIN PUBLIC KEY` | 裸公钥 |
| `BEGIN X509 CRL` | 吊销列表 |

**其他编码 / 打包格式**：

- **DER**：二进制 X.509，无头尾标记
- **PFX / PKCS#12**（`.pfx` / `.p12`）：可同时装证书 + 链 + 私钥，通常有密码
- **P7B / PKCS#7**（`.p7b`）：只装证书和链，不含私钥

**交叉签名场景中的角色**：叶证书、G5 中间 CA、交叉签名证书都是 CRT；`fullchain.pem` 是 PEM 文件（三段 `BEGIN CERTIFICATE` 顺序拼接）；私钥单独存放，永不拼进 fullchain；整个过程不涉及 CSR（CSR 只在初次申请时用）。

---

## 附：一页速查命令

```bash
# 编码判断
head -c 1 x.crt | xxd -p        # 30=DER  2d=PEM

# 角色判断
openssl x509 [-inform DER] -in x -noout -subject -issuer -ext basicConstraints

# 多证书文件逐块列出
openssl crl2pkcs7 -nocrl -certfile x.pem | openssl pkcs7 -print_certs -noout -subject -issuer

# 配对验证（CSR 与 CRT）
openssl req  -in req.csr  -noout -pubkey | openssl sha256
openssl x509 -in your.crt -noout -pubkey | openssl sha256

# 链验证（老客户端 / 新客户端）
openssl verify -CAfile DigiCertGlobalRootG2.crt -untrusted g5-intermediate-with-cross.pem your_domain.crt
openssl verify -CAfile DigiCertTLSRSA4096RootG5.crt -untrusted <(cat your_domain.crt DigiCertG5TLSRSA4096SHA3842021CA1.crt) your_domain.crt

# DER <-> PEM
openssl x509 -inform DER -in x.crt -outform PEM -out x.pem
openssl x509 -in x.pem -outform DER -out x.der
```

---

**文档维护建议**：本文所有日期类结论（尤其 2027-09-15 各平台具体移除节奏）应在每次 DigiCert / Chrome Root Program 公告更新后复核一次，避免按旧文档部署。
