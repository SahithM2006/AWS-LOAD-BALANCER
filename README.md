# AWS-LOAD-BALANCER
# EX 6B AWS LOAD BALANCER
## NAME: Levin Paul David
## REG NUMBER: 212224040170 

## AIM
To use Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale an AWS infrastructure.

## ALGORITHM
### Step 1: Create an AMI for Auto Scaling
Open the EC2 console, confirm that Web Server 1 is running (2/2 status checks passed), select the instance, and choose Actions → Image and templates → Create image. Name it "WebServerAMI" and create it. This AMI will be used to launch identical instances later.

### Step 2: Create a Target Group and Load Balancer
Create a Target Group named "LabGroup" (type: Instances, VPC: Lab VPC) without registering targets yet. Then create an Application Load Balancer named "LabELB" under Lab VPC, mapped to Public Subnet 1 and Public Subnet 2, using the Web Security Group, with the HTTP:80 listener forwarding to LabGroup.

### Step 3: Create a Launch Template and Auto Scaling Group
Create a Launch Template named "LabConfig" using the WebServerAMI, instance type t2.micro, key pair "vockey", the Web Security Group, and Detailed CloudWatch monitoring enabled. Using this template, create an Auto Scaling group named "Lab Auto Scaling Group" attached to Private Subnet 1 and Private Subnet 2, linked to the LabGroup target group, with desired/minimum/maximum capacity of 2/2/6 and a target tracking scaling policy set to maintain 60% average CPU utilization.

### Step 4: Verify Load Balancing
Confirm that two new "Lab Instance" EC2 instances were launched by Auto Scaling and that both show a "healthy" status in the LabGroup target group. Copy the Load Balancer's DNS name and open it in a browser to confirm the application is being served correctly through the load balancer.

### Step 5: Test Auto Scaling
Lower the scaling policy's target CPU value to 50% to make scaling trigger sooner, then use the application's "Load Test" feature to generate high CPU load across the instances. Monitor the CloudWatch alarms (AlarmLow/AlarmHigh) until AlarmHigh enters the "In alarm" state, then verify in the EC2 console that additional instances were automatically launched to handle the load.
### Step 6: Terminate the Original Web Server
Select Web Server 1 (the original instance used to create the AMI) and terminate it, since it is no longer needed once the Auto Scaling group is managing instances independently.

## OUTPUT

<img width="1920" height="1200" alt="Screenshot 2026-11-25 104232" src="https://github.com/user-attachments/assets/fea1748d-3cce-4360-9dff-2ae0d0649685" />

<img width="1920" height="1200" alt="Screenshot 2026-11-25 104724" src="https://github.com/user-attachments/assets/386f1414-2f52-4757-9f9f-f48df3c35dd3" />

<img width="1920" height="1200" alt="Screenshot 2026-11-25 105512" src="https://github.com/user-attachments/assets/397c0dbd-6ff5-4dab-8e53-240b8da03331" />

<img width="1920" height="1200" alt="Screenshot 2026-11-25 110958" src="https://github.com/user-attachments/assets/959b2361-d906-4062-83a3-733e50f6c97e" />

<img width="1920" height="1200" alt="Screenshot 2026-11-25 104223" src="https://github.com/user-attachments/assets/8896d6c2-806d-4177-985f-c4f0fdf51dea" />

<img width="1920" height="1200" alt="Screenshot 2026-11-25 105758" src="https://github.com/user-attachments/assets/c820c03e-ad23-42e7-baff-14c14c412e53" />

## RESULT
Thus, an AMI was created from a running EC2 instance, a Load Balancer was configured to distribute traffic across multiple instances, an Auto Scaling group was set up with a target tracking scaling policy, and the infrastructure was verified to automatically scale out under increased load using CloudWatch alarms.
