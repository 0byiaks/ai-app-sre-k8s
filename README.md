# Relay: an AI chat app on AWS EKS, with an AI SRE agent

Relay is a chat app powered by Claude, running on Kubernetes (AWS EKS). When something breaks, an **AI SRE agent** investigates the cluster and posts the likely cause and a suggested fix to Slack, in about 12 seconds.

📖 **Full write-up:** [Medium article](ADD-YOUR-MEDIUM-LINK)

![Architecture](docs/images/architecture.png)

## What's in it

- **The app:** an nginx frontend and a Python (FastAPI) backend that streams answers from Claude, with a backup model, a rate limit, cost tracking and JSON logs.
- **Kubernetes:** Docker images that run as non-root, packaged as Helm charts. Tested locally on kind, then deployed to EKS.
- **Infrastructure as code:** Terraform for the VPC, EKS, ECR, Secrets Manager and IAM.
- **CI/CD:** GitHub Actions tests, lints, builds and deploys on every push to `main`. It logs in to AWS with OIDC, so no AWS keys are stored in GitHub.
- **Monitoring:** Prometheus, Grafana, Alertmanager, Loki and Alloy. There are 11 alert rules: 5 for Kubernetes health and 6 for AI problems such as spend, API key failures and slow answers.
- **The AI SRE agent:** a small Python service that uses Claude with 7 read-only tools to look at pods, logs, metrics and recent changes, then reports to Slack. A human always makes the fix.

## How the agent works

1. An alert fires. Alertmanager sends it to Slack and to the agent.
2. The agent sends the alert to Claude, with a runbook and a list of tools.
3. Claude asks for a tool ("show me the pods"). The agent runs it and sends back the result. This repeats, up to 8 rounds.
4. Claude writes a short report: what's wrong, the evidence, how sure it is, and the fix. The agent posts it to Slack.

**Guardrails:** read-only Kubernetes access, one investigation per incident, at most 10 investigations an hour, and no secret values ever shown to the model.

![Monitoring and the AI agent](docs/images/monitoring.png)

## Testing the agent

I broke the app 8 different ways and scored each report.

![Test results](docs/images/scorecard.png)

5 of 8 were right on the first try, and 7 of 8 after fixes. The fix for test 8 is in the runbook but hasn't been re-tested yet.

## Repo layout

| Folder | What it is |
|---|---|
| `app/backend/` | FastAPI backend: Claude calls, fallback, rate limit, `/metrics`, tests |
| `app/frontend/` | nginx and the chat page |
| `agents/sre_agent/` | The AI SRE agent: `server.py`, `agent.py`, `tools.py`, `runbook.md` |
| `helm/relay/` | Helm chart for the app, with alerts, dashboard and Ingress |
| `helm/sre-agent/` | Helm chart for the agent, with read-only RBAC |
| `monitoring/` | Values for kube-prometheus-stack, Loki and Alloy |
| `infra/shared/` | Terraform that stays: ECR, Secrets Manager, GitHub OIDC roles |
| `infra/eks/` | Terraform built and destroyed per session: VPC, EKS, add-ons, IAM for pods |
| `platform/` | External Secrets, gp3 storage class, CI deploy permissions |
| `scripts/` | `up.sh` and `down.sh`: build or tear down the whole environment |
| `.github/workflows/` | `ci.yml` (test, build, deploy) and `infra.yml` (up/down button) |
| `tests/load/` | k6 load test |

## Run it

### Locally with Docker (no AWS needed)

```bash
cp .env.example .env     # add your ANTHROPIC_API_KEY, or set RELAY_MOCK_LLM=true

docker build -t relay-backend:dev app/backend
docker build -t relay-frontend:dev app/frontend

docker network create relay
docker run -d --name backend  --network relay --env-file .env relay-backend:dev
docker run -d --name frontend --network relay -p 8080:8080 relay-frontend:dev
```

Open http://localhost:8080. Clean up with `docker rm -f frontend backend && docker network rm relay`.

### On AWS EKS

1. Apply `infra/shared` once with Terraform.
2. Put your Claude API key and Slack webhook into the two secrets it creates in Secrets Manager.
3. In GitHub, go to **Actions → Infra → Run workflow** and choose **up**. Terraform builds the cluster, then `up.sh` installs everything and deploys the app.
4. Push to `main` and the CI pipeline builds and deploys new versions.
5. When you're done, run **Infra → down** so nothing keeps costing money.

You can also run `./scripts/up.sh` and `./scripts/down.sh` from your laptop.

## Backend tests

```bash
cd app/backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
pytest
ruff check .
```

## Security notes

- No API keys or webhooks in Git. They live in AWS Secrets Manager and are copied into the cluster by External Secrets.
- No stored AWS keys. GitHub uses OIDC, and pods use EKS Pod Identity.
- The load balancer is limited to one IP address by default.
- The agent can only read. It cannot change or delete anything.