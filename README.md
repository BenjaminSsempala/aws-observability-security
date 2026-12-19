# AWS Observability and Security

A containerized Node.js app deployed to EC2 by a Jenkins pipeline, with Prometheus and Grafana for metrics and alerting, CloudWatch Logs for container output, and CloudTrail and GuardDuty for security monitoring. Terraform provisions the AWS resources and Ansible configures the host.

**Stack:** Terraform · AWS EC2 · CloudWatch Logs · CloudTrail · GuardDuty · Ansible · Jenkins · Trivy · Prometheus · Grafana · Docker · Node.js

![Architecture: the controller runs Jenkins, Ansible and Terraform; Jenkins pushes the image to Docker Hub and deploys it to EC2 over SSH; on EC2, Prometheus scrapes the app and Node Exporter and Grafana queries Prometheus; the app logs to CloudWatch; CloudTrail writes to an encrypted S3 bucket; GuardDuty analyses account activity](docs/architecture.png)

## Highlights

- The Trivy stage stopped the first full build with seven HIGH vulnerabilities, all in Alpine system packages (BusyBox and OpenSSL) with fixes available. Adding `apk upgrade` to the runtime image fixed it, and every later build passed ([report](report/REPORT.md), `evidence/pipeline/`).
- The Grafana alert was tested end to end. About six minutes of traffic with a deliberate 500 on one request in three (721 errors) raised the error rate to about 33%, and the alert went from Normal to Pending to Firing within about three minutes (`evidence/monitoring/`).
- Container logs reached CloudWatch Logs about four seconds after the container started, using an instance role that can only write to one log group, so no AWS keys were stored on the host (`evidence/aws/`).
- CloudTrail ran with log file validation and an encrypted, non-public S3 bucket with a 30/90-day lifecycle rule. Its event history showed the setup calls, and GuardDuty surfaced one real low-severity finding plus three generated samples that were labelled as samples.
- The monitoring stack and dashboard are provisioned from files, and only SSH was open on the host, restricted to the controller's IP. Grafana and Prometheus were reached through an SSH tunnel.

## How it works

Jenkins runs the [Jenkinsfile](Jenkinsfile): validate the `EC2_HOST` parameter, checkout, unit tests in Docker, build, Trivy scan (fails on fixable HIGH or CRITICAL findings), push to Docker Hub, deploy to EC2 over SSH, then poll `/health`. The registry login and the EC2 SSH key are Jenkins credentials.

The app exposes `/metrics` using `prom-client`: `http_requests_total`, `http_errors_total` (5xx) and `http_request_duration_seconds`, labelled by method and route. Prometheus scrapes it and Node Exporter every 15 seconds. The [dashboard](grafana/dashboards/app-observability.json) shows requests per second, 5xx error rate with a 5% threshold line, and p95 and average latency. The [alert rule](grafana/provisioning/alerting/high-error-rate.yml) fires when the five-minute error rate stays above 5% for one minute. The queries are explained in [prometheus/README.md](prometheus/README.md).

The deploy stage starts the app with Docker's `awslogs` driver, so output goes to the `/project6/app` log group (seven-day retention). `project6-trail` records management events in `eu-west-1`, including global events, into a private S3 bucket. GuardDuty uses the account's existing detector, which this project does not manage.

| Component | Where it ran | Managed by |
|---|---|---|
| App container | EC2, port 3000 (not open in the security group) | Jenkins `Deploy to EC2` stage |
| Prometheus, Node Exporter, Grafana | EC2, host networking, bound to `127.0.0.1` | Ansible `monitoring` role |
| Dashboard and alert rule | Grafana provisioning files in this repo | Ansible copies them to the host |
| EC2 host, security group, IAM role | AWS | Terraform `aws/ec2/` |
| Log group `/project6/app` | CloudWatch Logs | Terraform `aws/cloudwatch/` |
| Trail and encrypted log bucket | CloudTrail, S3 | Terraform `aws/cloudtrail/` |
| GuardDuty detector | AWS (already enabled in the account) | Not managed here |

The app also has an opt-in test endpoint, `/__test/error`, which returns a 500 when `ENABLE_TEST_ERROR_ROUTE=true`. It is off by default and was enabled only for the alert test.

## Run it

The AWS resources were destroyed after testing, so the live environment is gone. To rebuild it you need an AWS account with credentials, Terraform, Docker Hub and Jenkins credentials, and a controller with Ansible (see [ansible/README.md](ansible/README.md)).

1. Create the log group (`aws/cloudwatch/`), then the EC2 host with your controller IP (`aws/ec2/`), then the trail (`aws/cloudtrail/`). Each folder's README has the commands.
2. Configure the host and start the monitoring stack from `ansible/`.
3. Run the Jenkins pipeline with `EC2_HOST` set to the instance's public IP.
4. Open an SSH tunnel to reach Grafana and Prometheus:

```bash
ssh -i ansible/.ssh/project6_ed25519 -N -L 13001:127.0.0.1:3001 -L 19090:127.0.0.1:9090 ec2-user@EC2_PUBLIC_IP
```

Grafana is then at http://localhost:13001 and Prometheus at http://localhost:19090. To run the app and monitoring locally instead, use `docker compose up -d --build` (add `compose.cloudwatch.yaml` for CloudWatch logging). Unit tests: `cd app && npm ci && npm test`.

To tear it down, run `terraform destroy` in `aws/cloudtrail/`, then `aws/ec2/`, then `aws/cloudwatch/`. The existing GuardDuty detector and the organization's Control Tower trail are left alone.

## Design decisions and trade-offs

- **Monitoring on the app host.** Running Prometheus as a container on the same instance kept every port except SSH closed. The trade-off is that monitoring stops with the host, so it cannot alert on the host itself being down. The instance was resized from `t3.micro` to `t3.small` because only about 500 MB of memory was free before adding the stack; about 1.1 GB stayed free afterwards.
- **Host networking.** Jenkins starts the app with `docker run`, outside any Compose network, so the monitoring containers use the host network and reach the app on `localhost`. Each listens on `127.0.0.1` only.
- **SSH instead of Systems Manager for Ansible.** Systems Manager needed a plugin, a transfer bucket and extra permissions. SSH with a project-specific key was simpler; Systems Manager was kept as a trusted channel to install the public key and check the host key. The cost is that the security group rule must follow the controller's IP. It changed during the project and SSH, the tunnel and deployments timed out until the rule was updated. An Elastic IP would also have avoided the public IP change caused by resizing.
- **Grafana as code.** The dashboard, provider and alert rule are provisioned from files, so the deployed Grafana matches the repository.
- **Existing account services.** The account already had a Control Tower CloudTrail trail and a GuardDuty detector. This project added its own trail and bucket, used the existing detector, and left both organization resources unchanged.
- **Histogram buckets.** Requests took a few milliseconds but the smallest bucket is 50 ms, so p95 stayed near 47 ms while the average was about 2 ms. Accurate fast-request latency would need 5 ms and 10 ms buckets.
- **Known gaps.** The app logs only its startup line, not individual requests. No notification channel is attached to the Grafana alert. The trail covers one region.

## Repository layout

| Path | What |
|---|---|
| `app/` | Express app, Dockerfile and tests |
| `Jenkinsfile` | Pipeline with SSH deployment and health check |
| `compose.yaml`, `compose.cloudwatch.yaml` | Local app and monitoring stack, optional CloudWatch override |
| `prometheus/`, `grafana/` | Scrape config and query notes, dashboard and provisioning |
| `ansible/` | Playbook with `docker` and `monitoring` roles |
| `aws/ec2/`, `aws/cloudwatch/`, `aws/cloudtrail/` | Terraform for the host, log group, and trail with bucket |
| `aws/guardduty/` | Notes on the existing detector |
| `docs/` | Architecture diagram (PlantUML source and PNG) |
| `evidence/` | Screenshots and command output |
| `report/` | [Report](report/REPORT.md) ([PDF](report/REPORT.pdf)) |

---
Built during the AmaliTech DevOps programme.
