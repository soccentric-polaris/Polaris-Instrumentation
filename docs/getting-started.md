# Getting started with Polaris-Instrumentation

## Prerequisites

`make` and Docker usable without sudo (`make setup` prepares the host). For host-native builds (`BUILD_IN_DOCKER=0`): a C++17 toolchain, CMake and protoc/gRPC.

## Build

```bash
make build                     # in Docker by default
make build BUILD_IN_DOCKER=0   # host toolchain
```

## Run

Not applicable: the daemons run on a device under systemd (`system/`); there is no run target.

## Test

```bash
make test
make check-format
```

## Troubleshooting

- The Yocto recipe does not list the RZ/G2L board (`smarc-rzg2l`) and has no descriptors for it (see `kas/repos/polaris-instrumentation.yaml` in Polaris-OS).
- The older overview says builds are host-native; the Makefile now defaults to Docker.
