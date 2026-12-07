# Ahmad Faiz

Final-year Information Technology student in Malaysia, building a foundation in cloud infrastructure and DevOps. I'm seeking an internship where I can learn from experienced engineers and contribute to real systems.

## Focus areas

- **Cloud platforms:** AWS and Azure services (S3, IAM, VPC, EC2, Blob Storage), practised on local emulators
- **Infrastructure as code:** Terraform and CloudFormation
- **Containers and orchestration:** Docker, Kubernetes, Helm
- **CI/CD and security:** GitHub Actions with automated testing and security scanning
- **Reliability:** backup, recovery and documentation

## Approach

I learn by building. My projects run on free tooling and local emulators, which lets me practise infrastructure design, automation and recovery planning. I document decisions and limitations as I go.

## Selected work

- [mock-aws-terraform-infra](https://github.com/Faiz2468/mock-aws-terraform-infra): Terraform modules for a mock AWS environment, with `terraform test` suites and CI that runs formatting, validation, tests, linting and security scans (tfsec and Checkov policy-as-code) on every pull request, with every accepted risk documented in the code, plus a documented recovery drill
- [loki-grafana-logging](https://github.com/Faiz2468/loki-grafana-logging): a local logging and monitoring stack on Docker Compose, with Grafana Alloy collecting container logs into Loki, a Grafana dashboard and alert rule provisioned from code, and a GitHub Actions pipeline that builds, Trivy-scans and publishes the app image to GHCR
- [k8s-demo-api](https://github.com/Faiz2468/k8s-demo-api): a containerised API deployed to Kubernetes with Helm, with image scanning and a smoke test in CI
- [azure-azurite-demo](https://github.com/Faiz2468/azure-azurite-demo): a basic Azure Blob Storage workflow run against a local emulator

## Contact

- Email: [a.faiz0719@gmail.com](mailto:a.faiz0719@gmail.com)
- LinkedIn: [Ahmad Faiz](https://www.linkedin.com/in/ahmad-faiz-a10390292/)
