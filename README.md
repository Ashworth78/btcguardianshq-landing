# BTCGuardiansHQ website

This repo is the source of the site at <https://btcguardianshq.info> (`index.html` and `verify-pack-001.html`: no scripts, no analytics, no external fonts).

The code and docs live in the main repo: <https://github.com/Ashworth78/btcguardianshq>. If this site and that repo ever disagree, the repo is right. Please tell me.

## What BTCGuardiansHQ is

A free, open-source, non-custodial **prototype** that tries to help a family inherit bitcoin. No custodian, no KYC, no token.

> **Unaudited prototype. Not for real funds.**
> `vault.js` has not been independently reviewed and is not production-ready. It refuses mainnet until it has had an outside review. Everything so far is tested on regtest, Signet or testnet, with fake data only.

## Status

**Works now (fake data and Signet only)**

- 3-of-5 Shamir shares of a BIP39 seed, encrypted with Argon2id and AES-256-GCM, created and rebuilt offline on Tails
- A plain-English heir runbook
- A miniscript heir path on Signet (owner spends at once, heir after a short test delay)
- A repeat of that miniscript policy on Signet, 17 Dec 2026, built and signed with plain Bitcoin Core v32.1 descriptor wallets and software keys (owner spend confirmed, heir spend refused early, heir spend confirmed after 6 blocks)
- PSBT inspect and signing from shares, on Signet and testnet only (the key is found from the PSBT's own BIP32 derivation info, with a 1,000-index fallback search)
- A read-only offline key exposure check (`vault.js exposure`), using the levels of draft BIP-362 by duncan0k
- An heir vault that holds the heir key as a hash (`pkh()`) and uses a fresh heir key index on every refresh (`vault.js heir-vault`), on regtest, Signet and testnet only
- 157/157 unit tests passing, plus 25/25 live regtest checks against Bitcoin Core v32.1.0
- A 2-of-3 multisig spend on Signet, signed offline by two test signers

**Not yet**

- Mainnet (waits for an outside review; if the review says no, it stays a prototype)
- Multisig combined with the heir path
- Hardware-wallet signing of the miniscript path
- Long `after()` locks, for example a 20-year delay
- An independent review

## Infrastructure

I run my own archival Bitcoin Core node and a private, LAN-only Mempool explorer for my own checking. The explorer is not public. Node proofs are in the main repo (`docs/Node-proofs.md`).

## Credits

Decaying-timelock miniscript wallets were pioneered by [Liana](https://wizardsardine.com/liana/) (Wizardsardine). [Sparrow Wallet](https://sparrowwallet.com/), [Bitcoin Core](https://bitcoincore.org/) and [Tails](https://tails.net/) are tools I use and respect. Thanks also to draft [BIP-362](https://github.com/bitcoin/bips/pull/2294) (duncan0k) for the key exposure levels, and to [LearnBitcoin on Bitcoin Stack Exchange](https://bitcoin.stackexchange.com/a/133230/126964) for a careful review and the BIP-32 xpub-privacy caveat. They do not endorse this project.

## Licence

MIT. See `LICENSE`.
