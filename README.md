icacls "linc.pem" /inheritance:r
icacls "linc.pem" /remove "PAVILION-14\CodexSandboxUsers"
icacls "linc.pem" /grant:r "%USERNAME%:R"
icacls "linc.pem"
ssh -i "linc.pem" ec2-user@3.109.155.133


# Immersion_Cloud

# AWS Cloud Services

This repository contains basic AWS cloud services concepts and configurations including:

## Services Covered

### VPC (Virtual Private Cloud)
- Created a custom VPC
- Configured networking for AWS resources
- Managed route tables and security groups

### Subnets
- Created Public and Private Subnets
- Configured subnet CIDR ranges
- Associated subnets with route tables

### EC2 (Elastic Compute Cloud)
- Launched EC2 instances
- Connected using SSH
- Managed security groups and key pairs

### EKS (Elastic Kubernetes Service)
- Created an EKS cluster
- Added worker nodes
- Deployed containerized applications using Kubernetes

## Technologies Used
- AWS VPC
- AWS EC2
- AWS EKS
- Kubernetes
- AWS CLI

## Learning Objectives
- Understand AWS networking fundamentals
- Deploy virtual machines on AWS
- Learn container orchestration with Kubernetes
- Explore cloud infrastructure management

## Author
Saksham Sharma





















# ==================================================
# JENKINS INSTALLATION
# ==================================================

sudo dnf update -y

sudo dnf install java-21-amazon-corretto -y

java -version

sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo

sudo rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key

sudo dnf install jenkins -y

sudo dnf install git -y

# Configure Jenkins port 8081

sudo mkdir -p /etc/systemd/system/jenkins.service.d

printf '[Service]\nEnvironment="JENKINS_PORT=8081"\n' | sudo tee /etc/systemd/system/jenkins.service.d/override.conf

sudo systemctl daemon-reload

sudo systemctl enable jenkins

sudo systemctl start jenkins

sudo systemctl status jenkins

# Press q to exit status

sudo ss -lntp | grep 8081

sudo cat /var/lib/jenkins/secrets/initialAdminPassword

# Open http://EC2-PUBLIC-IP:8081
# Install suggested plugins
# Create administrator account


# ==================================================
# Q1: JENKINS PIPELINE - BUILD AND TEST (5 MARKS)
# ==================================================

# Create GitHub repository: GLA-Saksham-Portal

# Create index.html and Jenkinsfile in GitHub

# Jenkins Dashboard > New Item > Pipeline
# Enter name: GLA-Saksham-Portal
# Definition: Pipeline script from SCM
# SCM: Git
# Repository URL: Your GitHub repository URL
# Branch Specifier: */main
# Script Path: Jenkinsfile
# Apply > Save > Build Now

# Verify Checkout, Build, Test and SUCCESS

# Take screenshots


# ==================================================
# Q2: DOCKERFILE AND IMAGE BUILDING (5 MARKS)
# ==================================================

sudo dnf install docker -y

sudo systemctl start docker

sudo systemctl enable docker

docker --version

sudo usermod -aG docker ec2-user

newgrp docker

docker ps

mkdir -p ~/GLA-Saksham-Portal

cd ~/GLA-Saksham-Portal

nano index.html

# Paste index.html content
# Ctrl+O > Enter > Ctrl+X

nano Dockerfile

# Paste Dockerfile content
# Ctrl+O > Enter > Ctrl+X

ls

cat Dockerfile

docker build -t gla-saksham-portal .

docker images


# ==================================================
# Q3: DOCKER CONTAINER MANAGEMENT (10 MARKS)
# ==================================================

docker run -d --name gla-portal-container -p 8080:80 gla-saksham-portal

docker ps

curl http://localhost:8080

# Open http://EC2-PUBLIC-IP:8080
# Take browser screenshot before stopping container

docker ps

docker stop gla-portal-container

docker ps -a

docker rm gla-portal-container

docker ps -a

docker images

# Do not delete the Docker image


# ==================================================
# Q4: DOCKER NETWORKING (5 MARKS)
# ==================================================

docker network create gla-network

docker network ls

docker run -dit --name gla-web --network gla-network nginx

docker run -dit --name gla-client --network gla-network busybox sh

docker ps

docker network inspect gla-network

docker exec gla-client ping -c 4 gla-web

docker exec gla-client wget -qO- http://gla-web

# Take screenshots of successful communication


# ==================================================
# Q5: KUBERNETES DEPLOYMENT (10 MARKS)
# ==================================================

# Check EC2 resources

free -h

nproc

df -h

docker --version

docker ps

docker images

# Do not stop Jenkins or previous Docker containers

# Install Minikube using RPM

cd ~

curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-latest.x86_64.rpm

sudo rpm -Uvh minikube-latest.x86_64.rpm

minikube version

# Configure Minikube Docker driver

minikube config set driver docker

# Start Minikube

minikube start --driver=docker --cpus=2 --memory=3072 --disk-size=20g

minikube status

minikube kubectl -- get nodes

# Configure kubectl alias

echo 'alias kubectl="minikube kubectl --"' >> ~/.bashrc

source ~/.bashrc

kubectl get nodes

kubectl cluster-info

# Load previously created Docker image

docker images

minikube image load gla-saksham-portal:latest

minikube image ls

# Create Kubernetes deployment

cd ~/GLA-Saksham-Portal

nano deployment.yaml

# Paste deployment.yaml content
# Ctrl+O > Enter > Ctrl+X

cat deployment.yaml

kubectl apply -f deployment.yaml

kubectl rollout status deployment/gla-portal-deployment

kubectl get deployments

kubectl get pods

kubectl get replicasets

kubectl describe deployment gla-portal-deployment

# Automatically describe the first application pod

kubectl describe pod $(kubectl get pods -l app=gla-portal-deployment -o jsonpath='{.items[0].metadata.name}')

# Verify that both pods are Running
# Verify deployment shows 2/2 READY
# Take screenshots


# ==================================================
# Q6: KUBERNETES SERVICE AND ACCESS (5 MARKS)
# ==================================================

nano service.yaml

# Paste service.yaml content
# Ctrl+O > Enter > Ctrl+X

cat service.yaml

kubectl apply -f service.yaml

kubectl get services

kubectl describe service gla-portal-service

kubectl get endpoints gla-portal-service

# Get Minikube service URL

minikube service gla-portal-service --url

# Automatically test assigned NodePort

curl $(minikube service gla-portal-service --url)

# Port forwarding on port 8082

kubectl port-forward --address 0.0.0.0 service/gla-portal-service 8082:80

# KEEP TERMINAL RUNNING
# DO NOT PRESS CTRL+C

# Open http://EC2-PUBLIC-IP:8082

# Take final browser screenshot


# ==================================================
# COMPLETE ASSIGNMENT - 40 MARKS
# ==================================================

# COMPLETE ASSIGNMENT
# ==================================================








<!DOCTYPE html>
<html>
<head>
    <title>GLA Student Portal</title>
</head>
<body>
    <h1>Welcome to GLA University</h1>
    <h2>Student Portal</h2>
    <p>Name: Saksham Sharma</p>
    <p>Roll Number: 241501895</p>
</body>
</html>







pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mkdir -p build'
                sh 'cp index.html build/'
                echo 'Build Successful'
            }
        }

        stage('Test') {
            steps {
                sh 'test -f build/index.html'
                sh 'grep -q "Student Portal" build/index.html'
                echo 'Test Successful'
            }
        }
    }
}





FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80







apiVersion: apps/v1
kind: Deployment
metadata:
  name: gla-portal-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: gla-portal-deployment
  template:
    metadata:
      labels:
        app: gla-portal-deployment
    spec:
      containers:
        - name: student-portal
          image: gla-saksham-portal:latest
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 80







apiVersion: v1
kind: Service
metadata:
  name: gla-portal-service
spec:
  type: NodePort
  selector:
    app: gla-portal-deployment
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80





































      # ==========================================================
# CLOUD ARCHITECTURE LAB - END TERM PRACTICAL
# TOPIC: AMAZON EBS AND AMAZON EFS
# ==========================================================


# ==========================================================
# STEP 1: AWS LOGIN AND REGION SELECTION
# ==========================================================

# Login to AWS Management Console.
# Select Mumbai (ap-south-1) or region specified by faculty.
# Do not change the region during the practical.


# ==========================================================
# STEP 2: VPC VERIFICATION
# ==========================================================

# AWS Console -> VPC -> Your VPCs
# Check whether Default VPC exists.
# Use Default VPC.
# No need to create separate VPC unless instructed.


# ==========================================================
# STEP 3: EC2 INSTANCE CREATION
# ==========================================================

# AWS Console -> EC2 -> Instances -> Launch instances

# Name: GLA-Saksham-EC2
# AMI: Amazon Linux 2023
# Instance Type: t2.micro or as instructed
# Key Pair: boat or create a new key pair

# NETWORK SETTINGS:

# VPC: Default VPC
# Subnet: Select public subnet
# Auto-assign Public IP: Enable

# Create Security Group:
# Name: GLA-Saksham-EC2-SG
# Description: Allow SSH access

# Inbound Rule:
# Type: SSH
# Protocol: TCP
# Port: 22
# Source: My IP

# Outbound Rule: Allow all traffic

# Storage: Keep default root storage

# Required Tags:
# Name = Saksham-Practice
# Roll Number = 241501895

# Follow faculty's naming instructions if Name tag conflicts.

# Click Launch Instance.
# Verify instance is Running and ready for SSH.

# NOTE DOWN THE FOLLOWING:

# 1. Instance ID
# 2. Public IPv4 Address
# 3. Availability Zone
# 4. VPC ID
# 5. Subnet ID
# 6. EC2 Security Group ID

# TAKE SCREENSHOT: EC2 instance details.


# ==========================================================
# Q1: EC2 INSTANCE VERIFICATION
# ==========================================================

# Open Windows CMD.

# Execute in Windows CMD:
# cd downloads
# ssh -i "boat.pem" ec2-user@PUBLIC-IP

# Replace PUBLIC-IP with actual EC2 public IP.
# Type yes if asked to confirm host authenticity.

# Once connected, execute the following Linux commands:

cat /etc/os-release

hostname

lsblk

lsblk -f

df -h

df -hT

# TAKE SCREENSHOT: Complete terminal output.
# Keep SSH terminal open.


# ==========================================================
# Q2: EBS VOLUME CREATION AND ATTACHMENT
# ==========================================================

# Switch back to AWS Console.

# EC2 -> Elastic Block Store -> Volumes
# Click Create Volume.

# Volume Type: General Purpose SSD (gp3)
# Size: 5 GiB or as instructed
# IOPS: Default
# Throughput: Default
# Availability Zone: SAME AS EC2
# Snapshot: None
# Name: GLA-Saksham-EBS

# Required Tags:
# Name = Saksham-Practice
# Roll Number = 241501895

# Click Create Volume.

# TAKE SCREENSHOT: EBS volume configuration.

# Select newly created EBS volume.
# Actions -> Attach Volume
# Select your running EC2 instance.
# Keep suggested device name.
# Click Attach Volume.

# Verify volume state becomes In-use.

# TAKE SCREENSHOT: Volume state and attachment details.

# Return to SSH terminal.

lsblk

lsblk -f

lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,SERIAL

# Identify newly attached disk.
# Example: xvdb, xvdf or nvme1n1
# Do not assume that device name will always be xvdb.


# ==========================================================
# Q3: EBS LINUX CONFIGURATION AND DATA STORAGE
# ==========================================================

# IMPORTANT:
# NEVER FORMAT THE ROOT VOLUME.
# Replace xvdb below with your actual new disk name.
# Execute formatting commands separately.

# Check whether new disk contains a filesystem.

sudo file -s /dev/xvdb

# Expected output for a new blank disk:
# /dev/xvdb: data

# Format ONLY after confirming it is the new empty disk.

sudo mkfs -t ext4 /dev/xvdb

# TAKE SCREENSHOT: Successful filesystem creation.

# Verify filesystem.

lsblk -f

# Create mount directory.

sudo mkdir -p /data/student-portal

# Mount EBS volume.

sudo mount /dev/xvdb /data/student-portal

# Verify successful mounting.

lsblk

df -h

mountpoint /data/student-portal

# Create student record only if mounting is successful.

sudo nano /data/student-portal/student-record.txt

# Write the following inside nano:

# Student Name: Saksham Sharma
# University Roll Number: 241501895
# Course Name: Cloud Architecture Lab
# Storage Type: Amazon EBS

# Save file:
# Ctrl + O -> Enter -> Ctrl + X

# Verify file and storage.

cat /data/student-portal/student-record.txt

ls -l /data/student-portal

lsblk -f

df -h

df -hT

# TAKE SCREENSHOT: EBS mounting and student record.

# EBS PORTION COMPLETED.


# ==========================================================
# Q4: EFS SECURITY GROUP CREATION
# ==========================================================

# Switch back to AWS Console.

# EC2 -> Security Groups -> Create Security Group

# Name: GLA-Saksham-EFS-SG
# Description: Allow NFS traffic from EC2
# VPC: SAME AS EC2

# Add Inbound Rule:

# Type: NFS
# Protocol: TCP
# Port: 2049
# Source Type: Custom
# Source: SELECT YOUR EC2 SECURITY GROUP ID

# IMPORTANT:
# Source must be EC2 security group ID.
# Do not select My IP.
# Do not select Anywhere.

# Outbound Rules: Keep default.

# Apply required tags where applicable.

# Click Create Security Group.

# TAKE SCREENSHOT: EFS security group inbound rule.


# ==========================================================
# Q4: EFS FILE SYSTEM CREATION
# ==========================================================

# AWS Console -> EFS -> File Systems
# Click Create File System -> Customize

# FILE SYSTEM SETTINGS:

# Name: GLA-Saksham-EFS
# File System Type: Regional
# Encryption: Enabled
# Performance Mode: General Purpose
# Throughput Mode: Default or as instructed
# Lifecycle Management: Default

# Required Tags:
# Name = Saksham-Practice
# Roll Number = 241501895

# Click Next.

# NETWORK ACCESS SETTINGS:

# VPC: SAME AS EC2

# Availability Zone: SAME AS EC2
# Subnet ID: Select subnet matching EC2
# IP Address Type: IPv4
# IPv4 Address: Leave empty for automatic assignment

# Remove default security group from mount target.
# Select GLA-Saksham-EFS-SG.

# For single EC2 practical:
# Other Availability Zone mount targets are optional.
# If retained, configure appropriate security groups.

# Click Next.
# Keep file system policy default unless instructed.
# Click Next -> Review -> Create.

# Open newly created EFS.

# Verify File System State: Available

# Open Network tab.

# Verify:
# 1. Correct VPC
# 2. Correct Availability Zone
# 3. Correct Subnet
# 4. Correct EFS Security Group
# 5. Mount Target State: Available

# DO NOT MOUNT WHILE MOUNT TARGET IS CREATING.

# Copy EFS File System ID (fs-xxxxxxxxxxxxxxxxx).
# Note down Mount Target Private IP.

# TAKE SCREENSHOT: EFS file system details.
# TAKE SCREENSHOT: EFS network and mount target.


# ==========================================================
# Q5: EFS MOUNTING AND SHARED FILE VERIFICATION
# ==========================================================

# Return to EC2 SSH terminal.

# Install EFS mounting utility.

sudo dnf install -y amazon-efs-utils

# Verify installation.

rpm -q amazon-efs-utils

# TAKE SCREENSHOT: Successful utility installation.

# Create mount directory.

sudo mkdir -p /mnt/gla-efs

# Mount EFS using TLS.
# Replace placeholder with actual EFS file system ID.

sudo mount -t efs -o tls fs-xxxxxxxxxxxxxxxxx:/ /mnt/gla-efs

# Verify successful mounting.

df -hT

mount | grep gla-efs

mountpoint /mnt/gla-efs

# Expected:
# Filesystem Type: nfs4
# Mount Point: /mnt/gla-efs
# 127.0.0.1:/ is normal when using TLS.

# Create shared file ONLY after successful mounting.

sudo nano /mnt/gla-efs/shared-data.txt

# Write the following inside nano:

# Welcome to GLA University - Shared EFS Storage

# Save file:
# Ctrl + O -> Enter -> Ctrl + X

# Verify shared file.

cat /mnt/gla-efs/shared-data.txt

ls -l /mnt/gla-efs

df -hT

mount | grep gla-efs

# TAKE SCREENSHOT: EFS mounting and shared file.

# EFS PORTION COMPLETED.


# ==========================================================
# Q6: FINAL STORAGE VALIDATION
# ==========================================================

# Display operating system information.

cat /etc/os-release

hostname

# Display block devices.

lsblk

# Display filesystem information.

lsblk -f

# Display disk usage.

df -h

df -hT

# Verify EBS mount.

mountpoint /data/student-portal

# Verify EFS mount.

mountpoint /mnt/gla-efs

# Display EBS student record.

cat /data/student-portal/student-record.txt

# Display EFS shared file.

cat /mnt/gla-efs/shared-data.txt

# Display directory contents.

ls -l /data/student-portal

ls -l /mnt/gla-efs

# Display both mount points.

mount | grep -E 'student-portal|gla-efs'

# TAKE SCREENSHOT: Final combined terminal output.

# Show faculty:
# EC2: Running
# EBS: In-use
# EBS Filesystem: ext4
# EBS Mount: /data/student-portal
# EFS: Available
# EFS Filesystem: nfs4
# EFS Mount: /mnt/gla-efs
# Both files successfully created.


# ==========================================================
# OPTIONAL: EFS TROUBLESHOOTING
# EXECUTE ONLY IF EFS MOUNTING FAILS
# ==========================================================

# Check EFS security group:
# Inbound: NFS
# Protocol: TCP
# Port: 2049
# Source: EC2 Security Group ID

# Verify EFS security group is actually attached
# to the EFS mount target.

# Verify EC2 outbound allows NFS traffic.

# Verify mount target status is Available.

# Check DNS resolution.
# Replace filesystem ID and region.

# getent hosts fs-xxxxxxxxxxxxxxxxx.efs.ap-south-1.amazonaws.com

# Check NFS port connectivity.
# Replace MOUNT-TARGET-IP with actual private IP.

# timeout 5 bash -c 'echo > /dev/tcp/MOUNT-TARGET-IP/2049' && echo "CONNECTED" || echo "FAILED"

# If CONNECTED, retry EFS mounting.

# sudo mount -t efs -o tls fs-xxxxxxxxxxxxxxxxx:/ /mnt/gla-efs

# Verify again.

# df -hT
# mount | grep gla-efs


# ==========================================================
# SUBMISSION CHECKLIST
# ==========================================================

# 1. Student name and roll number.
# 2. AWS Region and EC2 instance details.
# 3. EC2 verification screenshot.
# 4. EBS creation screenshot.
# 5. EBS attachment screenshot.
# 6. EBS filesystem creation screenshot.
# 7. EBS mounting and file screenshot.
# 8. EFS security group screenshot.
# 9. EFS creation screenshot.
# 10. EFS mount target screenshot.
# 11. EFS utility installation screenshot.
# 12. EFS mounting and file screenshot.
# 13. Final storage validation screenshot.
# 14. Brief comparison between EBS and EFS.

# Do not delete resources before faculty verification.


# ==========================================================
# END OF PRACTICAL
# ==========================================================


