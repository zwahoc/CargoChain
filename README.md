<div align="center">
  <h1>CargoChain</h1>
  <p><strong>Fund a delivery and pay the carrier one verified checkpoint at a time.</strong></p>
  <p>
    <a href="contracts/DeliveryEscrow.sol"><img src="https://img.shields.io/badge/Solidity-0.8.35-334155" alt="Solidity 0.8.35"></a>
    <a href="src/App.jsx"><img src="https://img.shields.io/badge/React-18-087EA4" alt="React 18"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/Licence-MIT-16804A" alt="MIT licence"></a>
  </p>
  <a href="docs/screenshots/checkpoint-review.png"><img src="docs/screenshots/checkpoint-review.png" width="760" alt="Pickup proof awaits review. The shipper can release 112 C. or request a correction. Transit and handover remain locked."></a>
  <p><em>Local demo with fictional shipments, a sample proof image and a simulated wallet connection.</em></p>
  <p><a href="docs/Setup.md">Setup</a> · <a href="docs/Architecture.md">Architecture</a> · <a href="API.md">API</a> · <a href="CONTRIBUTORS.md">Team</a></p>
</div>

A carrier may wait days for a shipment to reach its destination. We built CargoChain so carriers can get paid for work along the way. Shippers compare proposals, agree on a payment split before pickup and keep the balance in escrow until they verify each stop.

**[@zwahoc](https://github.com/zwahoc) implemented CARGO settlement, checkpoint payouts, refunds and gas reimbursement**, along with negotiated shipment changes, private chat and carrier ratings. [Full contribution breakdown](CONTRIBUTORS.md)

## From pickup to payment

In the demo, a shipment from Shah Alam to Petaling Jaya costs **320 C.** The carrier proposes **112 C.** for pickup, **96 C.** for transit and **112 C.** for handover.

1. **The shipper funds the plan.** The shipper chooses one proposal and locks the full fee in [DeliveryEscrow](contracts/DeliveryEscrow.sol). A separate reserve covers eligible proof submission costs.
2. **The carrier submits a photo.** For new uploads, the [browser](src/utils/proofCrypto.js) encrypts the photo before sending it to IPFS through Pinata. The contract records the reference. The [Express API](server/routes/proofs.js) checks the viewer's wallet and role before releasing a decryption key.
3. **The shipper reviews pickup.** Approval transfers 112 C. to the carrier and leaves 208 C. in escrow. If the shipper requests a correction, all 320 C. stay locked until a payment or refund.

### What if the photo changes during review?

A carrier can withdraw a photo and submit a replacement while the shipper still has the first one open. The [review screen](src/pages/Track.jsx) sends the submission number with the decision. If the number has changed, the contract refuses the transaction. The shipper has to review the replacement and submit a new decision. This extra step prevents an old approval from paying for a photo the shipper has never seen. [See the regression test](test/cargoIntegration.test.js#L39-L49).

## Marketplace and payment history

<table>
  <tr>
    <td width="50%" valign="top"><a href="docs/screenshots/marketplace.png"><img src="docs/screenshots/marketplace.png" alt="Marketplace listings with pickup and delivery locations, shipment contents, fees and deadlines"></a></td>
    <td width="50%" valign="top"><a href="docs/screenshots/payments.png"><img src="docs/screenshots/payments.png" alt="Account history listing escrow funding, reserve funding and carrier gas reimbursements by shipment"></a></td>
  </tr>
  <tr>
    <td>Carriers compare routes, fees and deadlines.</td>
    <td>Shippers trace payments by shipment.</td>
  </tr>
</table>

**Who pays for gas?** The carrier pays the network fee in ETH upfront. The first successful proof submission at each checkpoint can earn a capped reimbursement in CARGO. The shipper gets the unused reserve back when the shipment settles. The carrier's delivery fee stays intact.

<details>
<summary>See the breakdown for a completed 480 C. delivery</summary>

The shipper funded a separate 50 C. reserve. The carrier received the full 480 C. delivery fee plus reimbursement for submitting proof.

![Completed delivery showing the fee released, gas reimbursed and unused reserve returned to the shipper](docs/screenshots/escrow.png)

</details>

## Quick start

Use Git, npm and **Node.js 22.12 or later in the 22.x line**. You can test escrow and refunds without a wallet or cloud account. From the repository root, install dependencies and start a disposable Ganache chain.

```sh
npm ci --ignore-scripts
npm run chain
```

Keep the first terminal open and its test keys private. In a second terminal, compile the contracts and run the Truffle tests.

```sh
npm run compile
npm test
```

**To run the full app**, stop the test chain and follow the [setup guide](docs/Setup.md#run-the-full-application). The React and Vite client uses ethers.js v6 and MetaMask. The Node.js API requires Supabase for chat and wrapped keys, plus Pinata for encrypted uploads. Once configured, `npm run dev:all` redeploys the contracts and seeds 13 fictional shipments by default.

## What we verified

**320 tests passed** in a local run with Node.js 22.23.2, npm 10.9.8 and disposable Ganache chains. The production build passed with a warning about the JavaScript bundle size.

| Suite | Passed | Example |
| --- | ---: | --- |
| Contracts | 94 | A paid checkpoint cannot pay out twice. |
| Frontend | 205 | A new wallet can fund a plan and amend it without unlimited token approvals. |
| Server | 18 | An unrelated wallet cannot retrieve a proof key. |
| Demo seed | 3 | The seed rejects duplicate demo accounts. |

The frontend total includes one [opt-in Ganache test](src/utils/cargoFunding.integration.test.js). The default run skips it. [Reproduce the checks](docs/Setup.md#run-the-tests-locally).

**Separate integration checks** used disposable Ganache wallets, the MetaMask extension, a local Supabase instance and live Pinata storage. MetaMask signed registration, sign-in and payment approval. A message reached the other wallet through Realtime. The shipper opened an encrypted sample image, approved the checkpoint and released 100 C. to the carrier. An unrelated wallet could access neither the conversation nor the proof key.

The database checks used the [table permissions in the setup guide](docs/Setup.md#supabase). We did not verify a hosted Supabase deployment.

The contracts record the shipper's decision and cannot verify physical delivery independently. Use fictional data and test funds on the local network. [Security and privacy](SECURITY.md)

## Explore the project

- [Follow a shipment](docs/BusinessFlow.md) from competing proposals to delivery, cancellation or refund.
- [Trace a payment](docs/Spec.md#cargo-payment-and-gas-accounting) through the ETH-backed CARGO token, escrow and reserves. [CargoToken](contracts/CargoToken.sol) issues 10,000 C. per ETH deposited.
- [Change a route](docs/Agreement-Changes.md) without renumbering completed checkpoints or rewriting earlier payouts.
- [See the architecture](docs/Architecture.md) or look up [contract calls and events](API.md).

## Team and licence

We built CargoChain for BMIS2003 Blockchain Application Development at TAR UMT.

[@zwahoc](https://github.com/zwahoc) · [@Cstan0824](https://github.com/Cstan0824) · [@Wa1tonGan](https://github.com/Wa1tonGan) · [@melissa0619](https://github.com/melissa0619)

The code retains the original [MIT licence](LICENSE). The four [application illustrations](src/assets/02_illustrations_generated) were AI-generated for the project.
