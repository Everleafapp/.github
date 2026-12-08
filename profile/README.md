<p align="center">
  <img src="assets/hero.svg" alt="Everleaf: every leaf signs once" width="100%">
</p>

<p align="center">
  <img src="assets/typing.svg" alt="Everleaf command examples" width="760">
</p>

<p align="center">
  <a href="https://everleaf-app.xyz"><img src="https://img.shields.io/badge/site-everleaf--app.xyz-19c2a8?style=flat-square&labelColor=0d1211" alt="Website"></a>
  <a href="https://x.com/everleafai"><img src="https://img.shields.io/badge/X-@everleafai-19c2a8?style=flat-square&labelColor=0d1211" alt="X"></a>
  <a href="https://t.me/everleafai"><img src="https://img.shields.io/badge/Telegram-everleafai-19c2a8?style=flat-square&labelColor=0d1211" alt="Telegram"></a>
  <a href="https://github.com/Everleafapp/Docs"><img src="https://img.shields.io/badge/docs-read-19c2a8?style=flat-square&labelColor=0d1211" alt="Docs"></a>
  <img src="https://img.shields.io/badge/license-MIT%20(most%20repos)-3a4341?style=flat-square&labelColor=0d1211" alt="MIT for most repos">
  <img src="https://img.shields.io/badge/status-beta%2C%20not%20audited-835600?style=flat-square&labelColor=0d1211" alt="Beta, not audited">
</p>

<img src="assets/divider.svg" width="100%" alt="">

## Why Everleaf exists

Most crypto wallets are protected by an elliptic-curve key. The day a wallet **signs** something, its public key is
written on-chain forever. A large enough quantum computer could, one day, work backwards from that public key to the
private key. Nobody can say when that day comes, but the data is public now and it doesn't go away.

Our open data says how common that is. From [quantum-index](https://github.com/Everleafapp/quantum-index) snapshots
(Dec 6–7, 2026, sampled addresses):

| Chain | Sampled addresses whose key is already public | Sampled value behind a public key |
|---|---:|---:|
| Solana | 100% (an address *is* its public key) | 100% of SOL |
| BNB Chain | 97.3% | >99.9% of BNB |
| Arbitrum One | 95.7% | >99.9% of ETH |
| Ethereum | 92.0% | >99.9% of ETH |
| Starknet | 91.3% | 98.7% of STRK |
| Base | 91.0% | 100% of ETH |
| Avalanche C-Chain | 91.0% | >99.9% of AVAX |
| Bitcoin | 63.0% | >99.9% of BTC |

Everleaf builds the other side: **keys made only from hashes**. A Leaf Vault is controlled by a Merkle tree of
one-time keys (WOTS+). Each key, a *leaf*, signs exactly once and then falls. Hash-based signatures are believed to
resist known quantum attacks, and they don't depend on the lattice maths that newer schemes use.

<p align="center"><img src="assets/merkle.svg" alt="A Merkle tree of one-time keys; each leaf signs once and falls" width="100%"></p>

## How the pieces fit

```mermaid
flowchart LR
    A["Your wallets<br/>Solana · EVM · Starknet · Bitcoin"] --> B["Scan<br/>quantum-kit · quantum-move"]
    B -->|"key already public"| C["Plan<br/>quantum-move"]
    C --> D["Unsigned transactions<br/>you sign them yourself"]
    D --> E["Hold<br/>Leaf Vault (EVM, Solana)<br/>Leaf account (Starknet)"]
    E --> F["Prove<br/>stark-reserves"]
    B -.-> G["Data<br/>quantum-index"]
    B -.-> H["AI agents<br/>quantum-agents (MCP)"]
    E -.-> I["Verify on-chain<br/>pq-verifiers"]
```

Four rules run through every repo:

1. **Unsigned only.** Our tools build transactions; your wallet or Leafy signs them. No tool here asks for your seed.
2. **Hash-based first.** One-time WOTS+ keys and STARK proofs rest on hash functions. Lattice schemes (ML-KEM, ML-DSA)
   are used where they're the only option, always next to a classical key.
3. **Measured, not guessed.** Gas, compute units, proof sizes and timings in the READMEs come from real runs.
4. **Honest labels.** Beta means beta. Nothing here is "quantum-proof", and most of it isn't audited yet.

<img src="assets/divider.svg" width="100%" alt="">

## 🔍 Check and move

<p align="center"><img src="assets/radar.svg" alt="Scanning wallets for exposed public keys" width="100%"></p>

### [quantum-kit](https://github.com/Everleafapp/quantum-kit)
![TypeScript](https://img.shields.io/badge/TypeScript-0d1211?style=flat-square&logo=typescript) ![beta](https://img.shields.io/badge/beta-835600?style=flat-square)

The toolbox everything else is built on: an **exposure scanner** (is this address's public key already on-chain?),
**hash-based one-time signatures** (WOTS+ keys, Merkle trees, a leaf ledger) and the **Leaf Vault SDK**. It also has a
Starknet signer that produces the same signatures our Starknet account checks.

```sh
npm install github:Everleafapp/quantum-kit
npx github:Everleafapp/quantum-kit scan 0xYourAddress     # or run the CLI without installing
```

### [quantum-move](https://github.com/Everleafapp/quantum-move)
![TypeScript](https://img.shields.io/badge/TypeScript-0d1211?style=flat-square&logo=typescript) ![beta](https://img.shields.io/badge/beta-835600?style=flat-square)

Paste addresses from Solana, EVM chains, Bitcoin and Starknet. It tells you which keys are exposed and writes an
ordered plan to move each coin somewhere safer, as **unsigned** EIP-1559 and Solana transactions, Starknet calls and
Bitcoin PSBTs. It runs the planner behind [everleaf-app.xyz/move](https://everleaf-app.xyz/move).

```sh
# What is exposed?
node dist/cli/bin.js scan 0xYourEvmAddress YourSolanaAddress bc1q... 0x0YourStarknetAccount

# The plan, with unsigned transactions written into a new directory
node dist/cli/bin.js plan 0xYourEvmAddress YourSolanaAddress 0x0YourStarknetAccount bc1q... \
  --to-evm 0xYourLeafVault --to-solana YourSolanaLeafVault \
  --to-starknet 0xYourLeafAccount --to-bitcoin bc1qFreshAddressFromYourWallet \
  --out my-plan
```

### [quantum-index](https://github.com/Everleafapp/quantum-index)
![TypeScript](https://img.shields.io/badge/TypeScript-0d1211?style=flat-square&logo=typescript) ![open data](https://img.shields.io/badge/open%20data-19c2a8?style=flat-square)

Open, reproducible data on how much crypto sits behind already-public keys, per chain, with the method written down
and 95% intervals. Every snapshot is a dated JSON file you can check yourself.

```sh
npm ci
npm test                 # type check + offline tests (fixtures, no network)
npm run snapshot         # sample every chain now, write data/<today>/, rebuild latest.json, the CSV and the README
node src/cli.ts snapshot --chains bitcoin,solana
```

### [quantum-agents](https://github.com/Everleafapp/quantum-agents)
![TypeScript](https://img.shields.io/badge/TypeScript-0d1211?style=flat-square&logo=typescript) ![MCP](https://img.shields.io/badge/MCP-server-19c2a8?style=flat-square)

An MCP server and agent skill so AI agents can check quantum exposure before they move money, read Leaf Vaults and
Starknet leaf accounts, and explain the answer in plain words.

```sh
npx -y github:Everleafapp/quantum-agents --version
```

### [bitcoin-quantum-tools](https://github.com/Everleafapp/bitcoin-quantum-tools)
![TypeScript](https://img.shields.io/badge/TypeScript-0d1211?style=flat-square&logo=typescript) ![watch-only](https://img.shields.io/badge/watch--only-19c2a8?style=flat-square)

A watch-only Bitcoin audit: which address types reveal their key and when (P2PK, P2PKH, P2WPKH, P2TR…), which of your
UTXOs are exposed, and an unsigned PSBT plan to move them. It tracks BIP-360 and the other proposals as they change.

```sh
bitcoin-quantum-tools explain bc1p5cyxnuxmeuwuvkwfem96lqzszd02n6xdcjrs20cac6yqjjwudpxqkedrcr
bitcoin-quantum-tools explain p2wpkh
bitcoin-quantum-tools explain            # every type
```

### [pq-site-check](https://github.com/Everleafapp/pq-site-check) &nbsp;<sub>new</sub>

Does your website, API, RPC or SSH server already use quantum-safe key exchange (X25519MLKEM768)? Plain-language
answers, fix steps per server, and a CycloneDX CBOM you can hand to your security team.

### [pq-server-recipes](https://github.com/Everleafapp/pq-server-recipes) &nbsp;<sub>new</sub>

Copy-paste configs that turn on hybrid post-quantum key exchange (X25519MLKEM768) for nginx, Caddy, HAProxy, Node.js,
Go and Java, with the versions each one needs. Every recipe we could run on one machine was checked with
pq-site-check, next to a classical control; AWS and Cloudflare are documented from their own pages.

### [wallet-pq-matrix](https://github.com/Everleafapp/wallet-pq-matrix) &nbsp;<sub>new</sub>

Which wallets sign with what, and what each has said about post-quantum signing: 14 wallets, every cell with a source
link and the date it was checked. When a source doesn't say, the cell says "unknown". JSON and CSV, CC BY 4.0.

### [pq-claims-lint](https://github.com/Everleafapp/pq-claims-lint) &nbsp;<sub>new</sub>

A linter for docs and code comments that catches post-quantum overclaims before they ship: "quantum-proof",
"FIPS 206" for a draft standard, security levels with no source, "soon" with no date. Text, JSON or SARIF output, and
it runs in CI.

<img src="assets/divider.svg" width="100%" alt="">

## 🍃 Vaults and accounts

### [Contracts](https://github.com/Everleafapp/Contracts)
![Solidity](https://img.shields.io/badge/Solidity-0d1211?style=flat-square&logo=solidity) ![Sourcify](https://img.shields.io/badge/verified-Sourcify-19c2a8?style=flat-square)

The Everleaf contracts: 16 launch types, the **Leaf Vault** and the funded program. Every deployed contract is
verified on Sourcify, and a script re-checks them chain by chain.

```bash
cd launch && forge build && forge test && FOUNDRY_PROFILE=infinity forge test && cd ..
cd vault  && forge build && forge test && cd ..
python3 deployments/check-sourcify.py          # every chain; or give chain ids: 56 8453
```

### [leaf-vault-solana](https://github.com/Everleafapp/leaf-vault-solana)
![Rust](https://img.shields.io/badge/Rust-0d1211?style=flat-square&logo=rust) ![devnet only](https://img.shields.io/badge/devnet%20only-835600?style=flat-square)

Leaf Vault for Solana: a program that holds SOL and SPL tokens and moves them **only** with a WOTS+ signature over
keccak256, under a tree of 4,096 one-time keys. Same scheme, byte for byte, as the EVM vault. Guardian recovery with a
7-day delay, relayers that can't change what you signed.

```sh
cargo build-sbf            # builds target/deploy/leaf_vault.so
cargo test                 # Rust unit tests + program tests on litesvm
cargo test --test compute -- --nocapture   # prints the compute table
```

### [leaf-account-starknet](https://github.com/Everleafapp/leaf-account-starknet)
![Cairo](https://img.shields.io/badge/Cairo-0d1211?style=flat-square) ![beta](https://img.shields.io/badge/beta-835600?style=flat-square)

A Starknet account whose only signer is a tree of one-time WOTS+ keys hashed with Poseidon. On-chain leaf counter so a
leaf can never be reused, a guardian and a delay for large transfers, signer rotation, and an in-place upgrade path for
accounts whose key is already exposed. Comes with a starknet.js signer.

```sh
scarb build
snforge test                          # 73 tests
cd signer && npm ci && npm test       # 35 tests
```

### [solana-upgrade-guard](https://github.com/Everleafapp/solana-upgrade-guard) &nbsp;<sub>new</sub>

One leaked key can replace a whole Solana program. This guard holds a program's upgrade authority and only allows an
upgrade with a one-time hash signature, a public waiting period and, optionally, a Squads co-sign.

### [solana-authority-audit](https://github.com/Everleafapp/solana-authority-audit) &nbsp;<sub>new</sub>

Who can upgrade this program, mint this token, freeze accounts or change the multisig? A read-only tool that lists every
authority behind a Solana project and how safe each key is.

### [stake-bunker](https://github.com/Everleafapp/stake-bunker) &nbsp;<sub>new</sub>

Lock staked SOL behind a one-time hash key with a delay, so a stolen withdraw key alone can't take it. A program
becomes the stake's lockup custodian and only co-signs after a hash-signed approval and a waiting period.

<img src="assets/divider.svg" width="100%" alt="">

## ✦ Proofs, signatures and encryption

<p align="center"><img src="assets/proof.svg" alt="A STARK proof being folded and checked" width="100%"></p>

### [pq-verifiers](https://github.com/Everleafapp/pq-verifiers)
![Solidity](https://img.shields.io/badge/Solidity-0d1211?style=flat-square&logo=solidity) ![Cairo](https://img.shields.io/badge/Cairo-0d1211?style=flat-square) ![vectors](https://img.shields.io/badge/NIST%20vectors-pass-19c2a8?style=flat-square)

Drop-in verifiers for hash-based and post-quantum signatures, Leaf WOTS+ and SLH-DSA (SHA2-128s/128f, checked
against NIST ACVP vectors), with gas measured on 12 EVM chains and a Cairo verifier for Starknet.

```solidity
import {LeafWotsFast} from "pq-verifiers/src/wots/LeafWotsFast.sol";
import {SlhDsaSha2} from "pq-verifiers/src/slh-dsa/SlhDsaSha2.sol";

require(!leafUsed[leafIndex], "leaf used");          // one-time keys: your contract tracks them
leafUsed[leafIndex] = true;
require(LeafWotsFast.verify(sig, digest, leafIndex, path, root, pubSeed, kind, epoch), "bad signature");

require(SlhDsaSha2.verify(SlhDsaSha2.sha2_128s(), pk, message, ctx, sig), "bad signature");
```

### [stark-reserves](https://github.com/Everleafapp/stark-reserves)
![Rust](https://img.shields.io/badge/Rust-0d1211?style=flat-square&logo=rust) ![WASM](https://img.shields.io/badge/WASM-browser-19c2a8?style=flat-square&logo=webassembly)

STARK proofs of reserves: that tokens minted on other chains are backed, that a card float covers every card balance
(each user can check their own balance is counted), and vault totals per chain. Hash-based, no trusted setup, and
checked in your browser in milliseconds.

```sh
cargo build --release
B=target/release/stark-reserves
node builder/reserves-statement.mjs --config builder/chains.example.json --sample --out statement.json
$B reserves prove --input statement.json --out proof.json
./wasm/build.sh && python3 -m http.server     # then open http://localhost:8000/wasm/verify.html
```

### [pq-channel](https://github.com/Everleafapp/pq-channel)
![TypeScript](https://img.shields.io/badge/TypeScript-0d1211?style=flat-square&logo=typescript) ![FIPS 203](https://img.shields.io/badge/ML--KEM--768-FIPS%20203-19c2a8?style=flat-square)

Encryption that stays private even if someone records it today and gets a quantum computer later: X25519 **and**
ML-KEM-768 together, HKDF over both secrets, XChaCha20-Poly1305. Used for device pairing, sealed card details and
payment notes. Tested against the NIST and RFC vectors.

```js
import { generateKeyPair, seal, open } from "@everleaf/pq-channel";

const me = generateKeyPair();                         // secretKey: 32-byte seed, keep it safe
const box = seal(me.publicKey, new TextEncoder().encode("hello, later"), { context: "demo" });
const text = new TextDecoder().decode(open(me.secretKey, box, { context: "demo" }));
```

### [leaf-shield](https://github.com/Everleafapp/leaf-shield)
![Rust](https://img.shields.io/badge/Rust-0d1211?style=flat-square&logo=rust) ![research](https://img.shields.io/badge/research-not%20deployed-d23b2c?style=flat-square)

Research into confidential transfers built only on hashes and STARK proofs: notes, nullifiers, view keys and
association sets, with compliance designed in from the start. **Not deployed, not for real funds**, and the proofs
don't hide data yet: the README says exactly what they reveal.

```sh
cargo test --release            # constraint coverage, end-to-end pool, cheating provers
cargo run --release --example bench
```

<img src="assets/divider.svg" width="100%" alt="">

## 🖥 App and docs

### [Leafy](https://github.com/Everleafapp/Leafy)
![Desktop](https://img.shields.io/badge/Mac%20·%20Windows%20·%20Linux-0d1211?style=flat-square)

The Everleaf agent for your computer. Your keys, your vault's 24 words and every leaf key stay on your machine, in the
system key store; every signature is made there.

### [Docs](https://github.com/Everleafapp/Docs)

Everything about Everleaf: launches, the Leaf Vault, contracts per chain, and a page for every repo above.

<img src="assets/divider.svg" width="100%" alt="">

## Use it safely

- Most repos are **beta and not audited**. Read a repo's `SECURITY.md` before using it with real funds.
- Hash-based signatures are *believed* to resist known quantum attacks. Nothing here is "quantum-proof", and a vault
  doesn't make the rest of a chain quantum-safe (fee payers and validators still use classical keys).
- Found a security issue? Report it privately, as each repo's `SECURITY.md` explains. Please don't open a public issue.

<p align="center">
  <img src="assets/divider.svg" width="100%" alt=""><br>
  <sub><b>Everleaf</b> · every leaf signs once · <a href="https://everleaf-app.xyz">everleaf-app.xyz</a></sub>
</p>
