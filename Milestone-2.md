# Task 1
<img width="1355" alt="Screen Shot 2024-08-05 at 2 33 48 PM" src="https://github.com/user-attachments/assets/76d382d7-146e-42b6-8c20-680dd1273c72">

### Diagram Descriptions

#### Virtual Private Cloud (VPC)
- **VPC**: Encompasses all components, providing a logically isolated section of the AWS cloud where resources are deployed.

#### Public Subnet
- **Public Subnet**: A subnet within the VPC that has access to the internet.

  - **Internet Gateway**: Allows instances in the public subnet to connect to the internet.
  - **Elastic Load Balancer (ELB)**: Distributes incoming traffic across multiple web servers to ensure high availability and reliability.
  - **Web Server 1 (Linux)**: Hosts the climbing gym website, providing front-end services.
  - **Web Server 2 (Linux)**: Provides redundancy and load balancing, ensuring that if one server fails, the other can handle the traffic.
  - **AWS WAF (Web Application Firewall)**: Protects the web servers from common web exploits like SQL injection and cross-site scripting (XSS) by filtering incoming traffic.
  - **AWS Shield**: Provides DDoS (Distributed Denial of Service) protection to safeguard the web servers from large-scale attacks aimed at disrupting service availability.

#### Private Subnet
- **Private Subnet**: A subnet within the VPC that does not have direct access to the internet, enhancing security for internal resources.

  - **NAT Gateway**: Allows instances in the private subnet to access the internet for updates and patches without exposing them to inbound internet traffic.
  - **Application Server (Waiver & Membership System)**: Runs backend services for the climbing gym, including waiver management and membership processing.
  - **RDS (Database)**: Relational Database Service that stores waiver data, membership details, and other sensitive information securely.

#### Storage
- **Static Content Storage (S3 Bucket)**: Stores static files such as images, videos, and documents that are served by the website.
- **Backup Storage (S3 Bucket)**: Stores regular backups of the database and other critical data to ensure data recovery in case of failure.

#### Identity and Access Management (IAM)
- **IAM (Permissions and Access)**: Manages permissions and access control for different departments within the organization, ensuring that only authorized users can access specific resources.

#### Content Delivery Network (CDN)
- **CloudFront (CDN)**: Delivers static and dynamic web content quickly to users by caching copies of the content at edge locations around the world.

# Task 2

#### 1. Set up a Virtual Private Cloud
- Added security and workflow
- Create CIDR Block

#### 2. Create a public subnet

- Define IP ranges
- Set up Elastic Load Balancer with AWS resources 
- Configure listeners and target groups for ELB
- Launch EC2 instance for public web app
- Install Apache for website server
- launch backup EC2 instance for traffic handling and redundancy, repeat Apache installation.
- Define security group for managing EC2 instances and establishing permissions/firewalling.
- Configure AWS WAF for website
- Configure AWS Shield to work against DDoS attacks
- Configure cloudfront to enable delivery of website content to viewers

#### 3. Create a private subnet
- Define IP ranges/firewall, should be highly limited to prevent access for private resources
- Create a NAT gateway in the public subnet --> route all traffic going into private subnet to the NAT gateway
- Launch EC2 Linux server for pivate subnet

#### 4. Storage
- Setup a Relational Database Server for securely managing waivers and memberships 
- Create an S3 bucket for storing content like images of our gym

#### 5. Security
- Define Identity and Access Management roles for employees and departments, configure firewalls and permissions appropriately
- Design security groups to control inbound/outbound traffic
- Set up Cloudwatch to monitor resources and log potential attacks.