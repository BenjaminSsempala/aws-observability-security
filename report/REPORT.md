# Project 6 report: Full observability and security solution

December 2026 · AWS `eu-west-1`

## Objective and setup

The goal was to add monitoring, logging and security detection to the containerized Node.js app from the CI/CD project. The app exposes Prometheus metrics at `/metrics`: a request counter, a 5xx error counter and a latency histogram, labelled by method, route and status code.

The app runs on a single EC2 instance (Amazon Linux 2023, `t3.small`) built with Terraform. A Jenkins pipeline tests the app, builds the image, scans it with Trivy, pushes it to Docker Hub, deploys it over SSH and polls `/health`. Ansible installs Docker on the host and runs Prometheus, Node Exporter and Grafana as containers next to the app. The security group allows only SSH, and only from the controller's IP; the monitoring services listen on `127.0.0.1` and are reached through an SSH tunnel. Container output goes to CloudWatch Logs, a project CloudTrail trail writes to an encrypted S3 bucket, and the account's existing GuardDuty detector provides threat findings.

Systems Manager was tried first for Ansible, but it needed a plugin, a transfer bucket and extra permissions, so SSH was used instead. Systems Manager was kept as a trusted channel for installing the public key and checking the host key.

![Deployment architecture](../docs/architecture.png)

## Monitoring and alerting

Prometheus scrapes the app and Node Exporter every 15 seconds; both targets are UP. The Grafana dashboard, its provider and the alert rule are provisioned from files in the repository, so the deployed dashboard is the submitted JSON. The panels show:

- **Requests per second:** `sum by (route) (rate(http_requests_total[1m]))` plus the total.
- **Error rate:** 5xx requests as a percentage of all requests over five minutes, with a 5% threshold line.
- **Latency:** p95 from `histogram_quantile` and the average from the histogram's `_sum / _count`.

The alert fires when the error rate stays above 5% for one minute; it is evaluated every minute. To test it, the app was restarted with its opt-in `/__test/error` endpoint, which returns a 500. Traffic of two normal requests and one error request every half second ran for about six minutes (721 errors). The error rate rose to about 33%, matching the one-in-three mix, with a highest five-minute value of 34.9%. The alert went from Normal to Pending to Firing within about three minutes. After the test, the app was redeployed without the test endpoint, which now returns 404, and the error rate went back to 0.

## AWS logging and security

**CloudWatch Logs.** Docker's `awslogs` driver sends the container's output to `/project6/app`, one stream per container. The startup line arrived about four seconds after the container started. The instance role can only write to this log group, so no AWS keys are stored on the host.

**CloudTrail.** `project6-trail` records management events in the region, including global events such as IAM, with log file validation on. The bucket blocks all public access and encrypts every object with SSE-S3; a delivered log file reported `AES256`. A lifecycle rule moves logs to Standard-IA after 30 days and deletes them after 90. The bucket policy allows only this trail to write. The first log files arrived within five minutes and the first digest within the hour. Event history showed the setup calls (`CreateBucket`, `PutBucketEncryption`, `PutBucketPublicAccessBlock`, `PutBucketPolicy`, `PutBucketLifecycle`, `CreateTrail`, `StartLogging`) made by the lab user, and regular `UpdateInstanceInformation` calls from the EC2 instance's Systems Manager agent.

**GuardDuty.** The detector was already enabled, so it was used rather than recreated. It held one **real** finding, `Stealth:S3/ServerAccessLoggingDisabled` (severity 2.0, October 2026). Access logging had been turned off on a `cf-templates-…` bucket, which CloudFormation creates for console template uploads; it is unrelated to this lab and very likely harmless. Three **sample** findings were then generated for an internet-facing EC2 host: SSH brute force (2.0), port probe (2.0) and Bitcoin DNS queries (8.0). The samples point to the made-up instance `i-99999999` and are marked as samples.

## Insights

- **The security gate worked before any deployment.** The first full build failed at the Trivy stage with seven HIGH vulnerabilities, all in Alpine system packages (BusyBox and OpenSSL) and all with fixes available; the app's npm dependencies were clean. Adding `apk upgrade` to the runtime stage fixed it. Because the base image ages between releases, every build now upgrades its packages.
- **A histogram is only as precise as its buckets.** The p95 stayed at about 47 ms while the average was about 2 ms. Requests take a few milliseconds, but the smallest bucket is 50 ms, so Prometheus can only estimate a value inside that bucket. Measuring fast requests accurately would need 5 ms and 10 ms buckets.
- **The error-rate query needs care at the edges.** The error counter has no series until the first error, so the query falls back to zero; idle periods return no data, which the alert treats as OK. On the dashboard, the line briefly rose above 50% while the windows filled before settling at 33%, which is why the alert waits one minute.
- **Running monitoring on the app host is simple but has a blind spot.** It needed no extra open ports, but if the instance fails, monitoring and alerting fail with it. With the `t3.micro`, only about 500 MB of memory was free before adding the stack, so the instance was resized; on the `t3.small` about 1.1 GB stayed free with all four containers running.
- **An SSH rule for a single IP is fragile with a home connection.** The controller's IP changed during the lab, and SSH, the tunnel and Jenkins deployments all timed out until the rule was updated. Resizing the instance also changed its public IP, so the inventory, both `known_hosts` files and the Jenkins parameter needed updating. An Elastic IP or a fixed address would avoid this.
- **Findings need triage, not just collection.** The only real finding was low severity and harmless. GuardDuty's value is in surfacing events so that someone checks them.

## Limitations and cleanup

The app logs only its startup line, not individual requests, so CloudWatch can show that the app started but not why requests failed. No notification channel is attached to the Grafana alert, so the alert state is only visible in Grafana. The trail covers one region.

The resources are kept running for review. Afterwards, `terraform destroy` will remove the trail and its bucket, the EC2 instance and its security group and role, and the log group, in that order. The three sample findings will be archived. The GuardDuty detector and the organization's Control Tower trail were in place before this lab and will be left unchanged.
