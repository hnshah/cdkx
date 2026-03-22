# CDK-X

![Experimental](https://img.shields.io/badge/status-experimental-orange)
![CI](https://img.shields.io/github/actions/workflow/status/cdk-x/cdkx/ci.yml?branch=main)
![npm version](https://img.shields.io/npm/v/@cdkx-io/core)
![License](https://img.shields.io/badge/license-Apache--2.0-blue)
![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-yellow.svg)

**Infrastructure as Code for multi-cloud deployments**, built on the AWS CDK Construct model.

CDK-X lets you define cloud infrastructure using TypeScript/JavaScript and deploy it across multiple cloud providers using familiar CDK patterns. Start with Hetzner, expand to AWS, GCP, or Azure — all with the same composable construct model.

---

## Quick Start

### Installation

```bash
npm install -g @cdkx-io/cli
npm install @cdkx-io/core @cdkx-io/hetzner
```

### Your First Stack

```typescript
import { App, Stack } from '@cdkx-io/core';
import { Network, Server } from '@cdkx-io/hetzner';

const app = new App();
const stack = new Stack(app, 'my-stack');

const network = new Network(stack, 'vpc', {
  ipRange: '10.0.0.0/16',
});

const server = new Server(stack, 'web-server', {
  serverType: 'cx11',
  image: 'ubuntu-22.04',
  network,
});

app.synth();
```

Deploy:
```bash
cdkx deploy
```

---

## Features

- **CDK-Native:** Use familiar AWS CDK patterns (constructs, stacks, apps)
- **Multi-Cloud:** Start with Hetzner, expand to other providers
- **Type-Safe:** Full TypeScript support with IntelliSense
- **Composable:** Build higher-level abstractions from low-level resources
- **Git-Friendly:** Infrastructure definitions in version control

---

## Documentation

📖 **Full documentation:** [docs.cdkx.com](https://docs.cdkx.com)

- [Getting Started Guide](https://docs.cdkx.com/getting-started)
- [Concepts & Architecture](https://docs.cdkx.com/concepts)
- [Hetzner Provider Docs](https://docs.cdkx.com/providers/hetzner)
- [API Reference](https://docs.cdkx.com/api)
- [Contributing Guide](https://docs.cdkx.com/contributing)

---

## Status

⚠️ **Experimental:** CDK-X is in active development. APIs may change. Not recommended for production use yet.

We're building in public and welcome early feedback! See our [roadmap](https://github.com/cdk-x/cdkx/issues/39) for planned features.

---

## Project Structure

This is an Nx monorepo containing:

- **`packages/core`** - Core CDK-X framework
- **`packages/cli`** - Command-line interface
- **`packages/hetzner`** - Hetzner Cloud provider

---

## Contributing

We welcome contributions! See [CONTRIBUTING.md](https://docs.cdkx.com/contributing) for guidelines.

**Quick links:**
- [Report a bug](https://github.com/cdk-x/cdkx/issues/new?labels=bug)
- [Request a feature](https://github.com/cdk-x/cdkx/issues/new?labels=enhancement)
- [Join discussions](https://github.com/cdk-x/cdkx/discussions)

---

## License

Apache 2.0 - see [LICENSE](LICENSE) for details.

Copyright 2026 CDK-X Contributors
