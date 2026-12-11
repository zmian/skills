# iOS Web Native Shell

Audit, design, document, or implement native iOS shells around existing web apps using `WKWebView`.

The skill focuses on the web/native contract: authentication and cookies, navigation and deep links, JavaScript bridge messages, native SDK handoffs, storage, and security boundaries. Outputs can include an architecture document, bridge contract, implementation plan, code changes, or gap analysis.

## Install

Install only this skill from the shared repository:

```bash
npx skills add zmian/skills --skill ios-web-native-shell --global
```

Choose the supported agents you use at the prompt. For manual installation, clone the repository and link the complete folder into the agent's skills directory:

```bash
git clone https://github.com/zmian/skills.git ~/dev/skills
mkdir -p ~/.codex/skills
ln -s ~/dev/skills/skills/ios-web-native-shell ~/.codex/skills/ios-web-native-shell
```

Substitute your clone path if different. Inspect an existing destination before replacing it. Keep the references with the entrypoint. Start a new agent session if the skill is not discovered.

## Use

```text
Use $ios-web-native-shell to audit this iOS app and propose a native web shell architecture.
```

```text
Use $ios-web-native-shell to design a native iOS shell for this web app, including authentication, deep links, and the web/native bridge.
```

For agents without `$` invocation syntax, ask to use iOS Web Native Shell by name.

## References

- [Agent instructions](SKILL.md): workflow, implementation principles, and documentation structure.
- [Audit checklist](references/audit-checklist.md): inspect an existing app.
- [Shell implementation](references/shell-implementation.md): implement a new shell.
- [Bridge contract template](references/bridge-contract-template.md): document messages and ownership.

## Update

For a linked installation, run `git pull --ff-only` in your clone. Copied or uploaded installations must be refreshed separately.

## License

[MIT](../../LICENSE).

[Back to the skill index](../../README.md).
