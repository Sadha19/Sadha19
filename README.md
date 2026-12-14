Sadha Sivam
DevOps & Site Reliability Engineer · CKA Certified

Kubernetes · AWS · Terraform · CI/CD · Observability · IoT / Edge Infrastructure

LinkedIn GitHub

About

I build and operate reliable infrastructure for distributed systems. My background is in building automation and IoT: 5+ years as an Integration Engineer (KNX, Lutron, Control4), and today I run 100 edge servers that communicate with home automation systems at Digivalet.

That experience shapes how I approach DevOps and SRE work: monitoring fleets of remote sites, analyzing application logs to find root causes, and working with development teams to resolve customer-impacting issues quickly.

🔭 Currently building CloudShop, an end-to-end CI/CD platform on AWS EKS
🎓 Certified Kubernetes Administrator (CKA)
🎯 Interested in platform engineering, SRE, and IoT/edge infrastructure roles
Tech Stack
Area	Tools
Containers & Orchestration	Show Image Show Image Show Image
Cloud	Show Image EKS · ECR · VPC · IAM · S3 · Route 53 · IoT Core · DynamoDB
Infrastructure as Code	Show Image Show Image
CI/CD	Show Image Show Image Trivy · OIDC
Observability	Show Image Show Image Thanos · Alertmanager
Languages & Scripting	Show Image Show Image Java log analysis
IoT & Protocols	MQTT · KNX · BACnet · Modbus · Lutron · Control4
Featured Projects
🛒 CloudShop: CI/CD on AWS EKS (in progress)

A full DevOps pipeline for a three-tier application, from commit to running workload on Kubernetes.

App: React + Nginx frontend, FastAPI backend, PostgreSQL (RDS)
Infrastructure: AWS VPC, EKS, ECR, ALB and SSM Parameter Store, provisioned with Terraform
CI/CD: GitHub Actions with a self-hosted runner, OIDC authentication to AWS (no long-lived keys), Trivy image scanning, Helm deployments
Monitoring: Prometheus, Grafana and Alertmanager
Status: Phase 1 (containerized app and CI) complete. Phase 2 (Terraform ECR, OIDC, VPC and EKS) underway

Terraform EKS GitHub Actions Helm Trivy Prometheus

📊 Kubernetes Observability: Thanos + Prometheus + Grafana

A highly available, long-term metrics platform on AWS EKS (ap-south-1), designed around monitoring distributed sites such as building automation fleets.

Dual Prometheus instances with Thanos sidecars for HA and deduplication
Thanos Store Gateway, Compactor and Query for a global view across instances
Long-term metric retention in S3, visualized in Grafana
Validated end to end with a 10-point verification suite
Includes an architecture diagram and a problem statement in the README

Thanos Prometheus Grafana EKS S3

🏢 KNX to AWS IoT Core Pipeline

A smart building data pipeline that takes KNX group-address telegrams from a simulator all the way into the cloud.

Python KNX simulator publishing over MQTT to AWS IoT Core
Device Shadow for device state, Rules Engine routing into DynamoDB
Flask dashboard for live visibility
Infrastructure defined with Terraform

Python MQTT AWS IoT Core DynamoDB Terraform

⚙️ Kubernetes Cluster Operations

Hands-on kubeadm practice on Ubuntu (1 control plane, 3 workers), including a documented v1.34 → v1.35 cluster upgrade.

kubeadm Kubernetes Linux

Professional Experience

Technical Support & DevOps Engineer, Digivalet

Monitor and maintain 100 edge servers communicating with home automation systems
Analyze Java application logs to diagnose incidents and identify root causes
Coordinate with development teams to resolve customer-impacting issues

Integration Engineer (5+ years)

Designed and commissioned building automation integrations across KNX, Lutron and Control4
Certifications & Education
☸️ Certified Kubernetes Administrator (CKA)
🎓 Diploma in Electronics and Communication Engineering (2018)
What I Focus On
Reliability: monitoring, alerting and root-cause analysis for fleets of remote systems
Automation: replacing manual operations with Terraform, Ansible and CI/CD pipelines
Security in the pipeline: OIDC over static credentials, container image scanning
Observability: metrics that scale beyond a single cluster, with long-term retention
Let's Connect

I'm open to DevOps, SRE and Platform / IoT Platform Engineering opportunities.

📫 LinkedIn · 💻 GitHub
