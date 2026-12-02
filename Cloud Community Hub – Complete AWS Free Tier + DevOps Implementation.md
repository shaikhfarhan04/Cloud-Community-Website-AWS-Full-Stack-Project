# **Cloud Community Hub – Complete AWS Free Tier + DevOps Implementation**

We will build this as a real-world project, starting with your AWS Free Tier account and gradually converting it into a complete DevOps project.

My recommendation is to **build the application first, deploy it on EC2, integrate RDS and S3, and then automate the complete infrastructure and deployment using Terraform and CI/CD.**

We will not start with Kubernetes, EKS, or expensive infrastructure. First, we will build a working application with a simple and secure architecture.

**Our project**

Free-tier conscious

# **Cloud Community Hub**

[Cloud Code | Devpost](https://images.openai.com/static-rsc-4/E5jQNB8lLDVCZHkLB6rcMkiHDI0J_KQPmN3hkUfbA4MfAd7o2fSxoSDCBDHRXBRMF3DFs8WZqaXc3-7kLHgdmlfBAQhP2cZbnqVVKCtHvgvA7LkvSfV6rsX5QcLNhWMN8Pr59rKShD92sccBzqEu4amNzuIdg2VT0-7gfQzCHkQ?purpose=inline)

[devpost.com](https://devpost.com/software/cloud-code?utm_source=chatgpt.com)

**What we will build**

- Student and professional registration
- Login and user profiles
- Technical article publishing
- Study material uploads
- S3 file storage
- RDS MySQL database
- Search and downloads
- Admin dashboard
- Docker-based deployment on EC2

## **1. Understand the AWS architecture**

We will use this architecture initially:

**Users**

Students and IT professionals

**Internet**

Browser access through HTTP initially, HTTPS before production

**AWS EC2**

Application server

Docker + Flask + Gunicorn

**AWS RDS**

MySQL

Users, posts, file metadata

**AWS S3**

Object storage

PDFs, documents, images

**IAM Role**

Secure access from EC2 to S3

### **AWS services we will use**

| Service         | Usage                     |
| --------------- | ------------------------- |
| EC2             | Host Flask application    |
| RDS MySQL       | Application database      |
| S3              | Upload and download files |
| IAM             | Access management         |
| VPC             | Networking                |
| Security Groups | Network security          |
| CloudWatch      | Monitoring and logs       |
| GitHub          | Source-code repository    |

## **2. Important: Check your AWS Free Tier eligibility**

Before creating resources, check your AWS billing dashboard.

AWS account eligibility and Free Tier benefits depend on when the account was created and which Free Tier plan applies. Newer accounts can have a different credit-based offer from older accounts.

Official references:

- [AWS Free Tier](https://aws.amazon.com/free/?utm_source=chatgpt.com)
- [EC2 pricing](https://aws.amazon.com/ec2/pricing/?utm_source=chatgpt.com)
- [RDS MySQL pricing](https://aws.amazon.com/rds/mysql/pricing/?utm_source=chatgpt.com)
- [S3 pricing](https://aws.amazon.com/s3/pricing/?utm_source=chatgpt.com)

**Important:** Never assume EC2 and RDS are free simply because your account is called Free Tier. Check the specific instance eligibility, storage, usage limits, and billing offer before launching them. Also, a stopped EC2 instance can still incur EBS storage charges, and RDS storage and backups can incur charges.

For our initial project:

| Component        | Initial configuration                           |
| ---------------- | ----------------------------------------------- |
| AWS Region       | Mumbai (`ap-south-1`)                           |
| EC2              | Free-tier-eligible micro instance, if available |
| Operating system | Amazon Linux                                    |
| Database         | RDS MySQL, smallest eligible configuration      |
| S3               | One private bucket                              |
| Storage          | Start with limited test uploads                 |
| Application      | Flask                                           |
| Container        | Docker                                          |

We'll avoid NAT Gateway, Load Balancer, EKS, and other potentially expensive components initially.

## **3. Phase 0 – Protect your AWS account**

Before creating infrastructure, complete these activities.

### **Step 0.1 – Secure the AWS account**

1. Login to AWS Management Console.
2. Enable MFA on the root account.
3. Avoid using root credentials for daily work.
4. Use an IAM identity with appropriate permissions.
5. Never upload AWS credentials to GitHub.

### **Step 0.2 – Check Free Tier usage**

Open:

[AWS Billing Dashboard](https://console.aws.amazon.com/billing/home?utm_source=chatgpt.com)

Check:

- Free Tier credits remaining.
- Account plan.
- Free Tier expiration date.
- Current estimated charges.
- Service usage.

If you have a legacy Free Tier account created before July 15, 2025, the old 12-month eligibility rules apply. Newer accounts use the credit-based program.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://aws.amazon.com\&sz=32)

AWS+2



### **Step 0.3 – Configure budget monitoring**

Open AWS Billing → Budgets.

If your account supports it, create:

- Monthly budget: $5 (or your chosen spending limit).
- Actual cost alert: 50%.
- Actual cost alert: 80%.
- Actual cost alert: 100%.

Budgets and alerts are monitoring aids, not guaranteed spending caps. For a Free account plan, AWS also provides credit and usage tracking.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Billing+1



## **4. Phase 1 – Prepare your local development environment**

Since you are using Windows and PowerShell, we'll use PowerShell commands.

### **Step 1.1 – Install required software**

[GitHub - thevkrant/morse_code: Morse code is a method of transmitting text information as a series of on-off tones lights or clicks that can be directly understood by a skilled listener or observer without special equipment. It is named for Samuel F. B. Morse. Every character in the English language is substituted by a series of dots and dashes or something just singular dot or dash. · GitHub](https://images.openai.com/static-rsc-4/urfnHK6zfHhc4B3R1e0oqA7y8Vz4MVLbH4OkbEzp4ebiLf4GTPEzcrMq0g_u9dOKD9WtiCsX1xicbi1zCOCmsU7j0U2CpN8O76md71nd7cu1RcWbDdn6SDRiXMKinT5IfvrkoqB5kmNDq66qlVhyACf4H_8owV3q1znxDE3C7JE?purpose=inline)

**Python 3.12**

Backend development

[Download Python](https://www.python.org/downloads/?utm_source=chatgpt.com)

[Learn How to Develop, Deploy, and Run Your Application with Docker | by Neeraj Kushwaha | Medium](https://images.openai.com/static-rsc-4/vpeCahKUt8HLTzNJcfyZuraqvPe4DYkQcZ6H_bYFxktcjGE9IzKNCy_2wzufjFg1CV4gCPUSKqyNqOP1LsjwqsGi_Ptm9bXovNu4KVQgDh00UrSckl0PXpeQz3Fy185kJss3Wgjsqi7965WWyoiWi3LAsk2u_qRKHUOJ4rIUl0s?purpose=inline)

**Docker Desktop**

Containerization

[Download Docker](https://www.docker.com/products/docker-desktop/?utm_source=chatgpt.com)

[File:Git icon.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/IrhW-hQw0uNuKGCYy9UPt6fXi2J3_20PHhQs5-_KGhNvp6XguczdxHFkWqNF1U8oiYVGMRINQPdb7T9b2uDFvenjB4BQJr0EoDCv2JdJpXg30htSm8ewDnsUpAv1u1B-8lvMh4laFnCphYKxZBpfRe5sTXEO_vXv2bfYZDgVIl0?purpose=inline)

**Git**

Version control

[Download Git](https://git-scm.com/downloads?utm_source=chatgpt.com)

[Nate Herk | AI Automation - Data Science YouTube Channel | Developer Educators](https://images.openai.com/static-rsc-4/PFTeA9krpbCGXvLEk9tWAQkNXkLh4m4u3Xz_rvLKMLJKX9teJ9qCrJGysqhSBrOySDH5Pp5rn9qOfS97LuwDHm0ok2iQpOl1WriIm4TUMjD_XIW3kWQgNeGbEaeiA3_iKBF7iyBwedm_PAAh4lIQtnUSg5NDnuUQQppliYcobJA?purpose=inline)

**Visual Studio Code**

Code editor

[Download VS Code](https://code.visualstudio.com/?utm_source=chatgpt.com)

[Mitch's Portfolio](https://images.openai.com/static-rsc-4/kR0GYbQjOEjpGF49dzRf0WXLFyFUhm17eJq28D5F49J19euydxs9_UAZ9_3ZI0sqgmURhdWeUab6YVe5U1OK8pxUBWRGcGQL0rmPD5Ema7mhMyGOV2xl2e3TZ_NhBspDZ81VXaID2dkQH-WcmgLqr6Mmqy-VDnlXVx17zxjk1RE?purpose=inline)

**AWS CLI v2**

AWS command-line management

[Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html?utm_source=chatgpt.com)

Verify installation:

```
python --version
git --version
docker --version
aws --version
```

### **Step 1.2 – Create project directory**

Execute:

```
D:
mkdir cloud-community-hub
cd cloud-community-hub
```

Create Python virtual environment:

```
python -m venv .venv
```

Activate it:

```
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation:

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### **Step 1.3 – Install Python dependencies**

Create `requirements.txt`:

```
Flask
Flask-SQLAlchemy
Flask-Login
Flask-WTF
Flask-Migrate
PyMySQL
boto3
python-dotenv
gunicorn
email-validator
pytest
```

Install:

```
pip install -r requirements.txt
```

### **Step 1.4 – Initialize Git**

```
git init
```

Create `.gitignore`:

```
.venv/
__pycache__/
.env
.pytest_cache/
*.pyc
instance/
```

We will never commit the `.env` file because it contains application configuration and potentially sensitive information.

## **5. Phase 2 – Develop the application**

We'll develop the application locally before deploying it to AWS.

### **Features to implement**

**Student / Professional portal**

[Login And Sign-up Screens by Beadaptify on Dribbble](https://images.openai.com/static-rsc-4/mKFD9v5woSrAHau_UbnBNh7X2A-u8Ro8RpyI2KXDe1Kj_zC5y9bPcMXkE2Pz_Di6lc4RLZTr24lj2COu3FoqLeO32ShrPda--uNB3L_kC1hFrlTc5pPEEbKetcrGmuRp0aPYKQ3eYwrnTnYlBPe2EJzWJ6dSkE_JxIhJU0TVo4M?purpose=inline)

**Registration**

Name, email, password, skills

[Clean Login Screen by yazen Galal on Dribbble](https://images.openai.com/static-rsc-4/dW2kv4MAo23Tu4SxaECysf5wvtJFJGyIm9WilLdmw6papS2_JGXjsqikmj-w-gdrXsrqaOEpNlZ31OoF52ZvcUJyFhYW8xvF1B8k5hM8txmmIJuswqJhWF49ku7T3-sIxzek0KRtRBs2EyB3OeRoL0OOxAQc_RkE54ug1rvHYcQ?purpose=inline)

**Login**

Secure authentication

[IT Community Dashboard UI by Tetiana Yaremenko on Dribbble](https://images.openai.com/static-rsc-4/BCMrKkXhOIn3jPUL9_26odmCYuVoYBxG8hEOIyL8KeuDb9fjyKH-CEDWa4JzPt0vtV9_sk9gAue0XJQn_56r6L9U9UJFoRSJnM7rG8rONqFSOo4wZihgo35_MJiJyfxMKYfSnGGz6VSiq-f9wymABCjCXNGMCkIPIDB2oXBlK0o?purpose=inline)

**Dashboard**

Posts, resources and activity

[Best Poll Everywhere Alternatives in 2026: Free Polling Tool | DocToQuiz Blog](https://images.openai.com/static-rsc-4/aw7wzT1qyNhf19AblOq_MzazKilpv0rt3z4GSNw69cJU6cT41UrvnRNmRiHrXuJZWXQACfUZxuOCus8deP-9NIWKksuRak7g6UdIxDdz4I7LtQWMfosaCR5Y25HRdKI7gceNm2dSKw4hUz1Ct49LsOShNiU0tM_f81cVEmAEfFY?purpose=inline)

**Upload material**

PDF, PPT, DOCX and ZIP

We will create these modules:

| Module         | Functions                        |
| -------------- | -------------------------------- |
| Authentication | Register, login, logout          |
| Profile        | Edit user details                |
| Posts          | Create, edit, delete articles    |
| Categories     | AWS, Azure, DevOps, Java, Python |
| Uploads        | Upload files to S3               |
| Downloads      | Download using pre-signed URLs   |
| Search         | Search resources                 |
| Admin          | Manage users and content         |

### **Step 2.1 – Create the application structure**

```
mkdir app
mkdir app\models
mkdir app\routes
mkdir app\services
mkdir app\templates
mkdir app\static
mkdir app\static\css
mkdir app\static\js
mkdir tests
mkdir migrations
```

### **Step 2.2 – Database implementation**

We will use SQLAlchemy models for:

1. Users
2. Categories
3. Posts
4. Uploaded files
5. Downloads

Initially, use a local MySQL database in Docker for development. This lets us test the application without creating paid AWS resources.

Once the application works, migrate the database to Amazon RDS MySQL.

### **Step 2.3 – S3 integration**

Create a Python service named:

`app/services/s3_service.py`

This service will handle:

- Uploading files.
- Generating unique S3 object keys.
- Generating download pre-signed URLs.
- Deleting files when authorized.
- Handling S3 errors.

The S3 bucket will remain private.

## **6. Phase 3 – Create AWS infrastructure**

After local development and testing, we will deploy to AWS.

### **Step 3.1 – Create S3 bucket**

AWS Console → S3 → Create bucket.

Suggested bucket name:

`cloud-community-hub-storage-unique-id`

Settings:

| Setting          | Value                 |
| ---------------- | --------------------- |
| Region           | ap-south-1            |
| Bucket type      | General purpose       |
| Object ownership | Bucket owner enforced |
| Public access    | Block all             |
| Encryption       | SSE-S3                |
| Versioning       | Enabled               |

Do not enable public access.

### **Step 3.2 – Create RDS MySQL**

AWS Console → RDS → Create database.

Recommended development settings:

| Setting        | Value                                    |
| -------------- | ---------------------------------------- |
| Engine         | MySQL                                    |
| Template       | Free tier, if eligible                   |
| Instance       | db.t3.micro or db.t4g.micro, if eligible |
| Deployment     | Single AZ                                |
| Database name  | cloud_community                          |
| Public access  | No                                       |
| Storage        | Minimum eligible storage                 |
| Security group | Allow MySQL only from EC2                |

RDS instance eligibility depends on your account plan and current offer.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://aws.amazon.com\&sz=32)

Amazon Web Services+1



**Important:** RDS must not be directly accessible from the public internet. We will connect from EC2 through a security group reference.

### **Step 3.3 – Create EC2 IAM role**

Create an IAM role:

`CloudCommunityEC2Role`

Attach a restricted policy allowing only the required S3 operations on your bucket.

Example policy structure:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

We'll add `s3:ListBucket` only if the application needs it.

### **Step 3.4 – Launch EC2**

AWS Console → EC2 → Launch instance.

| Setting        | Value                     |
| -------------- | ------------------------- |
| Name           | CloudCommunityServer      |
| AMI            | Amazon Linux              |
| Instance       | Free-tier-eligible micro  |
| Key pair       | Create new                |
| Storage        | Small eligible gp3 volume |
| IAM role       | CloudCommunityEC2Role     |
| Security group | CloudCommunitySG          |

Security group:

| Port | Source       | Purpose         |
| ---- | ------------ | --------------- |
| 22   | Your IP only | SSH             |
| 80   | 0.0.0.0/0    | HTTP web access |
| 443  | 0.0.0.0/0    | HTTPS           |

Do not expose ports 3306 or 5000 publicly.

AWS EC2's current eligibility depends on the account's Free Tier program and instance type.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic Compute Cloud+1



## **7. Phase 4 – Deploy application using Docker**

Once the EC2 instance is running:

Connect using SSH from PowerShell:

```
ssh -i "cloud-community.pem" ec2-user@YOUR_EC2_PUBLIC_IP
```

Install Docker:

```
sudo dnf update -y
sudo dnf install docker git -y
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ec2-user
```

Reconnect to the instance after adding the Docker group.

Clone the GitHub repository:

```
git clone YOUR_GITHUB_REPOSITORY
cd cloud-community-hub
```

Build Docker image:

```
docker build -t cloud-community-hub .
```

Run application:

```
docker run -d \
  --name cloud-community \
  -p 80:8000 \
  --restart unless-stopped \
  cloud-community-hub
```

We will configure environment variables and database connectivity securely before running the actual production-style container.

## **8. Phase 5 – Convert it into a complete DevOps project**

This is where the project becomes particularly valuable for your AWS DevOps portfolio.

**Target DevOps architecture**

**Developer**

Pushes code to GitHub

**GitHub Repository**

Source code and version control

**GitHub Actions CI/CD**

1

Code checkout

2

Run Pytest

3

Build Docker image

4

Security and dependency scanning

5

Deploy using AWS Systems Manager

**Amazon EC2**

Docker container running the new version

### **DevOps implementation roadmap**

| Phase | Tool / AWS service  | Objective                        |
| ----- | ------------------- | -------------------------------- |
| 1     | Git / GitHub        | Version control                  |
| 2     | Docker              | Containerization                 |
| 3     | GitHub Actions      | CI/CD                            |
| 4     | Terraform           | Infrastructure as Code           |
| 5     | AWS Systems Manager | Secure deployment                |
| 6     | CloudWatch          | Monitoring and alerting          |
| 7     | SonarQube           | Code quality                     |
| 8     | Trivy               | Container vulnerability scanning |
| 9     | Checkov             | Terraform security scanning      |
| 10    | AWS Backup          | Recovery strategy                |

### **Environments we will eventually create**

- Development
- QA
- Production

Initially, we will deploy only Development to avoid unnecessary AWS expenses.

### **What you will learn through this project**

- How a real application connects to EC2, S3, and RDS.
- How to create reusable Terraform modules.
- How to create secure IAM policies.
- How to automate application deployment.
- How to manage application configuration and secrets.
- How to monitor AWS infrastructure.
- How to implement CI/CD pipelines.
- How to troubleshoot production-style deployment failures.

## **9. Project implementation checklist**

Here is the order we will follow.

**Implementation progress**

# **0/15**

**Preparation**

AWS account security and billing checks

Install Python, Git, Docker and AWS CLI

**Application**

Create Flask project structure

Implement registration and login

Implement MySQL models and migrations

Implement posts, categories and search

**AWS integration**

Implement S3 upload and download

Create private S3 bucket

Create RDS MySQL

**AWS deployment**

Launch EC2 and attach IAM role

Deploy application using Docker

Configure HTTPS and CloudWatch

**DevOps**

Create Terraform modules

Build GitHub Actions CI/CD pipeline

Add security scanning and monitoring

## **10. Let's start implementation: I need two details**

Before I give you the first complete source-code package and AWS console instructions, I need to confirm your AWS account eligibility and local setup.

**1. When did you create your AWS account?**

Before July 15, 2025

On or after July 15, 2025

I am not sure

**2. Is Docker Desktop installed on your Windows machine?**

Yes, installed and running

No, not installed

**3. Which AWS region should we use?**

Mumbai – ap-south-1 (Recommended)

North Virginia – us-east-1

Start Stage 1 – Build Application

**Our first deliverable:** A fully working local Cloud Community Hub application with registration, authentication, dashboard, technical posts, and database integration. Then we will connect it to AWS S3, RDS, and EC2 one step at a time.
