### DevOps and Cloud Engineer

I build and run cloud infrastructure across AWS and Azure, mostly with Kubernetes, Terraform, and GitOps. I learn by building things end to end and keeping them here, so most of these repositories are working systems rather than notes. I also break them on purpose, because a recovery path you have never tested is a guess.

Based in Greater Noida, India. I am looking for DevOps, Cloud, SRE, or Platform roles right now and can start immediately.

Email: krishnakala987@gmail.com  
LinkedIn: [krishnakala-devops](https://linkedin.com/in/krishnakala-devops)

**Tools I reach for**

Kubernetes, Docker, Helm, ArgoCD  
AWS (EKS, EC2, VPC, IAM, S3, RDS, ECR, ECS Fargate, ALB, Route 53)  
Azure (AKS, Entra workload identity federation)  
Terraform, GitHub Actions with OIDC, GHCR, Trivy  
Prometheus, Grafana, Grafana Cloud  
Python, Go, Bash, Node.js, Linux

**Projects worth a look**

[multi-cloud-gitops-platform](https://github.com/krishnakala987-byte/multi-cloud-gitops-platform)

One Git repository driving two managed Kubernetes clusters, AWS EKS and Azure AKS, through a single ArgoCD hub. ApplicationSet cluster generators mean a new cloud joins the fleet by registration rather than by writing new manifests. CI authenticates to both clouds with nothing stored: OIDC roles on AWS, federated credentials on Azure. Both clusters remote-write to one Grafana Cloud instance labelled by cloud, cluster, and region, so you watch them side by side instead of flipping between dashboards. I tested failover by scaling one cloud to zero and watching Route 53 health checks pull it out of DNS in about a minute.

Ten things broke while I built it, including a GitHub OIDC subject format change that killed Azure login and an account-level AWS restriction on load balancers that took a support case rather than a config change. Every one is written up with root cause and prevention in [docs/INCIDENTS.md](https://github.com/krishnakala987-byte/multi-cloud-gitops-platform/blob/main/docs/INCIDENTS.md). If you only read one file here, read that one.

[KubeIntel-AI-Platform](https://github.com/krishnakala987-byte/KubeIntel-AI-Platform)

An AI-assisted Kubernetes operations platform running on EKS. It reads live cluster state and logs to triage incidents, detect anomalies across common failure signatures (CrashLoopBackOff, OOMKilled, ImagePullBackOff, probe and RBAC errors), score deployment health, and generate a runbook you can actually follow. Flask API, Streamlit UI, LLaMA 3.3 70B through Groq. Hardened with OIDC/IRSA so there are no long-lived AWS keys, and shipped through a pytest-gated pipeline whose deploy stage notices when the cluster is torn down and exits clean instead of failing red.

[django-production-deploy-lab](https://github.com/krishnakala987-byte/django-production-deploy-lab)

A Django stack run like production on a single EC2 box: Gunicorn with Uvicorn workers behind NGINX on a unix socket, managed by systemd as a non-root user. I broke it on purpose to learn how it heals: kill -9 drills, a Redis outage, a 95% disk fill, and 502 socket faults, each root-caused from journalctl and NGINX logs. Along the way I cut a 200,000-row full-table scan to an indexed lookup (verified with EXPLAIN) and proved the nightly backups actually restore.

[terraform-ecs-rds-platform](https://github.com/krishnakala987-byte/terraform-ecs-rds-platform)

Modular Terraform for ECS Fargate behind an ALB with private RDS PostgreSQL, separated into dev and prod environments without duplicating code. GitHub Actions runs fmt, validate, and plan on every push. Includes the database side too: schema, seed data, query optimization, and backup and restore automation, with Docker Compose for reproducible local work. Started life as a company take-home assessment and grew from there.

[go-web-app](https://github.com/krishnakala987-byte/go-web-app)

A Go service taken all the way to production on a 2-node EKS cluster. Multi-stage Docker builds (about 60% smaller), a Helm chart, GitHub Actions for CI, and ArgoCD syncing manifests with health checks and Git-revert rollback. I worked through real failures here: pending pods from nodegroup scaling limits, CrashLoopBackOff from Helm ownership conflicts, and stale images fixed with versioned tags.

[AstraOps](https://github.com/krishnakala987-byte/AstraOps)

A small microservices stack in Node.js (API gateway, auth, and an ops service with Postgres and Redis) on Docker and Kubernetes, with JWT auth between services, versioned Prometheus scrape config, Grafana dashboards for request rate and error rate, and GitHub Actions handling the builds.

**Education and certifications**

I studied Computer Science and Engineering at DIT University, Dehradun, from 2019 to 2022, completing three years of the four-year program. I have worked through the AWS Cloud Practitioner Essentials course on Skill Builder, which is a course rather than the certification, and I am currently preparing for the AWS Solutions Architect Associate (SAA-C03) exam.
