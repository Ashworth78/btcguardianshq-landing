# BTCGuardiansHQ website

This repo is the source of the one-page site at <https://btcguardianshq.info> (`index.html`: no scripts, no analytics, no external fonts).

The code and docs live in the main repo: <https://github.com/Ashworth78/btcguardianshq>. If this site and that repo ever disagree, the repo is right. Please tell me.

## What BTCGuardiansHQ is

A free, open-source, non-custodial **prototype** that tries to help a family inherit bitcoin. No custodian, no KYC, no token.

> **Unaudited prototype. Not for real funds.**
> `vault.js` has not been independently reviewed and is not production-ready. It refuses mainnet until it has had an outside review. Everything so far is tested on Signet or testnet, with fake data only.

## Status

**Works now (fake data and Signet only)**

- 3-of-5 Shamir shares of a BIP39 seed, encrypted with Argon2id and AES-256-GCM, created and rebuilt offline on Tails
- A plain-English heir runbook
- A miniscript heir path on Signet (owner spends at once, heir after a short test delay)
- PSBT inspect and signing from shares, on Signet and testnet only
- A 2-of-3 multisig spend on Signet, signed offline by two test signers

**Not yet**

- Mainnet (waits for an outside review; if the review says no, it stays a prototype)
- Multisig combined with the heir path
- Hardware-wallet signing
- Long `after()` locks, for example a 20-year delay
- An independent review

## Infrastructure

I run my own archival Bitcoin Core node and a private, LAN-only Mempool explorer for my own checking. The explorer is not public. Node proofs are in the main repo (`docs/Node-proofs.md`).

## Credits

Decaying-timelock miniscript wallets were pioneered by [Liana](https://wizardsardine.com/liana/) (Wizardsardine). [Sparrow Wallet](https://sparrowwallet.com/), [Bitcoin Core](https://bitcoincore.org/) and [Tails](https://tails.net/) are tools I use and respect. They do not endorse this project.

## Licence

MIT. See `LICENSE`.
