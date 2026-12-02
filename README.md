# **Cloud Community Website – AWS Full-Stack Project**

Let's build an industry-level **Cloud Community Portal** where students, freshers, IT professionals, and cloud engineers can register, share technical knowledge, upload study materials, and download resources.

The entire application will be hosted on AWS:

- **Application server:** Amazon EC2
- **Database:** Amazon RDS for MySQL
- **File storage:** Amazon S3
- **Application:** Python Flask
- **Containerization:** Docker
- **Authentication:** Secure registration and login
- **Deployment:** Docker on EC2
- **Security:** IAM Roles, Security Groups, HTTPS, and S3 private access

This will be a practical AWS project that you can build from scratch and later extend with Terraform, CI/CD, monitoring, and DevOps automation.

## **1. Project overview**

[Increase collaboration and securely share cloud knowledge with AWS re:Post Private - The NAS Guy](https://images.openai.com/static-rsc-4/l3FYVgXx2mfUf39fZg4XQVFydXbkVedAh03YIfxJC0U2XjUA95hdY175Mca2HT_HSt6cQnb3IEFMXoxvpVBIah_Zk-HkMtijqbm8AokGv8TmHC8Uv5PC-3nXO4HtlJkHP2x48YR1pYolb_1KLtAVMyUOouHOYsZ1l_AlEGKprHU?purpose=inline)

[thenasguy.com](https://www.thenasguy.com/2023/11/26/increase-collaboration-and-securely-share-cloud-knowledge-with-aws-repost-private/?utm_source=chatgpt.com)

**Project name: Cloud Community Hub**

A centralized platform for sharing cloud computing knowledge, technical documents, tutorials, interview preparation materials, and other educational resources.

### **Main functionality**

| Module            | Functionality                                 |
| ----------------- | --------------------------------------------- |
| User registration | Students and professionals can register       |
| Login             | Secure authentication                         |
| User profile      | Name, email, skills, experience, role         |
| Upload material   | PDF, DOCX, PPTX, ZIP, images, etc.            |
| Categories        | AWS, Azure, DevOps, Java, Python, Kubernetes  |
| Download material | Registered users can download resources       |
| Search            | Search by title, category, or technology      |
| Dashboard         | View uploads, downloads, and recent materials |
| Admin panel       | Manage users, posts, and uploaded content     |
| Community posts   | Share technical information and tutorials     |

## **2. AWS architecture**

This is the architecture I recommend for the first production-style version.

**Students / IT Professionals**

Access through browser or mobile browser

**Internet / HTTPS**

Domain name and TLS certificate

**Amazon EC2**\
**Docker + Flask Application**

Registration, login, upload, search, download, admin

**Amazon RDS**

MySQL database

Users, profiles, posts, categories, file metadata

**Amazon S3**

File storage

PDFs, documents, presentations, images and ZIP files

**IAM EC2 Instance Role**

Secure access to S3 without storing AWS access keys on EC2

### **AWS services and their responsibilities**

| AWS service     | Purpose                                              |
| --------------- | ---------------------------------------------------- |
| EC2             | Hosts the Flask application                          |
| RDS MySQL       | Stores application data                              |
| S3              | Stores all uploaded files                            |
| IAM             | Controls application permissions                     |
| VPC             | Network isolation                                    |
| Security Groups | Controls inbound/outbound traffic                    |
| CloudWatch      | Application and infrastructure monitoring            |
| Route 53        | Domain management (optional)                         |
| ACM             | SSL/TLS certificates with a supported HTTPS endpoint |
| AWS Backup      | Database backup strategy                             |

**Important design decision:** Actual documents will never be stored inside MySQL. MySQL will store only their metadata and S3 object keys. The files themselves will be stored in S3.

## **3. Application workflow**

[Building a Secure File Upload System with AWS S3 Pre-signed URLs, React, and Node.js | by Vaibhavi Hole | Medium](https://images.openai.com/static-rsc-4/WEcdqIWRwA1gxs7RuhMHi9EfVf-lCsqEMPJbZpnPNkECOjGZiWyeewhkvpkqx0RiOxbgjg8uXe55qWfFMJNfids2vPgWjA6gdh2DTuqutXdTOlnI083211lCGgQ69kAh9xZ3YDxaWOO1BQAs8jsUD2apt-PCAqpICNCuixsPob4?purpose=inline)

[medium.com](https://medium.com/%40Vaibhavihole31/building-a-secure-file-upload-system-with-aws-s3-pre-signed-urls-react-and-node-js-b96be127298e?utm_source=chatgpt.com)

For example, a student uploads an AWS Solutions Architect PDF.

1. User registers on the website.
2. User logs in.
3. User opens Upload Study Material.
4. User enters the title, description, and category.
5. User selects a PDF file.
6. Flask validates the user and file.
7. Flask uploads the file to a private S3 bucket using the EC2 IAM role.
8. Flask saves the file metadata and S3 key in RDS MySQL.
9. The resource becomes available in the community library.
10. Other authenticated users can download it through a time-limited pre-signed S3 URL.

This approach avoids exposing the S3 bucket publicly.

## **4. Database design – Amazon RDS MySQL**

We will create a database named `cloud_community`.

The initial database will have these tables:

### **Table 1: users**

Stores registration information.

| Column           | Data type            |
| ---------------- | -------------------- |
| id               | BIGINT (Primary Key) |
| full_name        | VARCHAR(150)         |
| email            | VARCHAR(150), UNIQUE |
| password_hash    | VARCHAR(255)         |
| phone            | VARCHAR(20)          |
| user_type        | VARCHAR(30)          |
| skills           | TEXT                 |
| experience_years | INT                  |
| created_at       | DATETIME             |
| is_active        | BOOLEAN              |

### **Table 2: categories**

Stores technical categories.

| id | category_name |
| -- | ------------- |
| 1  | AWS           |
| 2  | Azure         |
| 3  | DevOps        |
| 4  | Kubernetes    |
| 5  | Java          |
| 6  | Python        |
| 7  | Terraform     |

### **Table 3: posts**

Stores technical posts and articles.

| Column      | Purpose       |
| ----------- | ------------- |
| id          | Post ID       |
| user_id     | Author        |
| category_id | Category      |
| title       | Post title    |
| description | Post content  |
| created_at  | Creation date |

### **Table 4: uploaded_files**

Stores file metadata, not actual file contents.

| Column     | Purpose              |
| ---------- | -------------------- |
| id         | File ID              |
| user_id    | Uploaded by          |
| post_id    | Related post         |
| file_name  | Original file name   |
| s3_bucket  | S3 bucket name       |
| s3_key     | S3 object key        |
| file_type  | PDF, DOCX, ZIP, etc. |
| file_size  | File size            |
| created_at | Upload date          |

### **Table 5: downloads**

Tracks resource downloads.

| Column        | Purpose            |
| ------------- | ------------------ |
| id            | Download ID        |
| user_id       | Downloaded by      |
| file_id       | Downloaded file    |
| downloaded_at | Download timestamp |

Relationships:

- One user can create multiple posts.
- One user can upload multiple files.
- One category can contain multiple posts.
- One post can contain multiple uploaded files.
- Multiple users can download the same file.

## **5. S3 bucket structure**

Create one private S3 bucket, for example:

**cloud-community-storage**

Private

**users/**

User profile pictures

**study-materials/**

PDFs, DOCX, PPTX

**tutorials/**

Technical tutorials

**interview-preparation/**

Interview resources

**images/**

Community images

**attachments/**

Other permitted files

Recommended S3 security:

- Block all public access.
- Enable server-side encryption (SSE-S3 or SSE-KMS).
- Enable bucket versioning.
- Configure lifecycle policies if needed.
- Use pre-signed URLs for downloads.
- Give the EC2 instance role only the necessary bucket permissions.

## **6. Application technology stack**

| Component         | Technology                       |
| ----------------- | -------------------------------- |
| Frontend          | HTML, CSS, Bootstrap, JavaScript |
| Backend           | Python Flask                     |
| Database          | AWS RDS MySQL                    |
| ORM               | SQLAlchemy                       |
| Authentication    | Flask-Login                      |
| Password security | Werkzeug password hashing        |
| File storage      | AWS S3                           |
| AWS integration   | Boto3                            |
| Web server        | Gunicorn                         |
| Container         | Docker                           |
| Hosting           | Amazon EC2 Linux                 |
| Testing           | Pytest                           |
| Source control    | GitHub                           |

## **7. Project folder structure**

We will maintain a modular, maintainable structure instead of writing everything inside one Python file.

```
cloud-community-hub/
│
├── app/
│   ├── __init__.py
│   ├── config.py
│   │
│   ├── models/
│   │   ├── user.py
│   │   ├── post.py
│   │   ├── category.py
│   │   └── uploaded_file.py
│   │
│   ├── routes/
│   │   ├── auth.py
│   │   ├── dashboard.py
│   │   ├── posts.py
│   │   ├── uploads.py
│   │   └── admin.py
│   │
│   ├── services/
│   │   ├── s3_service.py
│   │   └── file_service.py
│   │
│   ├── templates/
│   │   ├── base.html
│   │   ├── index.html
│   │   ├── register.html
│   │   ├── login.html
│   │   ├── dashboard.html
│   │   ├── upload.html
│   │   └── materials.html
│   │
│   └── static/
│       ├── css/
│       ├── js/
│       └── images/
│
├── tests/
│   ├── test_auth.py
│   ├── test_upload.py
│   └── test_posts.py
│
├── migrations/
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .env.example
├── .gitignore
└── run.py
```

## **8. AWS infrastructure deployment**

We will build the infrastructure in the following order.

1. **Create VPC and networking**

   Create a VPC, public subnet for EC2, private subnets for RDS, internet connectivity, and appropriate routing.
2. **Create Amazon RDS MySQL**

   Deploy MySQL in private subnets. Allow database access only from the EC2 security group.
3. **Create S3 bucket**

   Create a private bucket with encryption, versioning, and public access blocked.
4. **Configure IAM role**

   Attach an EC2 instance profile with restricted S3 permissions.
5. **Launch EC2 instance**

   Install Docker and Git, configure the instance, and prepare the application environment.
6. **Deploy Flask application**

   Clone the GitHub repository, build the Docker image, and start the application.
7. **Connect all AWS services**

   Test EC2-to-RDS connectivity and EC2-to-S3 uploads/downloads.
8. **Configure monitoring and HTTPS**

   Configure CloudWatch logs, alarms, and a secure HTTPS endpoint.

## **9. Security architecture – important for a real-world project**

| Area              | Security implementation                       |
| ----------------- | --------------------------------------------- |
| Passwords         | Hashed passwords; never store plain text      |
| Authentication    | Session-based authentication                  |
| S3                | Private bucket and pre-signed URLs            |
| Database          | Private subnet, restricted security group     |
| EC2               | IAM instance profile                          |
| Secrets           | AWS Secrets Manager                           |
| Upload validation | Extension, MIME type, size and malware checks |
| HTTPS             | TLS certificate                               |
| Authorization     | Role-based access for users and admins        |
| Audit             | CloudTrail and application audit logs         |

One additional recommendation: uploaded documents should be treated as untrusted files. We should implement malware scanning and file-size limits before making them available to other users.

## **10. Future DevOps enhancements**

Once the application is working, we can turn it into a complete AWS DevOps portfolio project.

| Phase    | Enhancement                                          |
| -------- | ---------------------------------------------------- |
| Phase 1  | Manual AWS infrastructure and application deployment |
| Phase 2  | Docker containerization                              |
| Phase 3  | Terraform infrastructure as code                     |
| Phase 4  | GitHub Actions CI/CD                                 |
| Phase 5  | Automated EC2 deployment                             |
| Phase 6  | CloudWatch monitoring and alerts                     |
| Phase 7  | AWS WAF and enhanced security                        |
| Phase 8  | Auto Scaling and Application Load Balancer           |
| Phase 9  | Backup, recovery and disaster recovery               |
| Phase 10 | Multi-environment deployment (Dev, QA, Prod)         |

This gives you an application-development project as well as practical AWS infrastructure and DevOps experience.

## **11. Estimated AWS monthly cost**

For an initial learning/development environment in AWS Mumbai (`ap-south-1`), approximate planning ranges:

| Service                          | Estimated monthly cost |
| -------------------------------- | ---------------------- |
| EC2 small instance               | $8–15                  |
| RDS MySQL small instance         | $15–30                 |
| S3 storage (10 GB)               | $0.25–1                |
| CloudWatch                       | $1–5                   |
| Data transfer and other services | Variable               |
| **Estimated total**              | **$25–55+**            |

These are planning estimates, not live AWS quotations. Actual costs depend on instance sizes, uptime, storage, backups, and traffic. Remember to delete unused resources after testing.

## **12. How I suggest we build this project**

I recommend building it in six practical stages:

- Stage 1 – Create the complete Flask application with registration, login, and dashboard.
- Stage 2 – Integrate AWS RDS MySQL and create all database tables.
- Stage 3 – Integrate S3 upload and download functionality.
- Stage 4 – Dockerize the application and deploy it on EC2.
- Stage 5 – Configure security, monitoring, and HTTPS.
- Stage 6 – Automate everything using Terraform and GitHub Actions.

**My recommendation:** Start with a working application and deploy it manually on AWS first. Then automate the same infrastructure using Terraform. This will help you understand both application development and real-world AWS DevOps.

I suggest we use Flask, Docker, RDS MySQL, and S3 for this implementation, consistent with the AWS community portal stack you've worked with before.&#x20;

**Next step:** I can build Stage 1 through Stage 4 as a complete runnable project, including every source-code file, SQL schema, Dockerfile, Windows PowerShell commands, AWS configuration, and testing instructions.
