# Automated Java Application Deployment with Jenkins, Docker & AWS EC2

##  Project Overview
This project demonstrates an end-to-end CI/CD pipeline that automates building, containerizing, and deploying a Java web application using **Jenkins, Docker, and AWS EC2**. Designed as a practical implementation of DevOps automation principles, it focuses on eliminating manual deployment steps, ensuring consistent environments through containerization, and integrating source control with build orchestration.

While the application layer uses Java/Spring Boot, the primary engineering value lies in the **automation architecture**: configuring Jenkins agents, managing Docker hosts securely, implementing artifact transfer via SSH, and creating reproducible container images for production deployment.

### Key Engineering Highlights
-   **CI/CD Pipeline:** Fully automated Jenkins workflow triggered by GitHub commits (SCM polling).
-   **Containerization:** Custom Dockerfile creation to resolve base image issues and package WAR artifacts.
-   **Remote Orchestration:** Secure SSH-based artifact transfer and remote command execution between Jenkins master and Docker host.
-   **AWS Infrastructure:** Provisioned dual EC2 instances (Jenkins Server + Docker Host) with optimized security groups.
-   **Build Integration:** Maven integration with environment variable management and plugin configuration.
-   **Security Hardening:** Dedicated service accounts (`dockeradmin`), SSH key authentication setup, and port isolation.

---

## 🏗️ Architecture Deep Dive

### 1. CI/CD Control Plane (Jenkins Server)
-   **EC2 Instance:** t2.micro running Amazon Linux 2 with Jenkins LTS.
-   **Plugin Ecosystem:** GitHub Integration, Maven Integration, Publish Over SSH.
-   **Tool Management:** Configured global paths for Git, JDK 11, and Maven 3.x.
-   **Job Configuration:** Freestyle project with SCM polling, Maven build step, and post-build SSH actions.

### 2. Container Runtime Environment (Docker Host)
-   **EC2 Instance:** Isolated Docker host with Docker Engine CE.
-   **Custom Images:** Built `tomcatserver` image fixing `/webapps.dist` → `/webapps` path issue.
-   **Artifact Staging:** `/opt/docker` directory owned by `dockeradmin` for secure WAR file reception.
-   **Port Mapping:** Host ports 8085-8087 mapped to container port 8080 for multi-version testing.

### 3. Network & Security Foundation
-   **Security Groups:**
    -   Jenkins SG: Allow SSH (22), Jenkins UI (8080)
    -   Docker Host SG: Allow SSH (22), App Ports (8081-9000)
-   **User Management:** Created `dockeradmin` user added to `docker` group; configured password auth for SSH plugin compatibility.
-   **Private Communication:** Jenkins communicates with Docker host via private IP within same VPC subnet.

---

## 🛠️ Implementation Guide

### Step 1: Jenkins Server Provisioning
```bash
# Install Jenkins on Amazon Linux 2
sudo wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
sudo yum install epel-release java-11-openjdk-devel jenkins -y
sudo systemctl enable jenkins && sudo systemctl start jenkins

# Unlock Jenkins & install suggested plugins
# Configure Global Tool Configuration:
# - Git: Name="Git", Path="git"
# - JDK: Name="JDK11", JAVA_HOME="/usr/lib/jvm/java-11-openjdk"
# - Maven: Name="Maven3", MAVEN_HOME="/opt/maven"
```

### Step 2: Docker Host Setup & Image Creation
```bash
# Install Docker Engine
sudo yum install docker -y
sudo systemctl enable docker && sudo systemctl start docker
sudo usermod -aG docker dockeradmin

# Create custom Tomcat image to fix webapps path issue
cat > Dockerfile << 'EOF'
FROM tomcat:latest
RUN cp -R /usr/local/tomcat/webapps.dist/* /usr/local/tomcat/webapps
COPY ./*.war /usr/local/tomcat/webapps/
EOF

# Build and test locally first
docker build -t tomcatserver:v1 .
docker run -d --name test-tomcat -p 8085:8080 tomcatserver:v1
```

### Step 3: Jenkins-Docker Integration
```bash
# On Docker Host: Enable password auth for SSH plugin
sudo vi /etc/ssh/sshd_config
# Uncomment: PasswordAuthentication yes
# Comment out: PasswordAuthentication no
sudo systemctl reload sshd

# In Jenkins UI: Manage Jenkins > Configure System > Publish over SSH
# - SSH Servers > Add:
#   Name: DockerHost
#   Hostname: <PRIVATE_IP_OF_DOCKER_HOST>
#   Username: dockeradmin
#   Password: ********
#   Remote Directory: /opt/docker
```

### Step 4: Automated Pipeline Configuration
**Jenkins Job Post-Build Action:**
```text
Send files or execute commands over SSH:
  SSH Server: DockerHost
  Source files: target/*.war
  Remove prefix: target
  Remote directory: /opt/docker
  
  Exec command:
    cd /opt/docker;
    docker build -t regapp:${BUILD_NUMBER} .;
    docker stop registerapp || true;
    docker rm registerapp || true;
    docker run -d --name registerapp -p 8087:8080 regapp:${BUILD_NUMBER}
```

---

## 🔒 Security & Best Practices Implemented

| Layer | Control Implemented | Purpose |
| :--- | :--- | :--- |
| **Access** | Dedicated `dockeradmin` user | Prevents Jenkins from running as root on Docker host |
| **Network** | Private IP communication | Avoids exposing Docker daemon to public internet |
| **Auth** | SSH Password Auth (Demo Only) | ⚠️ Production should use SSH keys; documented for learning |
| **Ports** | Restricted SG ranges (8081-9000) | Limits exposure beyond required app ports |
| **Images** | Custom Dockerfile over pull-run | Ensures reproducible builds without manual fixes |

> **⚠️ Production Note:** This demo uses password-based SSH for simplicity. In production, always configure SSH key authentication and restrict `dockeradmin` sudo privileges.

---

## 🐛 Troubleshooting Common Issues

### Tomcat 404 Error on Fresh Container
**Cause:** Official Tomcat image stores apps in `/webapps.dist`, not `/webapps`.
**Fix:** Always use custom Dockerfile with `RUN cp -R /usr/local/tomcat/webapps.dist/* /usr/local/tomcat/webapps`

### Jenkins Cannot Connect to Docker Host
**Checklist:**
```bash
# 1. Verify SSH connectivity from Jenkins server
ssh dockeradmin@<DOCKER_HOST_PRIVATE_IP>

# 2. Check Docker host firewall/security group
aws ec2 describe-security-groups --group-ids sg-docker-host

# 3. Verify dockeradmin is in docker group
id dockeradmin
# Should show: uid=xxx(dockeradmin) gid=xxx(dockeradmin) groups=xxx(dockeradmin),993(docker)
```

### WAR File Not Found in /opt/docker
**Cause:** Permission mismatch between Jenkins agent user and dockeradmin.
**Fix:**
```bash
sudo chown -R dockeradmin:dockeradmin /opt/docker
# Verify in Jenkins job: Source files path matches actual WAR location
```

---

## 💡 Lessons Learned & Key Takeaways

1.  **Base Image Pitfalls:** Never trust official images blindly. The Tomcat `/webapps.dist` issue taught me to always validate container filesystem structure before building pipelines around it.
2.  **SSH Plugin Limitations:** "Publish Over SSH" requires careful permission alignment. The remote directory ownership MUST match the SSH user, or transfers fail silently.
3.  **Idempotent Deployments:** Adding `docker stop/rm || true` before `docker run` prevents pipeline failures on redeploys. Production should use `docker compose up -d` or Kubernetes instead.
4.  **Private Networking Matters:** Using private IPs between Jenkins and Docker host reduces attack surface and avoids NAT latency. Always design CI/CD infrastructure within same VPC/subnet when possible.
5.  **Security vs. Convenience Tradeoff:** Password auth was faster for demo setup, but I now understand why SSH keys are non-negotiable in production. Next iteration will implement key-based auth.

---

##  References & Further Reading
-   [Jenkins Publish Over SSH Plugin](https://plugins.jenkins.io/publish-over-ssh/)
-   [Docker Best Practices for Java Apps](https://docs.docker.com/language/java/build-images/)
-   [AWS EC2 Security Group Best Practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html)
-   [Tomcat Docker Image Official Docs](https://hub.docker.com/_/tomcat)

---

> **Note:** This project was built as a hands-on DevOps automation exercise. All AWS resources should be terminated after testing to avoid costs. Use `aws ec2 terminate-instances --instance-ids i-xxx i-yyy` for cleanup.