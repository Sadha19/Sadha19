Sadha Sivam · DevOps & Site Reliability Engineer · CKA Certified

About

I build and operate reliable infrastructure for distributed systems. My background is in building automation and IoT (5+ years as an Integration Engineer across KNX, Lutron and Control4), and today I run 100 edge servers that communicate with home automation systems at Digivalet.

That shapes how I work: monitoring fleets of remote sites, analyzing application logs to find root causes, and working with development teams to resolve customer-impacting issues quickly.

🔭 Currently building CloudShop, an end-to-end CI/CD platform on AWS EKS
☸️ Certified Kubernetes Administrator (CKA)
🎯 Open to DevOps, SRE and Platform / IoT Platform Engineering roles
Stack

Show Image Show Image Show Image Show Image Show Image Show Image Show Image Show Image Show Image Show Image Show Image Show Image Show Image

Thanos Trivy OIDC EKS ECR VPC IAM S3 Route 53 AWS IoT Core MQTT KNX BACnet Modbus

Signals
<table> <tr><td align="center"><b>CKA</b><br/><sub>certified</sub></td><td align="center"><b>100</b><br/><sub>edge servers managed</sub></td><td align="center"><b>5+ yrs</b><br/><sub>IoT / building automation</sub></td></tr> </table>
Featured Projects
🛒 CloudShop: CI/CD on AWS EKS (in progress)

End-to-end pipeline for a three-tier app (React + Nginx, FastAPI, PostgreSQL on RDS), from commit to a running workload on Kubernetes.

Infrastructure: AWS VPC, EKS, ECR, ALB and SSM Parameter Store, provisioned with Terraform
CI/CD: GitHub Actions with a self-hosted runner, OIDC authentication to AWS (no long-lived keys), Trivy image scanning, Helm deployments
Monitoring: Prometheus, Grafana and Alertmanager
Status: Phase 1 (containerized app and CI) complete; Phase 2 (Terraform ECR, OIDC, VPC, EKS) underway
📊 Kubernetes Observability: Thanos + Prometheus + Grafana

A highly available, long-term metrics platform on AWS EKS (ap-south-1), designed for monitoring distributed sites such as building automation fleets.

Dual Prometheus instances with Thanos sidecars for HA and deduplication
Store Gateway, Compactor and Query for a global view, with long-term retention in S3
Grafana dashboards; validated end to end with a 10-point verification suite
🏢 KNX to AWS IoT Core Pipeline

A smart building data pipeline from a Python KNX simulator into the cloud.

MQTT into AWS IoT Core, with Device Shadow and Rules Engine routing to DynamoDB
Flask dashboard for live visibility; infrastructure defined with Terraform
⚙️ Kubernetes Cluster Operations

Hands-on kubeadm practice on Ubuntu (1 control plane, 3 workers), including a documented v1.34 → v1.35 cluster upgrade.

Show Image

Experience

Technical Support & DevOps Engineer, Digivalet

Monitor and maintain 100 edge servers communicating with home automation systems
Analyze Java application logs to diagnose incidents and identify root causes
Coordinate with development teams to resolve customer-impacting issues

Integration Engineer (5+ years)

Designed and commissioned building automation integrations across KNX, Lutron and Control4

Education: Diploma in Electronics and Communication Engineering (2018)

Contact

Show Image

GitHub · LinkedIn

<p align="center"><sub>Sadha sivam · <a href="https://www.gitskins.com/readme-generator?template=community-akshay-kumar-k-887g">Akshay Kumar k</a> template by <a href="https://www.gitskins.com/creators/Akshayk4284">@Akshayk4284</a> · generated with <a href="https://www.gitskins.com/github-profile-readme-generator?utm_source=github_readme&amp;utm_medium=readme&amp;utm_campaign=footer&amp;utm_content=sadha19">GitSkins</a></sub></p>
