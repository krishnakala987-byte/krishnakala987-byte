### DevOps and Cloud Engineer

I build and run cloud infrastructure on AWS, mostly with Kubernetes, Terraform, and GitOps. I learn by building things end to end and keeping them here, so most of these repositories are working systems rather than notes: CI/CD pipelines, Helm-packaged services on EKS, Prometheus and Grafana monitoring, and clusters provisioned with Terraform.

Based in Greater Noida, India. I am looking for DevOps, Cloud, or SRE roles right now and can start immediately.

Email: krishnakala987@gmail.com  
LinkedIn: [krishnakala-devops](https://linkedin.com/in/krishnakala-devops)

**Tools I reach for**

Kubernetes, Docker, Helm, ArgoCD  
AWS (EKS, EC2, VPC, IAM, S3, RDS, Lambda, CloudWatch)  
Terraform, GitHub Actions, Jenkins  
Prometheus, Grafana, Loki  
Python, Go, Bash, Linux

**A few projects worth a look**

[KubeIntel-AI-Platform](https://github.com/krishnakala987-byte/KubeIntel-AI-Platform)  
An AI-assisted Kubernetes operations platform running on EKS. It reads live cluster state and logs to triage incidents, detect anomalies across common failure signatures (CrashLoopBackOff, OOMKilled, ImagePullBackOff, probe and RBAC errors), and score deployment health. Hardened with OIDC/IRSA IAM and shipped through a pytest-gated CI/CD pipeline.

[go-web-app](https://github.com/krishnakala987-byte/go-web-app)  
A Go service taken all the way to production on a 2-node EKS cluster. Multi-stage Docker builds (about 60% smaller), a Helm chart, GitHub Actions for CI, and ArgoCD syncing manifests with health checks and Git-revert rollback. I worked through real failures here: pending pods, CrashLoopBackOff from Helm ownership conflicts, and stale-image issues.

[terraform-eks-production](https://github.com/krishnakala987-byte/terraform-eks-production)  
A production-style EKS cluster built entirely in Terraform, with a custom VPC (public and private subnets, security groups, NACLs) and managed auto-scaling node groups.

[AstraOps](https://github.com/krishnakala987-byte/AstraOps)  
A small microservices stack (API gateway, auth, and an ops service with Postgres and Redis) on Docker and Kubernetes, with JWT auth, Prometheus and Grafana dashboards, and GitHub Actions handling the builds.

**Education and certifications**

I studied Computer Science and Engineering at DIT University, Dehradun (2019 to 2022, three years of the four-year program). I have worked through the AWS Cloud Practitioner Essentials course on Skill Builder, and I am currently preparing for the AWS Solutions Architect Associate (SAA-C03) exam.
