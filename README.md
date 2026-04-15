<!-- GitAds-Verify: 4MVC2WWXN88IDCW8ZMICF485STFR1PSB -->

# DevOps Interview Questions

[![Sponsored by GitAds](https://gitads.dev/v1/ad-serve?source=atryx/devops-interview-questions@github)](https://gitads.dev/v1/ad-track?source=atryx/devops-interview-questions@github)

> 100+ real-world DevOps interview questions with detailed answers. Covers CI/CD, Docker, Kubernetes, Terraform, monitoring, networking, and security — from junior to principal level.

**These are the questions that actually come up in DevOps interviews — not textbook trivia.**

---

## Table of Contents

- [Linux & Networking](#linux--networking)
- [Git & Version Control](#git--version-control)
- [Docker & Containers](#docker--containers)
- [Kubernetes](#kubernetes)
- [CI/CD](#cicd)
- [Infrastructure as Code](#infrastructure-as-code)
- [Cloud Platforms](#cloud-platforms)
- [Monitoring & Observability](#monitoring--observability)
- [Security](#security)
- [System Design for DevOps](#system-design-for-devops)
- [Behavioral & Scenario Questions](#behavioral--scenario-questions)
- [Related Repos](#related-repos)
- [Contributing](#contributing)

---

## Linux & Networking

### Junior

#### What's the difference between a process and a thread?

**Answer:** A process is an independent execution unit with its own memory space. A thread is a lightweight unit within a process that shares the process's memory. Key differences:
- Processes are isolated; threads share heap memory
- Creating a process is expensive (fork); threads are lightweight
- A crash in one thread can kill the entire process
- Inter-process communication (IPC) is slower than thread communication

**Follow-up:** When would you use multi-process vs multi-threaded architecture?

#### How does DNS resolution work?

**Answer:**
1. Browser checks local cache → OS cache → `/etc/hosts`
2. Query goes to configured DNS resolver (recursive resolver)
3. Resolver queries root nameservers → TLD nameservers → authoritative nameservers
4. Authoritative NS returns the IP address
5. Resolver caches the result (TTL-based) and returns to client

**What interviewers look for:** Understanding of caching at each layer, TTL implications, and how DNS issues affect application behavior.

#### Explain file permissions in Linux (rwx, chmod, chown)

**Answer:**
- `r` (4) = read, `w` (2) = write, `x` (1) = execute
- Three groups: owner / group / others
- `chmod 755 file` = owner rwx, group r-x, others r-x
- `chown user:group file` = change ownership
- Directories: `x` means "can traverse," `r` means "can list contents"
- Special: SUID (4000), SGID (2000), sticky bit (1000)

### Mid-Level

#### How would you troubleshoot a server that's running slowly?

**Answer:** Systematic approach:
1. **CPU:** `top` / `htop` — check load average, identify high-CPU processes
2. **Memory:** `free -h`, `vmstat` — check for swapping (swap usage = bad)
3. **Disk I/O:** `iostat`, `iotop` — check for I/O wait (`%iowait` in top)
4. **Network:** `ss -tuln`, `netstat`, `iftop` — check connections, bandwidth
5. **Processes:** `ps aux --sort=-%mem`, check for zombie processes
6. **Logs:** `dmesg`, `/var/log/syslog` — check for OOM killer, disk errors

**What interviewers look for:** A structured methodology, not random guessing.

#### Explain TCP vs UDP. When would you choose each?

**Answer:**

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | Connection-oriented (3-way handshake) | Connectionless |
| Reliability | Guaranteed delivery, ordering | No guarantees |
| Speed | Slower (overhead) | Faster |
| Use cases | HTTP, SSH, database connections | DNS, video streaming, gaming, metrics |

**Follow-up:** How does TCP handle congestion? (Slow start, congestion avoidance, fast retransmit)

#### What happens when you type `curl https://example.com`?

**Answer:**
1. DNS resolution → IP address
2. TCP 3-way handshake (SYN → SYN-ACK → ACK)
3. TLS handshake (ClientHello → ServerHello → certificate exchange → key exchange)
4. HTTP GET request sent over encrypted connection
5. Server processes request, returns HTTP response
6. Response body displayed, connection may be kept alive (HTTP/2)

**What interviewers look for:** Depth at each layer — can you explain TLS? What if DNS fails? What if the cert is expired?

### Senior

#### How would you design a network for a multi-tier application?

**Answer:**
- **Public subnet:** Load balancers, bastion hosts (if needed)
- **Private subnet (app tier):** Application servers, no direct internet access
- **Private subnet (data tier):** Databases, caches — most restricted
- **NAT Gateway:** For private subnet internet access (outbound only)
- **Security groups:** Least privilege per tier (app → DB on port 5432 only)
- **NACLs:** Subnet-level stateless rules as additional layer
- **VPC Flow Logs:** For auditing and troubleshooting

**Follow-up:** How would you handle multi-AZ? Multi-region?

---

## Git & Version Control

### Junior

#### What's the difference between `git merge` and `git rebase`?

**Answer:**
- **Merge:** Creates a merge commit, preserves branch history. Non-destructive.
- **Rebase:** Replays commits on top of another branch. Creates linear history. Rewrites commit hashes.
- **Rule of thumb:** Never rebase public/shared branches. Rebase local feature branches before merging.

#### How do you undo the last commit?

**Answer:**
- `git reset --soft HEAD~1` — undo commit, keep changes staged
- `git reset --mixed HEAD~1` — undo commit, keep changes unstaged (default)
- `git reset --hard HEAD~1` — undo commit AND discard changes (⚠️ destructive)
- `git revert HEAD` — create a new commit that undoes the last one (safe for shared branches)

### Mid-Level

#### Explain your team's Git branching strategy

**Answer:** (Common strategies)
- **GitHub Flow:** `main` + feature branches. Simple, good for continuous deployment.
- **GitFlow:** `main` + `develop` + `feature/` + `release/` + `hotfix/`. More complex, good for versioned releases.
- **Trunk-based:** Everyone commits to `main` with short-lived branches (< 1 day). Requires feature flags and strong CI.

**What interviewers look for:** Understanding trade-offs, not just naming a strategy.

---

## Docker & Containers

### Junior

#### What's the difference between a Docker image and a container?

**Answer:**
- **Image:** Read-only template with application code, dependencies, and OS layers. Built from a Dockerfile.
- **Container:** A running instance of an image. Has its own writable layer, network, and process space.
- Analogy: Image = class, Container = object instance.

#### What's a multi-stage Docker build and why use it?

**Answer:** A Dockerfile with multiple `FROM` statements. Each stage can copy artifacts from previous stages. Result: smaller final images because build tools aren't included.

```dockerfile
# Build stage
FROM node:20 AS builder
WORKDIR /app
COPY . .
RUN npm ci && npm run build

# Production stage
FROM node:20-slim
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/index.js"]
```

**Impact:** Image size drops from 1GB+ to 100-200MB.

### Mid-Level

#### How do you debug a container that keeps crashing?

**Answer:**
1. `docker logs <container>` — check application logs
2. `docker inspect <container>` — check exit code, state, config
3. Override entrypoint: `docker run -it --entrypoint /bin/sh <image>` — get a shell
4. `docker events` — watch real-time container lifecycle events
5. Check resource limits: OOMKilled? CPU throttled?
6. `docker stats` — live resource usage

#### Explain Docker networking modes

**Answer:**

| Mode | Description | Use Case |
|------|-------------|----------|
| `bridge` (default) | Private network, NAT to host | Most containers |
| `host` | Share host network stack | Performance-critical, no isolation |
| `none` | No networking | Security-sensitive workloads |
| `overlay` | Multi-host networking | Docker Swarm / multi-node |
| `macvlan` | Direct physical network access | Legacy apps needing specific IPs |

### Senior

#### How would you optimize Docker image build times in CI/CD?

**Answer:**
- Use BuildKit (`DOCKER_BUILDKIT=1`) — parallel stage execution
- Order Dockerfile layers: dependencies first, code last (cache optimization)
- Use `.dockerignore` to exclude unnecessary files
- Pin base image digests for reproducibility
- Use registry cache: `--cache-from` / `--cache-to`
- For monorepos: use `COPY package*.json` before `COPY . .`

---

## Kubernetes

### Junior

#### What is a Pod? Why not just run containers directly?

**Answer:** A Pod is the smallest deployable unit in K8s — one or more containers that share network and storage. Reasons for Pods vs raw containers:
- Containers in a Pod share `localhost` networking
- Sidecar pattern: main app + log shipper + proxy in one Pod
- K8s schedules Pods (not containers) to nodes

#### What's the difference between a Deployment and a StatefulSet?

**Answer:**

| Feature | Deployment | StatefulSet |
|---------|-----------|-------------|
| Pod naming | Random (app-7d8f9) | Ordered (app-0, app-1) |
| Scaling | Any order | Sequential (0 → 1 → 2) |
| Storage | Shared or none | Per-pod PVCs |
| Use case | Stateless apps (web servers) | Stateful apps (databases, Kafka) |

### Mid-Level

#### A pod is stuck in "Pending" — how do you troubleshoot?

**Answer:**
1. `kubectl describe pod <name>` — check Events section
2. Common causes:
   - **Insufficient resources:** Node doesn't have enough CPU/memory → check `kubectl describe node`
   - **Unschedulable:** Node has taints, Pod has no matching tolerations
   - **PVC pending:** Storage class can't provision volume
   - **Image pull error:** Wrong image name, missing pull secret
   - **Affinity rules:** Pod's node affinity doesn't match any node
3. `kubectl get events --sort-by='.lastTimestamp'` for cluster-wide issues

#### Explain Kubernetes networking model

**Answer:** Three levels:
1. **Pod-to-Pod:** Every pod gets a unique IP. Pods communicate directly (no NAT). CNI plugin handles this (Calico, Cilium).
2. **Service-to-Pod:** Services provide stable IPs/DNS. `ClusterIP` for internal, `NodePort`/`LoadBalancer` for external.
3. **External-to-Service:** Ingress controllers route HTTP traffic. Load balancers expose non-HTTP.

### Senior

#### How would you implement zero-downtime deployments?

**Answer:**
- **Rolling update strategy:** `maxUnavailable: 0`, `maxSurge: 25%`
- **Readiness probes:** Don't route traffic until app is ready
- **PodDisruptionBudgets:** Prevent too many pods going down simultaneously
- **Pre-stop hooks:** Graceful shutdown (drain connections before terminating)
- **Connection draining:** Set `terminationGracePeriodSeconds` appropriately
- **Database migrations:** Run migrations as a pre-deployment Job, not at startup

---

## CI/CD

### Junior

#### What's the difference between CI and CD?

**Answer:**
- **CI (Continuous Integration):** Merge code frequently, run automated tests on every push. Goal: catch bugs early.
- **CD (Continuous Delivery):** Auto-deploy to staging after CI passes. Production deploy requires manual approval.
- **CD (Continuous Deployment):** Auto-deploy to production after all checks pass. No manual gates.

### Mid-Level

#### Design a CI/CD pipeline for a microservices application

**Answer:**
```
Push → Lint → Unit Tests → Build Docker Image → Security Scan →
  → Deploy to Staging → Integration Tests → Manual Approval →
  → Deploy to Production (canary 10%) → Monitor 15min →
  → Full rollout (or rollback)
```

Key considerations:
- Per-service pipelines (don't rebuild everything on every change)
- Cache dependencies between runs
- Pin action/tool versions
- Secrets injected from vault, not stored in repo
- Deployment artifacts are immutable Docker images tagged with commit SHA

#### How do you handle secrets in CI/CD pipelines?

**Answer:**
- **Never** commit secrets to Git (use `.gitignore`, pre-commit hooks)
- Use pipeline secret variables (GitHub Secrets, GitLab CI Variables)
- For runtime: inject from Vault/Secrets Manager at deploy time
- Rotate secrets automatically
- Audit secret access in CI logs (ensure they're masked)

### Senior

#### How would you implement canary deployments?

**Answer:**
1. Deploy new version alongside old version
2. Route small percentage of traffic (5-10%) to new version
3. Monitor error rates, latency, and business metrics
4. Gradually increase traffic (25% → 50% → 100%) if healthy
5. Auto-rollback if error rate exceeds threshold

**Tools:** Argo Rollouts, Flagger, Istio weighted routing, AWS ALB weighted target groups.

---

## Infrastructure as Code

### Junior

#### What is Infrastructure as Code and why does it matter?

**Answer:** IaC manages infrastructure through code files instead of manual processes. Benefits:
- **Reproducibility:** Same code = same infrastructure every time
- **Version control:** Track changes, review in PRs, rollback
- **Automation:** No manual clicks in cloud consoles
- **Documentation:** Code IS the documentation of your infrastructure

#### What's the difference between Terraform and Ansible?

**Answer:**

| Feature | Terraform | Ansible |
|---------|-----------|---------|
| Approach | Declarative ("desired state") | Procedural (tasks in order) |
| Primary use | Infrastructure provisioning | Configuration management |
| State | Maintains state file | Stateless |
| Agent | Agentless (API calls) | Agentless (SSH) |
| Best for | Creating cloud resources | Configuring servers, deploying apps |

### Mid-Level

#### How do you manage Terraform state in a team?

**Answer:**
- Remote backend (S3 + DynamoDB for locking)
- State locking prevents concurrent modifications
- Encrypt state at rest (contains secrets)
- Separate state per environment (dev/staging/prod)
- Never edit state manually — use `terraform state mv/rm`
- Consider Terragrunt for managing multiple states

#### How do you handle Terraform drift?

**Answer:**
- Run `terraform plan` on a schedule to detect drift
- Investigate: was it a manual change, an auto-scaling event, or another tool?
- Fix: either update Terraform code to match reality, or `terraform apply` to enforce desired state
- Prevention: restrict console access, use SCPs, implement GitOps

### Senior

#### How would you structure Terraform for a large organization?

**Answer:**
- **Layered approach:** Network → Security → Compute → Application
- **Separate state per layer** (blast radius limitation)
- **Modules for reusable components** (VPC module, EKS module)
- **Terragrunt** for DRY configuration across environments
- **Policy as Code** (OPA/Sentinel) to enforce standards
- **Module registry** (private) for approved patterns
- **CI/CD pipeline:** Plan on PR → review → apply on merge

---

## Cloud Platforms

### Junior

#### What are the main AWS compute options?

**Answer:**

| Service | When to Use |
|---------|-------------|
| EC2 | Full control, persistent workloads |
| ECS/Fargate | Containerized apps, managed orchestration |
| EKS | Kubernetes workloads, multi-cloud portability |
| Lambda | Event-driven, short-running functions |
| App Runner | Simple container/code deployment (PaaS-like) |

### Mid-Level

#### How do you choose between regions and AZs?

**Answer:**
- **Region:** Latency to users, compliance (data residency), service availability, cost
- **Multi-AZ:** High availability within a region (no extra charge for compute, but cross-AZ data transfer costs $0.01/GB)
- **Multi-Region:** Disaster recovery, global users. Adds significant complexity and cost.
- **Rule:** Always multi-AZ. Multi-region only when business requires it.

---

## Monitoring & Observability

### Junior

#### What are the three pillars of observability?

**Answer:**
1. **Metrics:** Numerical measurements over time (CPU, request count, latency). Tools: Prometheus, CloudWatch.
2. **Logs:** Discrete events with context. Tools: Loki, ELK, CloudWatch Logs.
3. **Traces:** Request path through distributed services. Tools: Jaeger, Tempo, X-Ray.

All three together let you go from "something is wrong" to "here's exactly what failed."

### Mid-Level

#### What's the difference between monitoring and observability?

**Answer:**
- **Monitoring:** Predefined dashboards and alerts for known failure modes. "Tell me when CPU > 90%."
- **Observability:** Ability to ask arbitrary questions about system behavior. "Why are checkout requests slow for users in EU?"
- Monitoring catches known-unknowns. Observability helps with unknown-unknowns.

#### What metrics would you monitor for a web application?

**Answer:** The **RED method** for services:
- **R**ate: Requests per second
- **E**rrors: Error rate (5xx / total)
- **D**uration: Latency (P50, P95, P99)

The **USE method** for infrastructure:
- **U**tilization: % of resource capacity used
- **S**aturation: Queue depth, waiting work
- **E**rrors: Hardware/software errors

**Golden signals:** Latency, traffic, errors, saturation.

### Senior

#### How would you design an alerting strategy that doesn't cause alert fatigue?

**Answer:**
- **Page (wake someone up):** Only for customer-facing impact. Service down, error rate > threshold, data loss risk.
- **Ticket (next business day):** Degraded performance, disk 80% full, cert expiring in 14 days.
- **Log (informational):** Everything else.
- Use SLO-based alerting: alert when error budget is being consumed too fast
- Deduplicate: one alert per incident, not one per symptom
- Every alert must have a runbook link

---

## Security

### Junior

#### What is the principle of least privilege?

**Answer:** Grant only the minimum permissions needed to perform a task. Examples:
- CI/CD role: can deploy to ECS, cannot modify IAM policies
- Application: can read from S3 bucket, cannot list all buckets
- Developer: can view production logs, cannot SSH to production servers

### Mid-Level

#### How do you secure a CI/CD pipeline?

**Answer:**
- **Secrets management:** No hardcoded credentials. Use Vault/Secrets Manager.
- **Image scanning:** Scan Docker images for CVEs (Trivy, Snyk)
- **Dependency scanning:** Detect vulnerable packages (Dependabot, Renovate)
- **SAST:** Static analysis for code security issues
- **Signed artifacts:** Sign Docker images and Helm charts
- **Least privilege:** CI service account has minimal permissions
- **Audit trail:** Log who deployed what, when, with what approval

#### How do you manage secrets in Kubernetes?

**Answer:**
- K8s Secrets are base64-encoded, NOT encrypted by default
- Enable etcd encryption at rest
- Use External Secrets Operator to sync from Vault/AWS Secrets Manager
- Restrict RBAC `get/list` on secrets
- Never log secret values
- Consider Sealed Secrets for GitOps workflows (encrypted in Git, decrypted in cluster)

---

## System Design for DevOps

### Senior

#### Design the infrastructure for a high-traffic e-commerce site (Black Friday scale)

**Answer:**
- **CDN:** CloudFront for static assets (images, CSS, JS)
- **Load Balancing:** ALB with auto-scaling target groups
- **Compute:** EKS with Karpenter (auto-scaling nodes) + HPA (auto-scaling pods)
- **Database:** Aurora PostgreSQL (Multi-AZ, read replicas for catalog reads)
- **Cache:** ElastiCache Redis (session store, product catalog cache)
- **Queue:** SQS for order processing (decouple checkout from fulfillment)
- **Monitoring:** Prometheus + Grafana, PagerDuty alerts
- **Pre-scaling:** Scale up 2x before expected peak, not reactive-only

**Follow-up:** How do you load test? How do you handle a database failure during peak?

### Principal

#### How would you migrate from monolith to microservices?

**Answer:** The Strangler Fig pattern:
1. **Don't rewrite everything** — extract services incrementally
2. Put an API gateway in front of the monolith
3. Extract the highest-value bounded context first
4. Route traffic: new service for new features, monolith for legacy
5. Extract next service, repeat
6. Eventually, the monolith shrinks to nothing

**Key principles:**
- Shared database is temporary — each service owns its data eventually
- Event-driven communication between services (avoid synchronous coupling)
- Feature flags to toggle between monolith and service paths
- This takes 1-3 years for a large monolith — set expectations

---

## Behavioral & Scenario Questions

### How did you handle a major production incident?

**Framework (STAR):**
- **Situation:** Production API latency spiked 10x during peak hours
- **Task:** Identify root cause and restore service within SLA
- **Action:** Used observability stack to trace the issue to database connection pool exhaustion. Increased pool size as immediate fix, then implemented connection pooling proxy (PgBouncer) as permanent fix.
- **Result:** Service restored in 20 minutes. Implemented auto-scaling for connection pools and added alerting on pool utilization.

### A developer wants to deploy on Friday at 5pm. What do you do?

**Good answer:** "I'd ask what's driving the urgency. If it's a critical hotfix, we deploy with extra monitoring and rollback ready. If it's a feature, I'd suggest Monday morning when the full team is available to monitor. Our deployment policy should make this decision automatic, not personal."

### Your team disagrees on Kubernetes vs simpler container orchestration. How do you decide?

**Good answer:** "I'd focus on objective criteria: team size, number of services, scaling requirements, and operational maturity. I'd prototype both approaches with a real workload and compare operational overhead, not just features. The decision should be data-driven, not opinion-driven."

---

## Related Repos

| Repo | Description |
|------|-------------|
| [kubernetes-interview-questions](https://github.com/atryx/kubernetes-interview-questions) | Deep-dive K8s interview prep |
| [system-design-interview-prep](https://github.com/atryx/system-design-interview-prep) | System design questions and frameworks |
| [cloud-architect-interview-questions](https://github.com/atryx/cloud-architect-interview-questions) | Cloud architecture interview prep |
| [devops-learning-path](https://github.com/atryx/devops-learning-path) | Full DevOps roadmap |
| [docker-cheatsheet](https://github.com/atryx/docker-cheatsheet) | Docker commands quick reference |
| [terraform-gotchas](https://github.com/atryx/terraform-gotchas) | Terraform pitfalls to know before interviews |
| [what-they-dont-tell-you-about-kubernetes](https://github.com/atryx/what-they-dont-tell-you-about-kubernetes) | K8s production gotchas |

---

## Contributing

Got a real interview question? [See CONTRIBUTING.md](CONTRIBUTING.md) to add it.

---

## License

MIT — Share freely, attribute kindly.

⭐ **If this helped you land a DevOps role, star this repo.**
