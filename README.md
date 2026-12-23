# agent-rules-core

Core engineering rules: architecture, repository boundaries, code style, function decomposition, versioning, configuration and rules maintenance.

## Install

```bash
git submodule add git@github.com:UiloOrg/agent-rules-core.git docs/agents/core
```

Use the public parent repository `UiloOrg/agent-rules` to mount all themes at once.
Rules are discovered by their frontmatter `description`; validation is run by the parent workspace.

## Contributing

- Keep rule files focused and each file below 25 KB.
- Every rule requires Skill frontmatter: `name` and `description`.
- Do not include credentials, internal infrastructure, private quotas or unreleased product parameters.
