# Ahmad Faiz

Final-year Bachelor of Internet of Things (IoT) student in Malaysia, building hands-on cloud infrastructure experience toward AWS, Azure and DevOps roles. I'm seeking an internship where I can learn from experienced engineers and contribute to real systems.

## Focus areas

- **Cloud platforms:** AWS and Azure services (VPC, EC2, ALB, Auto Scaling, RDS, S3, IAM, Blob Storage), practised on local emulators
- **Infrastructure as code:** Terraform and CloudFormation, with automated tests and policy checks
- **Containers and orchestration:** Docker, Kubernetes, Helm
- **CI/CD and security:** GitHub Actions with automated testing, security scanning (Trivy, tfsec, Checkov) and signed images
- **Configuration and automation:** Ansible, Python (boto3), Linux
- **Reliability:** backup, recovery and documentation

## Approach

I learn by building. My projects run on free tooling and local emulators, which lets me practise infrastructure design, automation and recovery planning. I document decisions and limitations as I go.

## Selected work

- [aws-three-tier-terraform](https://github.com/Faiz2468/aws-three-tier-terraform): a multi-AZ three-tier AWS stack (VPC with public, app and database subnets, NAT, ALB, Auto Scaling group, encrypted multi-AZ PostgreSQL RDS) as four reusable Terraform modules, with `terraform test` suites and OPA/Conftest policy checks in CI, run on a local AWS emulator, with design limits documented
- [mock-aws-terraform-infra](https://github.com/Faiz2468/mock-aws-terraform-infra): Terraform modules for a mock AWS environment, with `terraform test` suites and CI that runs formatting, validation, tests, linting and security scans (tfsec and Checkov policy-as-code) on every pull request, with every accepted risk documented in the code, plus a documented recovery drill
- [k8s-demo-api](https://github.com/Faiz2468/k8s-demo-api): a containerised API deployed to Kubernetes with Helm, with image scanning and a smoke test in CI, monitored with Prometheus and Grafana

More projects (container supply-chain security, logging and alerting, serverless on Cloudflare, Azure) are pinned below.

## Contact

- Email: [a.faiz0719@gmail.com](mailto:a.faiz0719@gmail.com)
- LinkedIn: [Ahmad Faiz](https://www.linkedin.com/in/ahmad-faiz-a10390292/)
