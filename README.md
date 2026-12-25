<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/hero-still.png">
  <img src="./assets/hero.webp" width="100%" alt="Hav Tsegayea. Crypto payment platforms and post-quantum signing. An orange coin turns inside a brass and ivory lattice.">
</picture>

I'm a software and blockchain developer building from Ethiopia 🇪🇹. I work on the parts of a product that hold money: escrow, wallets, ledgers and transaction signing.

## Projects

<p align="center">
  <a href="https://github.com/abi677715-del/kuno-p2p-platform"><img src="./assets/project-kuno.png" width="32%" alt="Kuno P2P: a dollar coin and a birr coin"></a>
  <a href="https://github.com/abi677715-del/pq-wallet-signer"><img src="./assets/project-pq.png" width="32%" alt="pq-wallet-signer: a padlock whose body is a lattice with a coin inside"></a>
  <a href="https://github.com/abi677715-del/Magnet"><img src="./assets/project-magnet.png" width="32%" alt="Magnet: a horseshoe magnet pulling in small spheres"></a>
</p>

**[Kuno P2P](https://github.com/abi677715-del/kuno-p2p-platform)** lets people trade USDT for Ethiopian birr directly with each other. The seller's USDT stays in escrow until they confirm the payment, with identity checks, 2FA, trade chat and dispute handling.<br>
<sub>NestJS, Next.js, PostgreSQL, Prisma</sub>

**[pq-wallet-signer](https://github.com/abi677715-del/pq-wallet-signer)** signs blockchain transactions with the NIST post-quantum standards, or with a hybrid that is only valid when both the ECDSA and ML-DSA signatures check out. It is a research project, not an audited wallet.<br>
<sub>TypeScript, ML-DSA, SLH-DSA</sub>

**[Magnet](https://github.com/abi677715-del/Magnet)** finds affiliate partners with AI web search, rejects any address that wasn't in the real search results, and tracks each partner from found to registered.<br>
<sub>NestJS, PostgreSQL, Prisma, Claude</sub>

## What quantum-safe signing costs

A large quantum computer could forge the ECDSA signatures that Bitcoin and Ethereum rely on. The replacements are ready, but they are much bigger. Each cube below is 64 bytes, the size of one ECDSA signature.

<img src="./assets/signature-sizes.png" width="100%" alt="Signature sizes as stacks of 64-byte cubes. ECDSA: 64 bytes, 1 cube. ML-DSA: 3,309 bytes, 52 cubes. Hybrid: 3,375 bytes, 53 cubes. SLH-DSA: 7,856 bytes, 123 cubes.">

I measured these in [pq-wallet-signer](https://github.com/abi677715-del/pq-wallet-signer), along with signing and verification times. For the background, read my [short history of post-quantum cryptography](./POST-QUANTUM.md).

## What I work with

- **Blockchain:** Solidity, Rust, ethers, USDT on TRON
- **Backend:** TypeScript, Node.js, NestJS, PostgreSQL, Prisma, Socket.IO
- **Frontend:** React, Next.js, Tailwind CSS
- **Cryptography:** ECDSA, ML-DSA, SLH-DSA

## Work with me

I'm open to collaborating on DeFi, P2P trading and payment projects. Open an issue on any of my repositories to start a conversation.
