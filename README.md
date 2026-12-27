# Polaris-Instrumentation

## Overview

Polaris-Instrumentation is a C++17 on-device management and observability suite: an `istate` hub and nine spoke daemons communicating by gRPC over Unix sockets, with a Yocto layer. Parts of it still carry Arches naming.

## How it fits

![How Polaris-Instrumentation fits in](docs/diagrams/system.drawio.svg)

Polaris-OS includes its Yocto layer through kas, but does not yet add the package to the image. Its HQ protocol was not matched to the Polaris-HQ gateway.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
