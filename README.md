# AWS S3 Static Website with Terraform & Jenkins CI/CD

## 📌 Overview
This project sets up:
- An **S3 static website** hosted on AWS.
- Terraform code to manage infrastructure.
- Jenkins CI/CD pipeline to deploy website code automatically.

---

## 📂 Repository Structure
- **AWS-Terraform/** → Infrastructure as Code (Terraform)
- **AWS-S3-Web_app/** → Jenkinsfile + website files in `site/`

⚠️ Everything in `site/` is published on the public website. Never put keys, passwords or notes there.

---

## ⚙️ Environment Setup on Amazon Linux 2023 (AL2023)

### 1️⃣ Install System Packages
```bash
sudo dnf update -y
sudo dnf install git wget unzip -y
```

### 2️⃣ Install AWS CLI
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

### 3️⃣ Configure AWS CLI
```bash
aws configure
# Provide AWS Access Key, Secret Key, Region (ap-south-1)
```
This only covers your own login. Jenkins runs as a separate `jenkins` user and gets its own access in step 8.

### 4️⃣ Install Terraform
```bash
TERRAFORM_VERSION="1.9.5"
wget https://releases.hashicorp.com/terraform/${TERRAFORM_VERSION}/terraform_${TERRAFORM_VERSION}_linux_amd64.zip
unzip terraform_${TERRAFORM_VERSION}_linux_amd64.zip
sudo mv terraform /usr/local/bin/
terraform -version
```

### 5️⃣ Install OpenJDK (for Jenkins)
```bash
sudo dnf install fontconfig java-21-amazon-corretto -y
java -version
```
Current Jenkins LTS releases need Java 21 or 25. Java 17 no longer works.

### 6️⃣ Install Jenkins
```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key
sudo dnf install jenkins -y
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

### 7️⃣ Access Jenkins
- Open your browser → `http://<EC2-Public-IP>:8080`
- Get initial admin password:
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
- Install suggested plugins, set up an admin user.

### 8️⃣ Give Jenkins access to AWS
Best option: attach an IAM role with access to the two S3 buckets to the EC2 instance. No keys are stored on the server.

Otherwise, save keys for the `jenkins` user:
```bash
sudo -H -u jenkins aws configure
```
Check that it works:
```bash
sudo -H -u jenkins aws sts get-caller-identity
```

---

## ⚙️ Infrastructure Setup (Terraform)

### Create the state bucket (once)
Terraform keeps its state in an S3 bucket that must exist before `terraform init`:
```bash
aws s3api create-bucket --bucket aws-project-terraform-state-file --region ap-south-1 --create-bucket-configuration LocationConstraint=ap-south-1
aws s3api put-bucket-versioning --bucket aws-project-terraform-state-file --versioning-configuration Status=Enabled
```
Bucket names are shared by every AWS account. If you get `BucketAlreadyExists`, pick another name and change it here and in `AWS-Terraform/backend.tf`. For the website bucket, change `AWS-Terraform/main.tf` and `AWS-S3-Web_app/Jenkinsfile`.

### In `AWS-Terraform/`
1. Clone the repo:
   ```bash
   git clone https://github.com/anshu-nayak/AWS-Terraform.git
   cd AWS-Terraform
   ```

2. Initialize Terraform:
   ```bash
   terraform init
   terraform plan -out=tfplan
   terraform apply tfplan
   ```

3. Note the website endpoint output.

---

## ⚙️ Website + Jenkins Pipeline Setup

### In `AWS-S3-Web_app/`
1. Clone the repo:
   ```bash
   git clone https://github.com/anshu-nayak/AWS-S3-Web_app.git
   cd AWS-S3-Web_app
   ```

2. Jenkins will use the `Jenkinsfile` to:
   - Pull website repo & Terraform repo
   - Run `terraform apply`
   - Make the S3 bucket an exact copy of `site/` (files you delete there are removed from the website too)

---

## 🔗 Jenkins Job Setup

1. In Jenkins Dashboard → **New Item → Pipeline**  
   - Name: `AWS-S3-Website`  
   - Type: **Pipeline**  

2. In pipeline config:
   - Definition: **Pipeline script from SCM**  
   - SCM: **Git**  
   - Repo URL: `https://github.com/anshu-nayak/AWS-S3-Web_app.git`  
   - Branch: `main`  
   - Script Path: `Jenkinsfile`  

3. Save and **Build Now** (first run should deploy site).

---

## 🔔 GitHub Webhook Setup

1. Go to your GitHub repo → **Settings → Webhooks → Add Webhook**  
2. Payload URL:  
   ```
   http://<EC2-Public-IP>:8080/github-webhook/
   ```  
   (ensure your EC2 security group allows inbound on port `8080`)  

3. Content type: `application/json`  
4. Events: Select **Just the push event**  
5. Save webhook  

6. In Jenkins → make sure the **GitHub** plugin is installed (it is one of the suggested plugins)  
   - Then configure job to **Build Triggers → GitHub hook trigger for GITScm polling**  

Now Jenkins will trigger automatically on every GitHub push 🚀  

---

## 🌍 Access the Website
After pipeline runs, the site will be available at:
```
http://aws-project-website-code-bucket.s3-website.ap-south-1.amazonaws.com
```

---

## 🚀 CI/CD Flow
1. Developer pushes code → GitHub (`AWS-S3-Web_app`)  
2. GitHub webhook notifies Jenkins  
3. Jenkins job runs automatically  
4. Terraform provisions infrastructure  
5. Website files deployed to S3  
6. Static site available via S3 endpoint  

---

✅ Complete automated deployment with Terraform + Jenkins + AWS S3!
