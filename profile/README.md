# Zarel

**AI proposes, the contract decides.**

Zarel is a platform for building AI agents that run real operations: charging, approving, changing data. What the agent may do is written in a contract: the steps, the data, who authorises what and within which limits. The model proposes each action, and an engine checks it against the contract before it runs. The engine is code, not a model: if the contract doesn't allow it, it doesn't run.

Change the contract and the agent changes, with no code to generate and no redeploy. Before you publish a change, you see which real cases would have gone differently. The data the agent needs, users and roles, approvals, environments and channels come built in, declared in the same contract.

Every change the agent makes through Zarel is recorded with the contract version that allowed it. State transitions and flow steps are hash-chained and sealed with signed checkpoints, so an auditor can check the record offline with a verifier they run themselves. It is tamper-evident: it detects an alteration, it does not prevent one.

Pre-launch: it can't be tried yet. No certifications.

## Open source, on npm

Each repository publishes its packages to npm from its own CI, with provenance.

| Repository | Packages | What it is | License |
| --- | --- | --- | --- |
| [`zarel-contract`](https://github.com/Zarel-AI/zarel-contract) | [`contract`](https://www.npmjs.com/package/@zarel-ai/contract), [`contract-validate`](https://www.npmjs.com/package/@zarel-ai/contract-validate), [`contract-templates`](https://www.npmjs.com/package/@zarel-ai/contract-templates), [`contract-design`](https://www.npmjs.com/package/@zarel-ai/contract-design) | The contract language: its parser and schema, an offline validator, ready-made contract templates, and `zarel-contract-design`, the skill an AI assistant uses to design a contract with you. | MIT |
| [`zarel-sdk-typescript`](https://github.com/Zarel-AI/zarel-sdk-typescript) | [`sdk`](https://www.npmjs.com/package/@zarel-ai/sdk), [`edge-kit`](https://www.npmjs.com/package/@zarel-ai/edge-kit), [`egress-http`](https://www.npmjs.com/package/@zarel-ai/egress-http) | The TypeScript SDK for the Zarel API, and what the edge processes share. | MIT |
| [`zarel-cli`](https://github.com/Zarel-AI/zarel-cli) | [`cli`](https://www.npmjs.com/package/@zarel-ai/cli) | The `zarel` CLI, including `zarel verify`. | MIT |
| [`zarel-openapi`](https://github.com/Zarel-AI/zarel-openapi) | [`openapi`](https://www.npmjs.com/package/@zarel-ai/openapi) | The OpenAPI description of the Zarel API. | MIT |
| [`zarel-ui`](https://github.com/Zarel-AI/zarel-ui) | [`react`](https://www.npmjs.com/package/@zarel-ai/react), [`ui-kit`](https://www.npmjs.com/package/@zarel-ai/ui-kit), [`web-auth`](https://www.npmjs.com/package/@zarel-ai/web-auth) | For building applications on Zarel. | MIT |
| [`zarel-audit-verifier`](https://github.com/Zarel-AI/zarel-audit-verifier) | [`audit-chain`](https://www.npmjs.com/package/@zarel-ai/audit-chain), [`audit-tsa`](https://www.npmjs.com/package/@zarel-ai/audit-tsa) | Offline verifiers for the audit hash chain and its RFC 3161 timestamps. | Apache-2.0 |
| [`zarel-channels`](https://github.com/Zarel-AI/zarel-channels) | [`channel-port`](https://www.npmjs.com/package/@zarel-ai/channel-port), [`channels`](https://www.npmjs.com/package/@zarel-ai/channels), [`channels-edge`](https://www.npmjs.com/package/@zarel-ai/channels-edge) | Messaging channels, starting with the WhatsApp Cloud API. | Apache-2.0 |
| [`zarel-payments`](https://github.com/Zarel-AI/zarel-payments) | [`payment-port`](https://www.npmjs.com/package/@zarel-ai/payment-port), [`payment-fake`](https://www.npmjs.com/package/@zarel-ai/payment-fake), [`payments`](https://www.npmjs.com/package/@zarel-ai/payments), [`payments-edge`](https://www.npmjs.com/package/@zarel-ai/payments-edge) | The payment port and its provider adapters. | Apache-2.0 |

Every package is under the `@zarel-ai` scope. Channels and payments are open so that anyone can read how Zarel handles messages and money.

The runtime itself is closed source.

## Reading

Articles for whoever builds agents, and some written for one solution, at [zarel.ai/blog](https://zarel.ai/blog), starting with [You can't fight probabilism with probabilism](https://zarel.ai/blog/you-cant-fight-probabilism-with-probabilism).

## Contact

[hello@zarel.ai](mailto:hello@zarel.ai) · [LinkedIn](https://www.linkedin.com/company/zarel/) · Security reports: see [SECURITY.md](https://github.com/Zarel-AI/.github/blob/main/SECURITY.md).
