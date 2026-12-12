# Zarel

**Build agents for a business that never stops changing.**

Zarel is a platform for building AI agents. What the agent can do and who authorizes it isn't left in a prompt the model can ignore, or scattered across code and a database: it's in a contract. The model proposes each action, and an engine checks it against the contract before it runs: code, not AI. Before you publish a change to the contract, you see which real cases would have gone differently, and it applies with no redeploy.

The data the agent needs, users and roles, approvals, environments and channels come built in, declared in the same contract.

Every change the agent makes through Zarel is recorded with the contract version that allowed it. State transitions and flow steps are hash-chained and sealed with signed checkpoints, so an auditor can check the record offline with a verifier they run themselves. It is tamper-evident: it detects an alteration, it does not prevent one.

Pre-launch: it can't be tried yet. No certifications.

## Public today, on npm

| Package | What it is | License |
| --- | --- | --- |
| [`@zarel-ai/audit-chain`](https://www.npmjs.com/package/@zarel-ai/audit-chain) | Offline verifier for the audit hash chain. Zero runtime dependencies. | Apache-2.0 |
| [`@zarel-ai/audit-tsa`](https://www.npmjs.com/package/@zarel-ai/audit-tsa) | Offline RFC 3161 timestamp-token verifier and Merkle inclusion proofs. | Apache-2.0 |
| [`@zarel-ai/cli`](https://www.npmjs.com/package/@zarel-ai/cli) | The `zarel` CLI, including `zarel verify`. | MIT |
| [`@zarel-ai/sdk`](https://www.npmjs.com/package/@zarel-ai/sdk) | TypeScript SDK for the Zarel API. | MIT |

Their source is public in this organization:

- [`zarel-audit-verifier`](https://github.com/Zarel-AI/zarel-audit-verifier): `audit-chain` and `audit-tsa`.
- [`zarel-cli`](https://github.com/Zarel-AI/zarel-cli): `cli`.
- [`zarel-sdk-typescript`](https://github.com/Zarel-AI/zarel-sdk-typescript): `sdk`.

## Opening next

These repositories exist and get their first source soon. Their packages are not on npm yet.

- [`zarel-contract`](https://github.com/Zarel-AI/zarel-contract): the contract language. `@zarel-ai/contract`, its offline validator `@zarel-ai/contract-validate`, and `zarel-contract-design`, the skill an AI assistant uses to design a contract with you.
- [`zarel-ui`](https://github.com/Zarel-AI/zarel-ui): `@zarel-ai/react`, `@zarel-ai/ui-kit` and `@zarel-ai/web-auth`, for building applications on Zarel.
- [`zarel-openapi`](https://github.com/Zarel-AI/zarel-openapi): the OpenAPI description of the Zarel API.
- [`zarel-channels`](https://github.com/Zarel-AI/zarel-channels): messaging channels, starting with the WhatsApp Cloud API.
- [`zarel-payments`](https://github.com/Zarel-AI/zarel-payments): the payment port and its provider adapters.

Channels and payments are open so that anyone can read how Zarel handles messages and money.

The runtime itself is closed source.

## Reading

Articles for whoever builds agents, and some written for one solution, at [zarel.ai/blog](https://zarel.ai/blog), starting with [You can't fight probabilism with probabilism](https://zarel.ai/blog/you-cant-fight-probabilism-with-probabilism).

## Contact

[hello@zarel.ai](mailto:hello@zarel.ai) · [LinkedIn](https://www.linkedin.com/company/zarel/) · Security reports: see [SECURITY.md](https://github.com/Zarel-AI/.github/blob/main/SECURITY.md).
