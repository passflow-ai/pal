# PAL - Passflow Agent Language

PAL is a declarative YAML-based DSL for defining AI agents. It provides a human-readable format for specifying agent behavior, tools, triggers, and model configuration.

## Overview

PAL (Passflow Agent Language) enables you to define AI agents as code, making them:

- **Version controlled** - Track changes with Git
- **Reproducible** - Same definition, same behavior
- **Portable** - Deploy across environments
- **Collaborative** - Review and iterate on agent definitions

## Quick Example

```yaml
apiVersion: pal/v1
kind: Agent

metadata:
  name: code-reviewer
  description: Reviews pull requests and provides feedback

spec:
  persona: |
    You are a senior software engineer who reviews code.
    Focus on code quality, best practices, and potential bugs.

  instructions: |
    When reviewing code:
    1. Check for common issues (null checks, error handling)
    2. Suggest improvements
    3. Be constructive and educational

  model:
    provider: anthropic
    id: claude-sonnet-4-20250514
    maxTokens: 4096
    temperature: 0.3

  tools:
    - github.get_pull_request
    - github.list_files
    - github.create_review
```

## Documentation

- [Specification](docs/specification.md) - Complete PAL specification
- [Examples](examples/) - Sample agent definitions
- [Schema](schema/) - JSON Schema for validation

## Schema

The JSON Schema for PAL is available at [`schema/pal-v1.schema.json`](schema/pal-v1.schema.json).

Use it to validate your PAL files:

```bash
# With ajv-cli
npx ajv validate -s schema/pal-v1.schema.json -d my-agent.yaml

# With yajsv
yajsv -s schema/pal-v1.schema.json my-agent.yaml
```

## IDE Support

For VS Code, add to your settings:

```json
{
  "yaml.schemas": {
    "https://raw.githubusercontent.com/passflow-ai/pal/main/schema/pal-v1.schema.json": "*.pal.yaml"
  }
}
```

## License

Apache License 2.0 - See [LICENSE](LICENSE) for details.
