# Self-Hosted AI Infrastructure — Reference

A portfolio-safe reference for hosting agent and MCP workloads across Linux-based VPS and physical compute, with virtualization, containers, private access, and a database boundary. This repository contains generic documentation and a Compose reference template; it does not reproduce or configure any live host.

> **Safety and scope:** No real hostnames, IP addresses, network routes, VPN keys, credentials, operational files, or business data are included. The template is illustrative and is not a production deployment recipe.

## Architecture

```mermaid
flowchart TB
    U[Authorized operator] -->|private access| T[Tailscale overlay<br/>host-managed; config omitted]
    T --> V[VPS / Linux host]
    T --> B[Physical Linux host<br/>model-level reference only]
    B --> I[Incus virtualization boundary]
    V --> D[Docker Compose workloads]
    I --> D
    D --> R[Agent runtime<br/>Hermes Agent / upstream runtime]
    D --> M[MCP services]
    M --> P[(PostgreSQL<br/>private service network)]
    R -. optional, controlled egress .-> L[External model API]
```

The diagram is a generic logical view based on the stated technology stack, not a verified map of running services or network routes. OpenBot and other third-party software remain upstream dependencies; this repository does not include their source code.

## Reference environment

The experience represented by this portfolio item includes self-hosted Linux workloads across a VPS and a physical Dell PowerEdge T110 II, with Incus virtualization, Docker/Compose services, Tailscale private access, PostgreSQL, MCP services, and agent runtimes such as Hermes Agent. These are technology-level references only; no host-specific operational configuration is published.

## Generic Compose example

`examples/compose.reference.yaml` sketches a two-service pattern: a non-root, read-only MCP container and a PostgreSQL service reachable only on an internal Compose network. It uses required image and secret-file placeholders. The app image must implement the named secret-file variables before the example can run; this repository does not provide that image or application.

Review and adapt the template for a disposable environment. Do not copy production IPs, VPN settings, DNS names, secrets, database contents, or firewall rules into this repository.

## Engineering principles represented

- Keep administrative access on a private overlay; do not bind management interfaces to public addresses.
- Separate workloads with virtualization/container boundaries and least-privilege users.
- Keep stateful databases on private networks and avoid publishing database ports to the host.
- Use secret files or a dedicated secret manager instead of committed environment values.
- Prefer read-only filesystems, dropped capabilities, and explicit resource limits for application containers.
- Treat egress to model APIs as a separate, intentional network policy.
- Keep third-party agent runtimes clearly distinguished from custom services.

These are reference principles, not claims that a particular deployment has been fully audited or hardened.

## Use and limitations

- No stack is deployed by this repository, and no infrastructure is provisioned by the examples.
- The Compose file contains placeholders and is intentionally not runnable unchanged.
- No CI, host installation, backup/restore, monitoring, alerting, or disaster-recovery workflow is represented.
- Tailscale, Incus, Docker, PostgreSQL, Hermes Agent, and upstream agent software are not configured here.
- A production design still requires host-specific threat modeling, secret management, update policy, network review, backup strategy, and operational approval.

## 60-second walkthrough

1. Show the diagram and explain the separation between private host access, virtualization, containers, MCP services, and stateful data.
2. Open the Compose template and point to the non-root user, read-only container, dropped capabilities, internal database network, and secret-file placeholders.
3. Explain that the file is a generic reference, not a copy of the running deployment.
4. Identify third-party agent runtimes as upstream dependencies rather than original code.
5. Close with the limitations: no provisioning, production audit, real credentials, network config, or data are included.

## LinkedIn project description

**Self-Hosted AI Infrastructure — Reference** presents a generic architecture for running agent and MCP workloads across Linux hosts, Incus virtualization, Docker Compose, private Tailscale access, and PostgreSQL. It separates compute, application, and data boundaries while deliberately omitting real host configuration, network details, credentials, and business data. The repository is a reference artifact, not a deployed stack or production security certification.

## LinkedIn post draft

Self-hosting AI workloads is not just about getting a model or agent process to start. The boundaries around access, compute, containers, data, and outbound connectivity matter too.

I’ve prepared a portfolio-safe reference for the infrastructure patterns behind my AI engineering work: Linux hosts, Incus virtualization, Docker Compose, private Tailscale access, PostgreSQL, and MCP/agent services. The repository includes a logical Mermaid diagram and a generic Compose template showing a non-root, read-only service alongside a database on a private network.

It intentionally contains no real hostnames, IPs, VPN settings, credentials, operational files, or business data. It is documentation and a reference configuration—not a copy of a live deployment or a claim of production hardening.

#AIEngineering #SelfHostedAI #Linux #Docker #MCP #Infrastructure
