<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imgs/logo_withText-on-dark.png">
    <img src="imgs/logo_withText-light.png" alt="inMediaVeritas" width="420">
  </picture>
</p>

<p align="center">
  <b>Verify news authenticity, cryptographically.</b><br>
  Media provenance infrastructure: original media is committed to IPFS and an on-chain record the moment it's captured, then confirmed by local witnesses who prove their eligibility with zero-knowledge proofs, without revealing who they are.
</p>

<p align="center">
  <a href="https://inmediaveritas.vercel.app/"><img alt="Website" src="https://img.shields.io/badge/website-inmediaveritas.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white"></a>
  <a href="https://github.com/InMediaVeritas/Documentation/blob/main/InMediaVeritas___BRAINS_2026_final.pdf"><img alt="IEEE BRAINS 2026" src="https://img.shields.io/badge/IEEE-BRAINS%202026-00629b?style=flat-square&logo=ieee&logoColor=white"></a>
  <img alt="Groth16 zk-SNARKs" src="https://img.shields.io/badge/zk--SNARKs-Groth16%20%2F%20BN254-6f42c1?style=flat-square">
  <img alt="IPFS" src="https://img.shields.io/badge/IPFS-Kubo-65c2cb?style=flat-square&logo=ipfs&logoColor=white">
  <img alt="Ethereum" src="https://img.shields.io/badge/Ethereum-smart%20contracts-3c3c3d?style=flat-square&logo=ethereum&logoColor=white">
</p>

<p align="center">
  <b>→ <a href="https://inmediaveritas.vercel.app/">inmediaveritas.vercel.app</a></b>
  &nbsp;·&nbsp; <a href="https://github.com/InMediaVeritas/Documentation/blob/main/InMediaVeritas___BRAINS_2026_final.pdf">Paper (PDF)</a>
  &nbsp;·&nbsp; <a href="https://github.com/InMediaVeritas/Documentation/blob/main/inMediaVeritas_BRAINS2026-presentation.pdf">BRAINS 2026 slides</a>
  &nbsp;·&nbsp; <a href="https://github.com/InMediaVeritas/Documentation">Documentation</a>
  &nbsp;·&nbsp; <a href="https://inmediaveritas.vercel.app/imgs/demo.mp4">Demo video</a>
</p>

---

## What is this

inMediaVeritas is a decentralized news-verification DApp developed at the Faculty of Informatics and Information Technologies, Slovak University of Technology (FIIT STU) in Bratislava. It builds a tamper-evident pipeline from raw media capture to a published article. No single party decides what's true: reporters, local witnesses and newsrooms each contribute to one public verification record.

The project and its paper, *inMediaVeritas: A Decentralized News Verification DApp Using zk-SNARKs and Blockchain Consensus*, were **presented at IEEE BRAINS 2026**.

→ [Read about the presentation on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7516430704088363009/)

This repository is the **project website**: the landing page at [inmediaveritas.vercel.app](https://inmediaveritas.vercel.app/), in English and Slovak.

## How verification works

1. **Capture & hash.** A reporter submits the original article or media, fingerprinted with a cryptographic hash the moment it's captured.
2. **Pin to IPFS.** The content is pinned to IPFS. Its content ID is a self-verifying fingerprint that anyone can check.
3. **Generate a zk-proof.** A Groth16 zk-SNARK proves the sender holds a valid, authority-issued credential without revealing who they are.
4. **Commit on-chain.** The proof and record are written to an Ethereum-compatible smart contract that any reader can check. The proof of concept currently runs on a local test chain.

| Role | What they do |
|---|---|
| Reporters | Capture original media and submit it with a hash and a zero-knowledge identity proof |
| Local witnesses | Confirm or dispute what happened by voting on-chain, deduplicated so no one votes twice |
| News agencies | Review provenance and witness consensus before publishing |

### Technical specification

| | |
|---|---|
| Proof system | Groth16 zk-SNARK |
| Proving curve | BN254 |
| In-circuit curve | Baby Jubjub |
| Content storage | IPFS (Kubo) |
| Verification layer | Ethereum smart contracts |
| Witness identity | Never revealed on-chain |

### System components

| Component | Role | Stack |
|---|---|---|
| Smart contract | `MediaVoting.sol`: on-chain events, media items, votes, Groth16 verifier hooks | Solidity, Foundry |
| Backend | Read-only API for on-chain events, IPFS upload/gateway relay | TypeScript, Express, ethers v6 |
| IMV app | Reporting, voting and zk-proof generation | Expo / React Native |
| ID app | Identity-credential wallet that holds the authority-issued credential | Expo / React Native |

The mobile wallet signs every chain write. The backend is only a convenience relay: it can't forge media or influence vote outcomes. Details are in the [Documentation](https://github.com/InMediaVeritas/Documentation) repo.

## Related

- [Documentation](https://github.com/InMediaVeritas/Documentation): full technical documentation
- [Paper (PDF)](https://github.com/InMediaVeritas/Documentation/blob/main/InMediaVeritas___BRAINS_2026_final.pdf): the final IEEE BRAINS 2026 paper ([LaTeX source](https://github.com/JakubIvacek/TP_InMediaVeritas))
- [Presentation slides](https://github.com/InMediaVeritas/Documentation/blob/main/inMediaVeritas_BRAINS2026-presentation.pdf): the IEEE BRAINS 2026 talk
- [imv_hackathon_season2](https://github.com/JakubIvacek/imv_hackathon_season2): Canton / DAML hackathon port of the voting logic
- [imv_email_templates](https://github.com/JakubIvacek/imv_email_templates): newsroom outreach email templates
- [Team](https://inmediaveritas.vercel.app/team.html): the people behind the project

## This repository

A static site with no build step: plain HTML, CSS and vanilla JS, with Bootstrap 5 from a CDN. It is deployed on Vercel.

```
index.html, team.html, subscribe.html   English pages
sk/                                     Slovak translation
maincss.css                             Styles (light/dark theme)
nav.js, theme.js                        Navigation and theme toggle
imgs/                                   Logos, architecture diagrams, demo video, paper PDF
```

To run it locally, open `index.html` in a browser or serve the folder:

```sh
python -m http.server 8000
```

---

<p align="center">© 2026 inMediaVeritas · FIIT STU, Bratislava</p>
