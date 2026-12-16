![ASSERT Protocol — Agents act. ASSERT verifies.](./banner.png)

# ASSERT Protocol

**Agents act. ASSERT verifies.**

ASSERT provides open-source developer tools and public protocol specifications. The core verification engine and execution infrastructure are proprietary.

Did a payment follow its instructions? ASSERT compares a Solana USDC transfer with the intended sender, recipient, asset, amount, fee ceiling and deadline, then checks execution and finality.

## A successful transfer can still miss its target

In a synthetic example, an agent is allowed to spend up to 8,000 lamports on fees. A fee of 8,001 lamports breaks that instruction even if the recipient receives exactly 12.50 USDC. The offline examples let you reproduce that distinction without a wallet or network connection.

## Developer resources

| Start with | Use it to |
| --- | --- |
| [Protocol Specification](https://github.com/assert-protocol/protocol-specification) | Understand the eight checks and three verdicts |
| [TypeScript SDK](https://github.com/assert-protocol/typescript-sdk) | Request a read-only check from a compatible service |
| [Verification Examples](https://github.com/assert-protocol/verification-examples) | Run six synthetic comparisons locally |
| [Receipt Standards](https://github.com/assert-protocol/receipt-standards) | Validate a finalized payment receipt's structure |

A receipt describes a comparison. It does not prove who authorized a transfer or which model made a decision.

## Licensing

MIT covers the TypeScript SDK, verification examples, receipt JSON schemas and schema validation code. All rights are reserved in the organization profile, protocol specifications, original technical publications, logos and artwork. See the [brand notice](../TRADEMARKS.md).