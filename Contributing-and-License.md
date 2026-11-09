# 🤝 Contributing and License

## License: GNU AGPL-3.0

IrisVeil is **free and open-source software** under the [GNU Affero General Public License v3.0 only](https://github.com/YourAKShaw/irisveil/blob/main/LICENSE).

| You may | On one condition |
| :--- | :--- |
| ✅ Use IrisVeil for anything, including your company's outreach | — |
| ✅ Study and change the code | — |
| ✅ Share copies, changed or not | Under the AGPL-3.0, with its source |
| ✅ Run a modified version as a network service | Offer its users the complete source of your version, for example with `IRISVEIL_SOURCE_URL` |

Versions released before the switch to the AGPL remain available under the MIT License they were published with. If the AGPL doesn't fit your use, contact the author about a separate commercial license.

## Contributor License Agreement

Before your first pull request is merged, you sign the [Contributor License Agreement](https://github.com/YourAKShaw/irisveil/blob/main/CLA.md) once:

1. Open your pull request.
2. The CLA bot comments with a link to the agreement.
3. Reply with the sentence it gives:

   ```text
   I have read the CLA Document and I hereby sign the CLA
   ```

That covers all your future contributions. The CLA keeps IrisVeil open source under the AGPL-3.0 and lets the maintainer also offer it under other terms, such as a hosted service. **You keep the copyright in your work.**

## How to contribute

| Contribution | Where to begin |
| :--- | :--- |
| Small fix or doc correction | Open a pull request with the problem and how you verified the fix |
| Bug, bad output on a real site, or doc issue | Use the matching [issue form](https://github.com/YourAKShaw/irisveil/issues/new/choose) |
| New feature, dependency, or result-format change | Open an issue first with the use case and trade-offs |
| Security vulnerability | Report it [privately](https://github.com/YourAKShaw/irisveil/security/advisories/new) |

Especially welcome: real websites where extraction or verification goes wrong, defences against injection cases the tests don't cover, and clearer docs.

## Development

```sh
npm run check     # type-check + lint + tests
npm run build     # compile to dist/
```

The suite runs on Node's built-in test runner with no network and no API key, including end-to-end runs against a local fixture site and a fake model server. CI runs it on Node 22 and 24 and checks every commit message against [Conventional Commits](https://www.conventionalcommits.org/).

The full guide is in [CONTRIBUTING.md](https://github.com/YourAKShaw/irisveil/blob/main/.github/CONTRIBUTING.md).
