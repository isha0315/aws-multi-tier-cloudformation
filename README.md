# AWS Multi-Tier Web Application Stack (CloudFormation)

An Infrastructure as Code (IaC) project that deploys a secure, multi-tier web application architecture on **AWS** using a single **AWS CloudFormation** YAML template.

---

## 🏗️ Architecture Overview

This template provisions an isolated Virtual Private Cloud (VPC) with separate public and private network tiers, following AWS security best practices:

```text
                        [ Internet ]
                              │
                    (Internet Gateway)
                              │
              ┌───────────────┴───────────────┐
              │       Public Subnet           │
              │       10.0.1.0/24             │
              │  ┌─────────────────────────┐  │
              │  │   EC2 Web Server        │  │
              │  │   (Apache / HTTP:80)    │  │
              │  │   SG: WebServerSG       │  │
              │  └────────────┬────────────┘  │
              └───────────────┼───────────────┘
                              │ MySQL (Port 3306)
                              │ (Allowed only from WebServerSG)
              ┌───────────────▼───────────────┐
              │   Private Subnets (2 AZs)     │
              │   10.0.2.0/24 & 10.0.3.0/24   │
              │  ┌─────────────────────────┐  │
              │  │   RDS MySQL Database    │  │
              │  │   (Not Publicly Access) │  │
              │  │   SG: DatabaseSG        │  │
              │  └─────────────────────────┘  │
              └───────────────────────────────┘
✨ Resources Provisioned
Component	AWS Resource	Configuration / Purpose
VPC	AWS::EC2::VPC	CIDR 10.0.0.0/16 with DNS support and hostnames enabled
Internet Gateway	AWS::EC2::InternetGateway	Connects the VPC to the public internet
Public Subnet	AWS::EC2::Subnet	CIDR 10.0.1.0/24 with auto-assign public IP enabled
Private Subnets (x2)	AWS::EC2::Subnet	CIDRs 10.0.2.0/24 & 10.0.3.0/24 across 2 Availability Zones (required by RDS)
Routing	RouteTable & Route	Directs 0.0.0.0/0 traffic from the public subnet to the Internet Gateway
Web Security Group	AWS::EC2::SecurityGroup	Allows inbound HTTP traffic on port 80 from 0.0.0.0/0
Database Security Group	AWS::EC2::SecurityGroup	Allows inbound MySQL traffic on port 3306 only from WebServerSG
Web Server	AWS::EC2::Instance	t3.micro running Amazon Linux 2023 + Apache (httpd) via UserData
DB Subnet Group	AWS::RDS::DBSubnetGroup	Groups the two private subnets for RDS placement
Database	AWS::RDS::DBInstance	MySQL db.t3.micro (20 GB storage), PubliclyAccessible: false
📋 Prerequisites
An active AWS Account
Basic permissions to create VPC, EC2, RDS, IAM/SSM lookups, and CloudFormation stacks
🚀 Deployment Steps
Download or clone this repository:
git clone [https://github.com/isha0315/aws-multi-tier-cloudformation.git](https://github.com/isha0315/aws-multi-tier-cloudformation.git)
cd aws-multi-tier-cloudformation
Open AWS CloudFormation:
Log in to the AWS Management Console and navigate to CloudFormation.
Click Create stack → With new resources (standard).
Upload the template:
Select Upload a template file.
Choose template.yaml and click Next.
Specify stack details:
Stack name: my-web-app-stack
Parameters → DBPassword: Enter a password (minimum 8 characters).
Click Next.
Configure stack options & deploy:
Leave the default options as they are and click Next.
Review the configuration and click Submit.
Wait for completion:
Stack creation takes approximately 5–10 minutes (mainly for RDS initialization).
Once complete, the stack status will change to CREATE_COMPLETE.
🔍 Verification & Outputs

After the stack reaches CREATE_COMPLETE, open the Outputs tab in CloudFormation:

WebsiteURL: Copy the link (ensure it starts with http://, not https://) and open it in a browser. You should see:
Yay! My Multi-Tier CloudFormation App Works!
DatabaseEndpoint: Displays the private endpoint address of your RDS MySQL instance (accessible only from resources inside the VPC using WebServerSG).
📂 Repository Structure
aws-multi-tier-cloudformation/
Copy path
template.yaml
 Complete CloudFormation template for VPC, EC2, and RDS
Copy path
README.md
 Project documentation and deployment guide
Copy path
🧹 Cleanup (Avoid Unnecessary Charges)

To delete all provisioned resources:

Go to AWS CloudFormation in the console.
Select my-web-app-stack.
Click Delete and confirm.

AWS will automatically tear down the EC2 instance, RDS database, security groups, subnets, and VPC.

👤 Author
GitHub: @isha0315
### How to save and push it:
1. Open **`README.md`** in VS Code (or create it if you don't have one locally).
2. Paste the content above and press **`Ctrl + S`** to save.
3. Run these commands in the VS Code terminal:
   ```bash
   git add README.md
   git commit -m "Add detailed README documentation"
   git push origin main
