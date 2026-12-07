# Everleaf 🍃

**Every leaf signs once.**

Open-source tools that help keep crypto safe from future quantum computers: hash-based one-time keys, exposure scanners, safe-move planners and STARK proofs, for Solana, EVM chains, Starknet and Bitcoin.

[everleaf-app.xyz](https://everleaf-app.xyz) · [X](https://x.com/everleafai) · [Telegram](https://t.me/everleafai) · [Docs](https://github.com/Everleafapp/Docs)

---

### Check and move
| Repo | What it does |
|---|---|
| [quantum-kit](https://github.com/Everleafapp/quantum-kit) | Exposure scanner, hash-based one-time signatures and the Leaf Vault SDK |
| [quantum-move](https://github.com/Everleafapp/quantum-move) | Find exposed keys on Solana, EVM, Bitcoin and Starknet and plan a safe move (unsigned transactions only) |
| [quantum-index](https://github.com/Everleafapp/quantum-index) | Open data on how much crypto sits behind already-public keys, per chain |
| [quantum-agents](https://github.com/Everleafapp/quantum-agents) | MCP server and agent skill for exposure checks and Leaf Vaults |
| [bitcoin-quantum-tools](https://github.com/Everleafapp/bitcoin-quantum-tools) | Watch-only Bitcoin exposure audit and PSBT move planner |
| [pq-site-check](https://github.com/Everleafapp/pq-site-check) | Does your website, API, RPC or SSH server use quantum-safe key exchange? |

### Vaults and accounts
| Repo | What it does |
|---|---|
| [Contracts](https://github.com/Everleafapp/Contracts) | Launch contracts, Leaf Vault and the funded program, verified on Sourcify |
| [leaf-vault-solana](https://github.com/Everleafapp/leaf-vault-solana) | Leaf Vault for Solana: funds move only with a hash-based one-time signature |
| [leaf-account-starknet](https://github.com/Everleafapp/leaf-account-starknet) | Quantum-safe Starknet account with a guardian and transfer delay |
| [solana-upgrade-guard](https://github.com/Everleafapp/solana-upgrade-guard) | Guard a Solana program's upgrade authority with a one-time hash signature and a delay |
| [solana-authority-audit](https://github.com/Everleafapp/solana-authority-audit) | See who can upgrade, mint or freeze a Solana project, and how safe each key is |
| [stake-bunker](https://github.com/Everleafapp/stake-bunker) | Lock staked SOL behind a one-time hash key with a delay |

### Proofs, signatures and encryption
| Repo | What it does |
|---|---|
| [pq-verifiers](https://github.com/Everleafapp/pq-verifiers) | Solidity and Cairo verifiers for hash-based and post-quantum signatures, with measured gas |
| [stark-reserves](https://github.com/Everleafapp/stark-reserves) | STARK proofs of reserves you can check in your browser |
| [pq-channel](https://github.com/Everleafapp/pq-channel) | Hybrid X25519 + ML-KEM-768 encryption for pairing, card details and notes |
| [leaf-shield](https://github.com/Everleafapp/leaf-shield) | Research: confidential transfers built only on hashes and STARKs (not deployed) |

### App
| Repo | What it does |
|---|---|
| [Leafy](https://github.com/Everleafapp/Leafy) | The Everleaf agent for Mac, Windows and Linux. Keys stay on your machine |
| [Docs](https://github.com/Everleafapp/Docs) | Everleaf documentation |

---

Most repos are **beta and not audited yet**: read each repo's SECURITY.md before using real funds. Hash-based signatures are believed to resist known quantum attacks; nothing here is "quantum-proof".

Found a security issue? Please report it privately as described in the repo's SECURITY.md.
