<div align="center">

# Hey, I'm Davi de Jesus

**Python and C++ developer working on open-source Bitcoin software.**

Open to remote work on Bitcoin software: full-time, part-time or contract.

[![X](https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/devdavidejesus)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/davidejesus)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/devdavidejesus)
[![Proton Mail](https://img.shields.io/badge/Proton_Mail-6D4AFF?style=flat-square&logo=protonmail&logoColor=white)](mailto:davidejesus.log@proton.me)
[![Donate Bitcoin](https://img.shields.io/badge/Donate-F7931A?style=flat-square&logo=bitcoin&logoColor=white)](https://github.com/devdavidejesus/btc-toolkit#support)

</div>
<br>

### Featured project — btc-toolkit

<a href="https://github.com/devdavidejesus/btc-toolkit">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devdavidejesus/btc-toolkit/main/assets/logo-dark.svg"/>
    <img src="https://raw.githubusercontent.com/devdavidejesus/btc-toolkit/main/assets/logo.svg" alt="btc-toolkit" width="360"/>
  </picture>
</a>

[![PyPI](https://img.shields.io/pypi/v/btc-toolkit?label=PyPI&color=F7931A&logo=pypi&logoColor=white)](https://pypi.org/project/btc-toolkit/)
[![Tests](https://github.com/devdavidejesus/btc-toolkit/actions/workflows/tests.yml/badge.svg)](https://github.com/devdavidejesus/btc-toolkit/actions/workflows/tests.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/devdavidejesus/btc-toolkit/badge)](https://scorecard.dev/viewer/?uri=github.com/devdavidejesus/btc-toolkit)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/14966/badge)](https://www.bestpractices.dev/projects/14966)

**Read and verify Bitcoin from your terminal.** Zero dependencies (Python standard library only), no Bitcoin Core required. It reads the chain through the Mempool.space public API, or your own Mempool instance via `--api-url`, and checks what it can by computation: address checksums offline, and a transaction against its block's Merkle proof and proof of work. An API answer that says it is about an address, block or transaction other than the one asked for, lacks a field the tool needs, or gives a fee that isn't the inputs minus the outputs (a coinbase pays none) is refused. Scriptable end to end: stdin, batch files, JSON Lines.

```bash
pipx install btc-toolkit
# or: pip install btc-toolkit · uv tool install btc-toolkit
# or, on macOS and Linux: brew install devdavidejesus/tap/btc-toolkit
```

**Read**

| Command | What it does |
|---|---|
| `btc-toolkit opreturn <txid>` | Decode OP_RETURN messages from any transaction |
| `btc-toolkit inscription <txid>` | Ordinals inscription envelopes: content type, size, SHA-256, text |
| `btc-toolkit tx <txid>` | Transaction details: status, fees, size, RBF, and each input and output with `--inputs` / `--outputs` |
| `btc-toolkit address <address>` | Aggregated overview: type, balance, lifetime totals |
| `btc-toolkit balance <address>` | Confirmed + unconfirmed balance of any address |
| `btc-toolkit utxo <address>` | Unspent outputs of any address |
| `btc-toolkit block <height\|hash\|latest>` | Block metadata, from genesis to chain tip |
| `btc-toolkit fees` | Recommended fee rates + mempool backlog |

**Verify**

| Command | What it does |
|---|---|
| `btc-toolkit verify <txid>` | Check a transaction is in a block **by computation**: its txid from the raw transaction, its Merkle proof and the header's proof of work, rejecting 64-byte transactions and Merkle node pairs that are also a valid transaction (CVE-2017-12842) |
| `btc-toolkit decode <rawtx>` | Decode a raw transaction **offline** |
| `btc-toolkit validate <address>` | Check an address **offline**: checksum, network, type, and nothing is sent |

Python 3.11+ · 90% test coverage floor · tests run fully offline · mypy --strict · CI on every supported Python version on Linux, plus macOS and Windows · Atheris-fuzzed parsers, on every pull request and weekly · releases built in CI from signed tags, published with PyPI Trusted Publishing (PEP 740 attestations) and signed with Sigstore, with a wheel that rebuilds byte for byte · immutable GitHub releases · CodeQL, OpenSSF Scorecard, hash-pinned CI dependencies and a threat model in SECURITY.md

```text
$ btc-toolkit validate 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa

  ✓ Valid mainnet address — checksum verified, nothing sent anywhere

  ├─ Type:     P2PKH
  └─ Hash160:  62e907b15cbf27d5425399ebf6f0fb50ebb88f18
```

Listed on bitcoin.org's [Development page](https://bitcoin.org/en/development#more), among the [developer tools](https://www.lopp.net/bitcoin-information/developer-tools.html) in Jameson Lopp's Bitcoin resources, and in [awesome-osint](https://github.com/jivoi/awesome-osint), [awesome-blockchain](https://github.com/yjjnls/awesome-blockchain/blob/master/BitCoin/awesome.md#utilities) and [awesome-bitcoin](https://github.com/igorbarinov/awesome-bitcoin#utilities).

→ [github.com/devdavidejesus/btc-toolkit](https://github.com/devdavidejesus/btc-toolkit) · [pypi.org/project/btc-toolkit](https://pypi.org/project/btc-toolkit/) · [good first issues](https://github.com/devdavidejesus/btc-toolkit/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22)

<br>

### Open-source contributions

**[bitcoin.org](https://github.com/bitcoin-dot-org/Bitcoin.org)** — Collaborator with merge access helping maintain bitcoin.org, the Bitcoin reference website online since 2008 — auditing wallet and exchange listings, building new pages such as transaction fees and the halving, modernizing core content, correcting the Portuguese translations of the whitepaper, and keeping the site's translations in sync with the English source, each change verified against primary sources.<br>
[All pull requests](https://github.com/bitcoin-dot-org/Bitcoin.org/pulls?q=is%3Apr+author%3Adevdavidejesus) · [All issues](https://github.com/bitcoin-dot-org/Bitcoin.org/issues?q=is%3Aissue+author%3Adevdavidejesus)

**[Armory](https://github.com/goatpig/BitcoinArmory)** — Working with the maintainer on the 0.97 release, with fixes merged into the release branch across the C++ backend and the Python GUI: the macOS build and GUI, offline signing, PSBT handling and coin selection, memory safety and concurrency, hardening against malformed network data, and crash-safe wallet file compaction.<br>
[All pull requests](https://github.com/goatpig/BitcoinArmory/pulls?q=is%3Apr+author%3Adevdavidejesus) · [All issues](https://github.com/goatpig/BitcoinArmory/issues?q=is%3Aissue+author%3Adevdavidejesus)

**[Electrum](https://github.com/spesmilo/electrum)** — Fixes and a new command merged into the Electrum wallet, including `dscancel`, clear errors for malformed CLI arguments and for files that aren't wallets, tests for CLI commands, and crash fixes in the Android (QML) app.<br>
[Merged pull requests](https://github.com/spesmilo/electrum/pulls?q=is%3Apr+author%3Adevdavidejesus+is%3Amerged)

**[bitcoinlib](https://github.com/1200wd/bitcoinlib)** — Fixes merged into the bitcoinlib Python library: correct BIP143 signature hashes for SIGHASH_NONE and SIGHASH_SINGLE, signing with every sighash type including ANYONECANPAY, output scripts serialized byte for byte, and stricter validation of WIF and extended keys.<br>
[Merged pull requests](https://github.com/1200wd/bitcoinlib/pulls?q=is%3Apr+author%3Adevdavidejesus+is%3Amerged)

**[CPython](https://github.com/python/cpython)** — Fixes merged into Python itself: a guard restored in the vendored mimalloc allocator (C) that fixes a crash in the free-threaded build, a race fixed in the multiprocessing tests, and corrected macOS build and installer documentation.<br>
[Merged pull requests](https://github.com/python/cpython/pulls?q=is%3Apr+author%3Adevdavidejesus+is%3Amerged) · [All issues](https://github.com/python/cpython/issues?q=is%3Aissue+author%3Adevdavidejesus)

**[bitcoincore.org](https://github.com/bitcoin-core/bitcoincore.org)** — Started the Brazilian Portuguese (pt_BR) translation of the Bitcoin Core website.<br>
[All pull requests](https://github.com/bitcoin-core/bitcoincore.org/pulls?q=is%3Apr+author%3Adevdavidejesus)

<br>

### Writing

**[49 Messages to a Thief](https://dev.to/devdavidejesus/49-messages-to-a-thief-what-people-wrote-to-the-coldcard-hackers-bitcoin-wallet-l1n)** — as of October 2026, the Coldcard hacker's wallet held 562 BTC and had received 49 on-chain messages, from pleas to a 2,857-byte essay. Every quote checked against the chain with btc-toolkit, with the script to reproduce it.

**[I Read a $320M Ransom Negotiation From My Terminal](https://dev.to/devdavidejesus/i-read-a-320m-ransom-negotiation-from-my-terminal-1159)** — the Liquid Network drain was negotiated on-chain via OP_RETURN. Every message decoded with btc-toolkit, every transaction ID included, so you can verify each word yourself.

<br>

### Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)
![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)
![Jekyll](https://img.shields.io/badge/Jekyll-CC0000?style=flat-square&logo=jekyll&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Bitcoin](https://img.shields.io/badge/Bitcoin-F7931A?style=flat-square&logo=bitcoin&logoColor=white)

<br>

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devdavidejesus/devdavidejesus/output/github-snake-dark.svg"/>
  <img src="https://raw.githubusercontent.com/devdavidejesus/devdavidejesus/output/github-snake.svg" alt="Snake animation"/>
</picture>

*If my open-source work is useful to you, you can [support btc-toolkit](https://github.com/devdavidejesus/btc-toolkit#support).*

*"Don't Trust, Verify."*

[![Bitcoin block height](https://img.shields.io/badge/dynamic/json?url=https://mempool.space/api/blocks/tip/height&query=$&label=%E2%82%BF%20block%20height&color=F7931A&style=flat-square&logo=bitcoin&logoColor=white)](https://mempool.space)

</div>
