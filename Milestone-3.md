# Milestone 3

#### Step 1
> Create a VPC
<img width="1440" alt="Screenshot 2024-08-15 at 3 19 43 PM" src="https://github.com/user-attachments/assets/47d68ed7-e508-44ce-b8e8-c6c6f4af58f0">
> Establish public and private subnets
<img width="1172" alt="Screenshot 2024-08-18 at 3 27 55 PM" src="https://github.com/user-attachments/assets/28386de1-5605-4b55-8b81-1bacd52113d6">
> Establish IGW to public subnet
<img width="1193" alt="Screenshot 2024-08-18 at 3 29 47 PM" src="https://github.com/user-attachments/assets/cee7c255-faa0-4c8c-9ab4-5fb4859dfb36">
> Establish NAT gateway
<img width="1158" alt="Screenshot 2024-08-18 at 3 31 24 PM" src="https://github.com/user-attachments/assets/e045052d-9b7f-43c5-aaef-dca52303e119">

#### Step 2
> Create Security Group
<img width="1203" alt="Screenshot 2024-08-18 at 3 32 38 PM" src="https://github.com/user-attachments/assets/2b5cf667-5d10-4da1-8980-9a4ce738b3e5">
> Create EC2 Instances inside VPC (with backup server)
<img width="1197" alt="Screenshot 2024-08-18 at 3 33 40 PM" src="https://github.com/user-attachments/assets/9c87885a-24b6-45b0-b7e6-99631d1436cf">
> Configure Target Group for ELB
<img width="1169" alt="Screenshot 2024-08-18 at 3 34 23 PM" src="https://github.com/user-attachments/assets/d34f268c-704f-46c6-8b8d-68b65b061419">
Note: ELB itself is not setup YET. We will establish this as part of our anti-DDOS strategy for the next milestone using AWS Shield and AWS WAF services. We have layed the foundation for ELB using the target group as of now and connected the target group to our VPC.

#### Step 3
> Create S3 bucket for file management
<img width="1071" alt="Screenshot 2024-08-18 at 3 38 17 PM" src="https://github.com/user-attachments/assets/690b1370-989c-4ebb-a7c9-45e82632bf7c">
> Add encryption key for sensitive stored data
<img width="1064" alt="Screenshot 2024-08-18 at 3 39 02 PM" src="https://github.com/user-attachments/assets/8c3f9f99-7b5c-4571-a58f-ccc045d10623">
> Configure Flow logs for traffic monitoring, send them to our s3 bucket with encryption
<img width="1155" alt="Screenshot 2024-08-18 at 3 40 05 PM" src="https://github.com/user-attachments/assets/b22683e2-9383-4556-afc1-652692607702">
<img width="1160" alt="Screenshot 2024-08-18 at 3 40 17 PM" src="https://github.com/user-attachments/assets/ec670256-fe09-44dc-811e-010e898c73c6">

### Testing
With all the pieces of our environment connected and established, the next steps simply ensure functionality.
> Installing apache web servers on both ec2 instances:

<img width="1440" alt="Screenshot 2024-08-18 at 3 48 54 PM" src="https://github.com/user-attachments/assets/3ef970ae-e329-47ab-be53-cb96430fa6a6">
<img width="1440" alt="Screenshot 2024-08-18 at 3 53 54 PM" src="https://github.com/user-attachments/assets/b9602716-eb3f-4d2c-9c7d-068a8e4f294b">

> The websites work:
<img width="1440" alt="Screenshot 2024-08-18 at 4 07 14 PM" src="https://github.com/user-attachments/assets/2dfd1d34-9097-4fd2-a009-3bddc0e70b9c">
<img width="1440" alt="Screenshot 2024-08-18 at 4 07 22 PM" src="https://github.com/user-attachments/assets/c0548555-8354-4935-837b-00c1e3180d2e">

> The S3 bucket/encryption works:
<img width="1440" alt="Screenshot 2024-08-18 at 4 08 40 PM" src="https://github.com/user-attachments/assets/cdad9ac9-d410-4a00-b3b3-049514c8ba33">
<img width="1143" alt="Screenshot 2024-08-18 at 4 08 48 PM" src="https://github.com/user-attachments/assets/2ba44bec-15d3-4620-849b-60cababb62cc">

> VPC resource map works:
<img width="1130" alt="Screenshot 2024-08-19 at 7 30 48 PM" src="https://github.com/user-attachments/assets/ed49633b-7552-41ca-a9af-6723e40a3679">

