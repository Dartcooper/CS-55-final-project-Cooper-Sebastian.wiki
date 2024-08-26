# CS 55 Final Project
## Sebastian Frazier & Cooper Laporte


#### **Project Focus**

The primary focus of our CS55 - Security & Privacy final project is to implement services that protect web applications from common web exploits and Distributed Denial of Service (DDoS) attacks. We specifically targeted a real-world scenario—a climbing gym website—to demonstrate the application of AWS services such as AWS WAF (Web Application Firewall) and AWS Shield. These services were chosen for their ability to offer robust protection against security threats while ensuring high availability and scalability.

#### **Project Components**

1. **Virtual Private Cloud (VPC) Architecture**
   - **VPC**: We established a Virtual Private Cloud to provide a logically isolated section of the AWS cloud where our resources are securely deployed.
   - **Subnets**:
     - **Public Subnet**: Hosts internet-facing components such as Web Servers and Load Balancers. This subnet is protected by AWS WAF and AWS Shield.
     - **Private Subnet**: Secures sensitive backend services like the Application Server and RDS (Relational Database Service) without direct internet access, reducing exposure to external threats.

2. **Security Services**
   - **AWS WAF**: Integrated with our Elastic Load Balancer (ELB), AWS WAF is configured to protect against web vulnerabilities such as SQL injection (SQLi) and Cross-Site Scripting (XSS). Custom rules were planned to filter out harmful traffic and protect the web application from malicious attacks.
   - **AWS Shield**: Provides automatic DDoS protection, ensuring that the application remains available even during large-scale attacks. This service is particularly useful for mitigating the impact of DDoS attacks at both the network and application layers.

3. **Application and Storage Services**
   - **Elastic Load Balancer (ELB)**: Distributes incoming traffic across multiple web servers, enhancing the application's availability and fault tolerance. The ELB is a crucial component for load distribution, particularly in high-traffic scenarios.
   - **Web Servers (EC2 Instances)**: We deployed two EC2 instances to host the climbing gym website. These instances are configured for redundancy and are integrated with the ELB for balanced traffic management.
   - **Relational Database Service (RDS)**: Securely stores sensitive data such as waiver and membership information. The RDS instance is located in the private subnet, ensuring it is shielded from direct internet access.
   - **S3 Buckets**:
     - **Static Content Storage**: Stores static files such as images and videos used by the website.
     - **Backup Storage**: Provides a secure location for regular backups of critical data, ensuring data recovery capabilities in case of failure.

4. **Identity and Access Management (IAM)**
   - **IAM Roles and Policies**: Defined and implemented IAM roles to control access to AWS resources. This ensures that only authorized personnel have access to critical components of the system, enhancing overall security.

5. **Content Delivery Network (CloudFront)**
   - **CloudFront**: Integrated to deliver static and dynamic web content quickly and securely to users. By caching content at AWS edge locations worldwide, CloudFront enhances the performance and reliability of the application.

#### **Challenges and Solutions**

Throughout the project, we encountered challenges related to permissions, which limited our ability to fully implement certain advanced security configurations. Despite these obstacles, we documented the intended configurations and outlined a comprehensive testing plan to validate the security setup once permissions are granted. This experience highlighted the importance of having the correct IAM permissions when working in a cloud environment, as well as the complexity of implementing layered security solutions.

#### **Key Takeaways**

1. **The Importance of Layered Security**: Implementing multiple layers of security, including WAF, Shield, and IAM, is crucial to defending against a variety of cyber threats.
2. **Real-World Application of AWS Services**: Gained hands-on experience in deploying and configuring AWS services for a practical, real-world application, reinforcing the importance of cloud security.
3. **Challenges in Cybersecurity**: Understanding that cybersecurity involves not only the technical implementation of defenses but also navigating organizational policies and permissions to enable those defenses effectively.

#### **Conclusion**

This project provided a deep dive into the complexities of securing web applications in the cloud. By leveraging AWS's powerful security tools, we were able to design a robust architecture that is both secure and scalable, capable of withstanding common cyber threats while maintaining high availability. The lessons learned during this project will be important in future endeavors related to cloud security and application protection.