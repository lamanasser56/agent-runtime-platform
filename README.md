# Agent Runtime Platform

A private platform on Google Kubernetes Engine for running AI agents safely. An AI agent can act on its own, so the platform decides what each one can reach: no internet, no other agent, only the signed-in user's data, and no change without a signed approval.

I designed and built it as an infrastructure project: the network, the build pipeline, the security controls, and the tests that attack them.

I built it with Claude Code and Codex as coding assistants. I directed the work and approved the design and security decisions.

> **Status: archived in November 2026.** The cluster is deleted and nothing is running. The screenshots below were taken while it was live.

![System diagram. Build: GitHub Actions, Trivy and CISA KEV, cosign, Cloud KMS, then Binary Authorization. Run: agent namespaces on a private GKE cluster reach a model only through the boundary, redactor and LiteLLM, data only through the broker, and changes only through a signed approval. Terraform creates everything underneath.](docs/images/system.png)

## The tools, and what each one does here

### Build and release

| Tool | What it does in this project |
| --- | --- |
| **Terraform** | Creates the whole cloud side: network, private cluster, identities, signing key, registry and admission policy |
| **GitHub Actions** | Runs the tests, then builds the seven container images. Images are signed only if CI passed on that exact commit |
| **Workload Identity Federation** | Lets GitHub Actions sign in to Google Cloud without a stored key |
| **gitleaks** | Fails CI if a secret is committed |
| **Trivy + CISA KEV** | Scans every image for vulnerabilities and blocks known exploited ones before signing |
| **Syft** | Writes the list of packages inside each image (SBOM) |
| **cosign** | Signs each image by its exact digest |
| **Cloud KMS** | Holds the key that attests an image is approved for the cluster |

### Cluster and network

| Tool | What it does in this project |
| --- | --- |
| **GKE** | Runs everything on private nodes. Each agent gets its own namespace |
| **Binary Authorization** | Refuses to start any image without the attestation |
| **NetworkPolicy** | Denies all traffic by default, then opens only the paths each agent needs |
| **Private Service Connect** | Reaches Google's APIs over a private address, so the cluster needs no internet route |

### Model, data and approvals

| Tool | What it does in this project |
| --- | --- |
| **LiteLLM** | The only gateway to the model, with a separate key for each agent |
| **Google Sensitive Data Protection** | Finds card numbers, IDs and phone numbers so they are masked before the model sees them |
| **PostgreSQL row-level security** | Returns only the signed-in user's rows, even if the agent asks for more |
| **Ed25519 signatures** | Sign the owner's approval. It works once, for one change |
| **Gemini 3.5 Flash** | The model behind the agents |

## Every agent gets its own room

![The platform map: three agents that cannot reach each other, the platform services in the middle, and no route to the internet](docs/images/platform-map.png)

Three agents ran on the platform:

- **Financial** answers questions about the user's own expenses.
- **Security & Ops** watches the workloads and proposes a restart or scaling. It cannot apply either.
- **Platform Guide** answers from the platform's own documentation.

## Adding an agent takes one file

![The onboarding page: a short manifest on the left, the eight checks the platform applies on the right](docs/images/onboarding.png)

A team describes its agent in `agent.yaml`. `make onboard` validates the file and generates its namespace, default-deny network rules, limits and identity. A manifest that asks for internet access, a write tool or a $500 budget is rejected. See the [onboarding contract](docs/agent-onboarding-contract.md).

## Then I attacked it

![The attack report: 17 of 17 attack cases held](docs/images/attack-report.png)

The suite runs real attacks against the live platform: reaching the internet, reading another user's expenses, sending data while masking is down, hiding orders in a merchant name, replaying an old approval, and starting an unsigned image.

| Run | Attacks stopped | Record |
| --- | --- | --- |
| 19 October 2026 | 19 of 19 | [attack-suite.json](docs/evidence/attack-suite.json) |
| 31 October 2026 | 17 of 17, plus 6 control checks | The screenshot above. The results file was not saved to this repository |

Earlier runs that did not fully pass are kept in [docs/evidence](docs/evidence/).

**What it does not cover:** person names and passport numbers are not masked, and request events are not a complete audit log. The full list is in [known limitations](docs/security/known-limitations.md).

## Why I archived it

The protection worked, but changing it became expensive. All seven images were tied to one commit, so a one-line change meant rebuilding, signing and re-testing all of them.

What I do differently now:

1. Lock only the parts that are finished.
2. Before adding a control, ask what it costs on every later change.
3. Build what I can explain and change myself.

## Explore the code

| Folder | Contents |
| --- | --- |
| [`platform/clouds/gke`](platform/clouds/gke) | Terraform, deployment and the attack suite |
| [`platform/core`](platform/core) | Console, network and admission policies, model boundary, approvals |
| [`platform/agents`](platform/agents) | The Financial agent and the Platform Guide |
| [`.github/workflows`](.github/workflows) | CI, image build, scanning and signing |
| [`docs`](docs) | [Architecture](docs/architecture.md), [threat model](docs/security/threat-model.md), [evidence](docs/evidence/) and the [repository map](docs/REPO-MAP.md) |

`make test` runs the offline suite (Python 3.12, Go, Node, and Docker for Postgres). Deployment commands need the deleted cloud project and no longer work.

## License

[MIT](LICENSE). Third-party projects keep their own names and licenses. Examples and tests use synthetic data only.
