# Docker Fundamentals

Date: 2026-12-28
Status: Conceptual revision and planned exercise

## Objective

Understand containerization and basic Docker
operations for application deployment.

## Containers vs Virtual Machines

Virtual machines generally run separate
guest operating systems.

Containers isolate application processes
while sharing the host operating system
kernel.

## Docker Components

- Docker Engine: Builds and runs containers.
- Dockerfile: Defines image build instructions.
- Image: A packaged application template.
- Container: An instance of an image.
- Registry: Stores and distributes images.
- Volume: Provides persistent data storage.

## Illustrative Commands

Check the installed Docker version:

```bash id="f1j2uc"
docker --version
```

List locally available images:

```bash id="nmlfc2"
docker images
```

List running containers:

```bash id="0o55gn"
docker ps
```

List all containers:

```bash id="n43lb8"
docker ps -a
```

Run a basic test container:

```bash id="bhytfq"
docker run --rm hello-world
```

The test command may download an image
if it is not already available locally.

These commands are illustrative and have
not been executed during this revision.

## Planned Practical Exercise

1. Review Docker installation requirements.
2. Check available memory and disk space.
3. Confirm Docker availability.
4. Review potential resource costs.
5. Run a basic test container.
6. Inspect images and container status.
7. Document actual observations.

## Security and Cost Management

Use trusted container images.

Avoid unnecessary privileged containers.

Never include credentials in Dockerfiles
or publish sensitive environment variables.

Review cloud resource costs before testing.

Avoid deleting existing images or containers
without confirming their purpose.

## Learning Status

This document introduces containerization
and Docker fundamentals.

Docker installation, image downloads and
container execution remain pending
practical verification.