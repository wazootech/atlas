# Wazoo Atlas

Atlas is Wazoo's open-source, self-hostable answer to Palantir Foundry: an operational ontology facade built on top of the Worlds API and the Wazoo API, with Worlds as the memory substrate.

The ontology that shows its work. Every fact carries its evidence, every action carries its approval and receipt, and every correction supersedes without erasing what the system used to believe.

## Status

Proposal stage. The design record is [issue #1](https://github.com/wazootech/atlas/issues/1): narrow v1 scope, boundaries with Twins, the Console, Diagram, and wboard, the Worldfile and action-manifest sketches, acceptance criteria, and open questions.

Settled so far:

- Atlas is a separate gateway facade, not a mode inside the Console. The Console stays straightforward for builders. Atlas speaks domain language to operators.
- The v1 reference domain is Stripe customer operations: customers, subscriptions, payments, worlds, and usage, with one governed billing action. Wazoo's point of sale is Stripe through the Worlds Console and the Worlds API, and hosted Atlas reuses it.
- Atlas renders its Map through [Wazoo Diagram](https://github.com/wazootech/wazoo-diagram) rather than growing a second graph renderer.

## Related

- [Wazoo](https://wazoo.dev) and [Worlds](https://github.com/wazootech/worlds-sdk-ts), the memory substrate.
- [Wazoo Diagram](https://github.com/wazootech/wazoo-diagram), the embeddable diagram component Atlas consumes.

## License

MIT. See [LICENSE](LICENSE).
