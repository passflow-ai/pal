# PAL Specification

PAL (Passflow Agent Language) is a declarative YAML-based DSL for defining AI agents.

## Document Structure

Every PAL document has four required top-level fields:

```yaml
apiVersion: pal/v1
kind: Agent
metadata:
  name: my-agent
spec:
  # Agent specification
```

### apiVersion

Always `pal/v1` for the current version.

### kind

Always `Agent` for agent definitions.

### metadata

Agent metadata:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Unique agent name (lowercase, alphanumeric, hyphens) |
| `description` | string | No | Human-readable description |
| `labels` | map | No | Key-value pairs for organization |
| `annotations` | map | No | Key-value pairs for metadata |

### spec

The agent specification. See below for all fields.

## Agent Spec Fields

### persona

Defines who the agent is. Can be a simple string:

```yaml
spec:
  persona: You are a helpful assistant.
```

Or a structured object:

```yaml
spec:
  persona:
    identity: You are a senior software engineer.
    tone: Professional but friendly.
```

### instructions

System prompt that guides agent behavior:

```yaml
spec:
  instructions: |
    When reviewing code:
    1. Check for security issues
    2. Suggest improvements
    3. Be constructive
```

### model

LLM configuration (required):

```yaml
spec:
  model:
    provider: anthropic      # Required: anthropic, openai, bedrock, azure, gemini
    id: claude-sonnet-4-20250514  # Required: model identifier
    maxTokens: 4096          # Optional: max response tokens (default: 4096)
    temperature: 0.7         # Optional: sampling temperature (default: 0.7)
    topP: 0.9                # Optional: top-p sampling
    stopSequences:           # Optional: stop generation sequences
      - "END"
```

### tools

List of MCP tools available to the agent (required):

```yaml
spec:
  tools:
    - github.get_pull_request
    - github.create_review
    - slack.send_message
```

### triggers

How the agent can be triggered:

```yaml
spec:
  triggers:
    # Cron trigger
    - type: cron
      schedule: "0 9 * * MON"  # Every Monday at 9am

    # Webhook trigger
    - type: webhook
      filters:
        event: pull_request
        action: opened

    # Slack trigger
    - type: slack
      channel: "#requests"

    # Email trigger
    - type: email
      filters:
        from: "customer@example.com"

    # Manual trigger (default if no triggers specified)
    - type: manual
```

### guardrails

Safety and compliance rules:

```yaml
spec:
  guardrails:
    allowedTools:            # Whitelist of allowed tools
      - database.query
    blockedTools:            # Blacklist of blocked tools
      - database.drop_table
    rateLimits:              # Rate limits per tool
      database.query: 100
    timeoutSeconds: 300      # Execution timeout (default: 300)
    maxIterations: 10        # Max ReAct loop iterations (default: 10)
    customRules:             # Custom CEL expressions
      no_pii: "!contains(output, '@')"
```

### approvals

Approval workflow configuration:

```yaml
spec:
  approvals:
    required: true           # Whether approval is needed
    approvers:               # Who can approve
      - team-lead@example.com
      - manager@example.com
    timeoutHours: 24         # Approval timeout (default: 24)
```

### output

Output handling:

```yaml
spec:
  output:
    format: json             # json, markdown, plaintext
    destination: slack       # Where to send output
    transform:               # Output transformations
      summary: "$.result.summary"
```

### pod

Kubernetes pod configuration for the executor:

```yaml
spec:
  pod:
    image: passflow/executor:latest
    resources:
      cpu: "500m"
      memory: "512Mi"
    environment:
      LOG_LEVEL: debug
```

## Model Providers

Supported providers:

| Provider | ID Format | Example |
|----------|-----------|---------|
| Anthropic | claude-{version} | claude-sonnet-4-20250514 |
| OpenAI | gpt-{version} | gpt-4o |
| AWS Bedrock | {provider}.{model} | anthropic.claude-3-sonnet |
| Azure OpenAI | {deployment-name} | my-gpt4-deployment |
| Google Gemini | gemini-{version} | gemini-1.5-pro |

## Validation

PAL files are validated against a JSON Schema. Required fields:

1. `apiVersion` must be `pal/v1`
2. `kind` must be `Agent`
3. `metadata.name` must be provided
4. `spec.model` must specify `provider` and `id`
5. `spec.tools` must have at least one tool

## File Naming

Recommended: `{agent-name}.pal.yaml`

Examples:
- `code-reviewer.pal.yaml`
- `support-agent.pal.yaml`
- `data-analyst.pal.yaml`
