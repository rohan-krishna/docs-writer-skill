# Documentation Patterns

Use these patterns when drafting or rewriting pages. Start with the closest pattern, then adapt it to the audience and product.

## Installation or Getting Started

~~~md
# Install the CLI

The CLI lets you create projects, run local commands, and deploy releases. This guide shows you how to install it and verify that it works.

## Prerequisites

- Requirement one
- Requirement two

## Install the CLI

```bash
tool install
```

## Verify the Installation

```bash
tool --version
```

You should see the installed version printed in your terminal.
~~~

### Rewrite Notes
- Put prerequisites before commands.
- End with a clear success check.
- Keep troubleshooting out of the main path unless it affects most readers.

## Task Guide or How-To

~~~md
# Rotate API Keys

Use this process to rotate an API key without interrupting existing traffic.

## Create a New Key

...

## Update Your Environment

...

## Revoke the Old Key

...
~~~

### Rewrite Notes
- Use action headings.
- Keep step order strict.
- Explain why only when the reader needs it to make a safe decision.

## Concept or Explanation

~~~md
# How Caching Works

Caching stores expensive results so the application can serve future requests faster. In this system, the cache sits between the application and the data source.

## Default Behavior

...

## Cache Invalidation

...

## When to Bypass the Cache

...
~~~

### Rewrite Notes
- Start with the main idea in plain language.
- Move from default behavior to mental model to exceptions.
- Use one concrete example when the abstraction feels too loose.

## API or Reference

~~~md
# Create a Session

Create a session for an authenticated user.

## Request

`POST /v1/sessions`

## Parameters

- `userId` required
- `ttl` optional

## Response

...

## Errors

...
~~~

### Rewrite Notes
- Keep the order predictable.
- Put required fields before optional ones.
- Use short examples that match the documented contract.

## Upgrade or Migration Notes

~~~md
# Upgrade to Version 4

These changes apply if you are upgrading from version 3.x.

## Breaking Changes

### Configuration File Renamed

...

### Default Timeout Changed

...

## Recommended Upgrade Path

...
~~~

### Rewrite Notes
- State the affected versions immediately.
- Put breaking changes first.
- Pair each breaking change with the exact action needed.

## Good vs Weak Introductions

Good:

```md
Queues let you move slow work out of the request cycle. This guide shows you how to configure a queue, dispatch jobs, and process them in the background.
```

Weak:

```md
Queues are a very important part of many systems and can be configured in several ways depending on your architecture and business requirements.
```

## Good vs Weak Transitions

Good:

```md
Now that the client is configured, you can send your first request.
```

Weak:

```md
There are many things to consider next, but one thing you can do is send a request.
```

## Good vs Weak Prerequisites

Good:

```md
Before you begin, make sure you have Node.js 20 or later and an API token with project admin access.
```

Weak:

```md
There are some prerequisites that may be useful before proceeding.
```

## Good vs Weak Example Framing

Good:

```md
The following request creates a draft release:
```

Weak:

```md
Here is an example:
```
