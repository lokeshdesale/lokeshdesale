<p align="center"><img src="./banner-v2.svg" alt="Lokesh Desale's DevOps skills as shipping containers" width="100%"></p>

### `kubectl describe engineer lokesh`

```yaml
Name:       Lokesh Desale
Location:   Pune, India
Education:  B.Tech CSE, MIT Art, Design & Technology University (2024)
Labels:     role=devops-fresher, cloud=aws
Status:     Learning
Conditions:
  OpenToWork:     True
  StillCurious:   True
  KnowsItAll:     False
```

### Jenkinsfile for my career

```groovy
pipeline {
    agent { label 'curious-human' }
    stages {
        stage('Foundation') { steps { echo 'Linux and networking' } }
        stage('Version')    { steps { echo 'Git and GitHub' } }
        stage('Scripting')  { steps { echo 'Python' } }
        stage('Cloud')      { steps { echo 'AWS' } }
        stage('Containers') { steps { echo 'Docker and Kubernetes' } }
        stage('CI/CD')      { steps { echo 'Jenkins' } }
        stage('IaC')        { steps { echo 'Terraform and Ansible' } }
    }
    post {
        failure { echo 'Read the logs, fix, run again.' }
        success { echo 'Ready for the next challenge.' }
    }
}
```

### Architecture of me

```mermaid
flowchart LR
    L[Linux + Networking] --> P[Python]
    P --> A[(AWS)]
    T[Terraform] -- provisions --> A
    N[Ansible] -- configures --> A
    J[Jenkins CI/CD] -- builds --> D[Docker]
    D -- deploys to --> A
    G[Git + GitHub] -- triggers --> J
    D -- orchestrated by --> K[Kubernetes]
    M[Monitoring] -. watches .-> A
```

### What I'm working through

| Area | Topics |
|---|---|
| Linux and networking | File system, permissions, users, services, Bash, IPs and ports, Apache |
| AWS | IAM, EC2, S3, VPC, RDS, DynamoDB, ELB, Auto Scaling, Route 53, Lambda, CloudFormation, CloudWatch |
| Version control and CI/CD | Git, GitHub, Jenkins pipelines, Maven |
| Containers | Docker, Docker Hub, Kubernetes |
| Infrastructure as code | Terraform, Ansible playbooks |
| Monitoring | Nagios, Prometheus or Grafana |
| Programming and data | Python, MySQL |
| Generative AI | Prompt engineering, task automation |

### Build queue

- [ ] CI/CD for a web app with Git, Maven, Jenkins and Tomcat on EC2
- [ ] Jenkins, Docker and Ansible deployment pipeline
- [ ] Highly available web servers with Auto Scaling, a load balancer and Route 53
- [ ] Serverless web app on AWS
- [ ] Static website hosted on S3

### Open a connection

If you're hiring a DevOps fresher, or learning the same things, send a request.

`ssh lokesh@github` → [github.com/lokeshdesale](https://github.com/lokeshdesale)
