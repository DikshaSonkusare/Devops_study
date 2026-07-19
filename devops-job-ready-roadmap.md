# DevOps Job-Ready Roadmap — PeopleSoft Admin → DevOps Engineer

**Starting point:** PSAdmin engineer with strong infra fundamentals — server maintenance, SSL cert management, patching, DR activity, refresh activity, production ticket handling. Already has exposure to YAML CI/CD pipelines at current company.

**Primary goal:** Become job-ready as a DevOps Engineer.
**Side project:** RAG-based chatbot (kept as a personal project for AI exposure, not the main focus).

**Guiding rule:** One topic at a time. Finish it enough to be useful, then move on. For each resource below, read only the "Read only" section — the "Skip" list exists so you don't accidentally wander into unnecessary depth.

---

## Phase 0 — Use what you already have (Week 1)

- Open your company's existing YAML pipeline files. Read through stages → jobs → steps.
- Ask your DevOps/Release team if you can shadow a deployment or sit in on how they manage the pipeline.
- Identify whether your company uses **Azure DevOps** or **GitHub Actions** — this decides your cloud path below.

**Goal:** Explain, in your own words, what your company's pipeline does at each stage.

---

## Phase 1 — Git (Week 2)

**Read only:**
- GitHub's Get Started quickstart — create a repo, clone, commit, push, pull
- `git branch`, `git checkout -b`, `git merge`, resolving one basic conflict

**Skip:** rebasing strategies, git internals/plumbing commands, hooks, submodules.

**URLs:**
- https://docs.github.com/en/get-started
- https://git-scm.com/doc (reference only, not a read-through)

**Practice:** clone a repo, make a branch, commit, open a PR (solo, on a personal repo).

**Goal:** Comfortable with Git as a daily tool.

---

## Phase 2 — Docker (Weeks 3–4)

**Read only:**
- The official "Get Started" walkthrough (build an image, run a container, docker-compose basics)
- Dockerfile basics: `FROM`, `RUN`, `COPY`, `CMD`, `EXPOSE` — nothing more

**Skip:** the 90+ language-specific guides, Docker Hardened Images, Testcontainers, Docker AI tools, Docker-in-Docker.

**URLs:**
- https://docs.docker.com/get-started/
- https://github.com/docker/getting-started

**Hands-on exercise:** Containerize a simple Python script (reusable later for the RAG chatbot).

**Goal:** Can explain and demonstrate packaging an app into a container from scratch.

---

## Phase 3 — One Cloud Platform, Basics Only (Weeks 5–7)

Pick based on your company's tooling: **Azure** if they use Azure DevOps, otherwise default to **AWS**.

**Read only:**
- Just the "Fundamentals" learning path — but only the modules on compute, storage, networking basics, and IAM
- How to create a VM and a storage account/bucket, hands-on

**Skip:** AI/ML services, IoT, hybrid cloud, governance/compliance modules, cost-management deep dives.

**URLs:**
- Azure account: https://azure.microsoft.com/en-us/free
- Azure Fundamentals path: https://learn.microsoft.com/en-us/training/paths/az-900-describe-cloud-concepts/
- AWS free tier: https://aws.amazon.com/free/
- AWS Cloud Practitioner Essentials: https://aws.amazon.com/training/digital/aws-cloud-practitioner-essentials/

**Goal:** Comfortable spinning up and tearing down basic cloud resources manually.

---

## Phase 4 — CI/CD End-to-End Understanding (Weeks 8–9)

**Read only:**
- The pipeline structure and syntax pages (triggers, stages, jobs, steps) for whichever tool your company uses
- Skip the reference/API sections — just enough to write and read a basic pipeline file

**Skip:** advanced deployment strategies (canary, blue-green), self-hosted agents/runners setup, marketplace extensions.

**URLs:**
- Azure Pipelines: https://learn.microsoft.com/en-us/azure/devops/pipelines/
- GitHub Actions: https://docs.github.com/en/actions

**Practice:** Go back to your company's pipeline with fresh eyes; build a simple pipeline yourself (personal repo) that builds and deploys your Dockerized script from Phase 2.

**Goal:** Can build a basic CI/CD pipeline from scratch, not just read one.

---

## Phase 5 — Kubernetes Basics (Weeks 10–12)

**Read only:**
- The official "Kubernetes Basics" interactive tutorial — all 6 modules, nothing beyond it
- Minikube's "start" page, just for install steps

**Skip:** StatefulSets, Cassandra/ZooKeeper examples, sidecar containers, anything under "Concepts" beyond Pods/Deployments/Services.

**URLs:**
- https://kubernetes.io/docs/tutorials/kubernetes-basics/
- https://minikube.sigs.k8s.io/docs/start/

**Practice:** Deploy your Dockerized script from Phase 2 into a local Kubernetes cluster.

**Goal:** Understand the problem Kubernetes solves and can deploy something simple into it.

---

## Phase 6 — Infrastructure as Code: Terraform (Weeks 13–14)

**Read only:**
- The "Get Started" track for whichever cloud you picked in Phase 3 — install, write config, `init`/`plan`/`apply`/`destroy` (5–6 short pages)

**Skip:** Vault, HCP Terraform collaboration features, modules, remote backends, the Associate cert prep guide (for now).

**URL:**
- https://developer.hashicorp.com/terraform/tutorials (choose AWS or Azure track to match Phase 3)

**Goal:** Can provision one piece of infrastructure via code instead of the console.

---

## Phase 7 — Monitoring & Observability Basics (Weeks 15–16)

**Read only:**
- Prometheus "Overview" + "Getting Started" — enough to scrape one metric
- One Grafana tutorial: connect Prometheus as a data source, build one dashboard panel

**Skip:** alerting rules, federation, long-term storage.

**URLs:**
- https://prometheus.io/docs/introduction/overview/
- https://grafana.com/tutorials/

**Practice:** Set up basic monitoring for the app you've been building through Phases 2–6.

**Goal:** Can explain and demonstrate basic monitoring/alerting for a deployed app.

---

## Phase 8 — Portfolio + Resume + Applying (Weeks 17–20)

- Consolidate everything into one clear portfolio project: your Dockerized app, deployed via CI/CD, running on Kubernetes, provisioned with Terraform, with basic monitoring
- Document it on GitHub with a clear README
- Update resume to reframe existing infra background (DR, patching, SSL, production support) as directly transferable
- Start applying — and in parallel, check internally at your company for a Platform/DevOps team open to a transfer

---

## Beyond Technical Skills — the other ~40% of "job ready"

The phases above build technical competence. On their own, they are **not sufficient** to get hired. These four run in parallel, not after:

**1. Interview-specific prep**
Knowing Docker and answering "walk me through debugging a crashing container" under pressure are different skills. Practice scenario-based DevOps interview questions, not just definitions. Rehearse answers out loud.

**2. Resume + story-telling**
Translate "SSL cert renewals and DR activity in PeopleSoft" into language a DevOps hiring manager recognizes as transferable. This is a deliberate rewriting exercise — do it once your Phase 2–3 skills are solid, refine it as you progress.

**3. The internal-transfer conversation**
Talk to your company's DevOps/Platform team now, informally — don't wait until "fully ready." Often faster than external applications.

**4. Applying consistently, handling rejection without stalling**
High market demand doesn't mean instant offers. Expect applications and silence/rejections before something lands — normal, not a sign you're not ready.

**5. Your "why the switch" answer**
Have a clean, confident 30-second answer ready for "why are you moving from PeopleSoft to DevOps" — don't improvise it in the interview.

---

## Job Search — where to look (start profile now, apply from Phase 8)

- https://www.linkedin.com/jobs/ — search "DevOps Engineer" + your city; update your profile now, not just once you finish learning
- https://www.naukri.com — India-focused, large DevOps listing volume
- https://www.instahyre.com — India tech-focused, good for product/startup roles
- https://cutshort.io — India tech-focused, skill-matched roles

---

## Ongoing side track (flexible pace, no fixed deadline)

**RAG Chatbot (AI side project)**
- Install Ollama (free, local) → run a small model → confirm it responds — https://ollama.com
- Python basics in parallel with the phases above (little and often)
- Build the chatbot once Docker (Phase 2) is comfortable — reference: https://python.langchain.com/docs/tutorials/

---

## Certifications (only after hands-on skills, not before)

Once through Phase 5 or 6:
1. Cloud fundamentals cert (AWS Cloud Practitioner or Azure Fundamentals)
2. Cloud associate-level cert (AWS Solutions Architect Associate or Azure Administrator Associate)
3. CKA (Certified Kubernetes Administrator) — once Kubernetes basics are solid

Certifications are a resume booster, not a starting point. Skills and a working project matter more to most interviewers.

---

## Notes

- ~20-week technical plan assuming steady part-time effort (roughly 1–1.5 hrs/day on weekdays). Adjust pace, not scope.
- The "Beyond Technical Skills" section runs alongside the phases, not after them — start the internal-transfer conversation and LinkedIn profile update from Week 1.
- Revisit and adjust as you learn what your target companies actually ask for in job postings.
