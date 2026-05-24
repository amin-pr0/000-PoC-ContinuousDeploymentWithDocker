# 000-PoC-ContinuousDeploymentWithDocker

## Introduction

Continuous deployment with Docker is a common practice when, for example, a microservice architecture is small enough that it does not require a complex orchestrator like Kubernetes.

For standalone servers facing the public internet, deployment is relatively straightforward—configuring the `DOCKER_HOST` environment variable on the CI/CD runner is usually sufficient. However, exposing Docker daemons directly to the public internet presents a massive security risk, as access to the Docker API is fundamentally equivalent to root access on the host.

To mitigate this, a common practice is to place a load balancer in front of the servers, keeping the actual Docker hosts inside a private network. 

Ideally, domain-based routing is used (e.g., `vm1.docker.local`) to target individual hosts. However, if the infrastructure constraints restrict to **path-based routing exclusively** (e.g., `https://my-lb.com/vm1`), standard continuous deployment fails because the standard `DOCKER_HOST` variable does not natively support URL paths.

This Proof of Concept (PoC) provides a clean workaround to this architectural bottleneck.

## The Architecture of the PoC

To simulate this restricted environment locally, this repository spins up:
- **Two Docker-in-Docker (DinD) containers:** Simulating two private virtual machines running Docker daemons.
- **One HAProxy container:** Acting as the path/header-inspecting load balancer sitting in front of them.
- **One Docker CLI container (v27.1+):** Acting as the deployment client/CI runner sending the remote API commands.

---

*Note: Because `DOCKER_CUSTOM_HEADERS` is marked as experimental in v27.1, its syntax (currently a comma-separated list of `name=value` pairs) or behavior might shift in future major releases.*