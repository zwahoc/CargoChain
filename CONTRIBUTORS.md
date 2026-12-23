# Contributors

We built CargoChain as a team project for BMIS2003 Blockchain Application Development at TAR UMT. This repository presents a snapshot of the application. The original development history is available in the [team repository](https://github.com/Cstan0824/CargoChain).

| Contributor | Work on CargoChain |
| --- | --- |
| [@zwahoc](https://github.com/zwahoc) | Implemented CARGO conversion, escrow settlement, refunds and gas reimbursement. Added negotiated changes, cancellation, tips, wallet profiles, private chat and carrier ratings. Wrote tests for payment and lifecycle rules and made the demo seed portable. |
| [@Cstan0824](https://github.com/Cstan0824) | Set up the application, wallet connection and navigation. Developed the desktop interface, encrypted IPFS proof flow, Pinata integration, proof API and tests. Added marketplace demo data. |
| [@Wa1tonGan](https://github.com/Wa1tonGan) | Built the initial delivery escrow and the interfaces for creating requests, proposing milestones, reviewing offers and funding a shipment. |
| [@melissa0619](https://github.com/melissa0619) | Implemented milestone tracking, the delivery timeline, the initial photo upload flow with Supabase and the verification feedback shown to users. |

The team developed several features in stages. For example, the tracking interface first used Supabase uploads. The current version encrypts new photos in the browser and stores the ciphertext on IPFS. Supabase now stores wrapped proof keys and chat records.
