# AWS Implementation

## IMPORTANT NOTE
> After creating the VPC from Milestone 3 and working to add our resources to it, we quickly came upon a roadblock when attempting milestone 4. Most of the services we needed to use and employ or change to complete our AWS security goal are beyond our authorization level and are impossible to edit, e.g.
<img width="1440" alt="Screenshot 2024-08-26 at 5 01 21 PM" src="https://github.com/user-attachments/assets/25c34bac-7093-4922-8964-8f94e4048f6b">

We informed Prof. Goldstein about this and he responded that it would be sufficient to document our intended configurations so that is what we will display below as we cannot set up a verified access instance to modify the VPC controls necessary to enable anti-DDOS strategies.
<img width="1042" alt="Screenshot 2024-08-26 at 5 02 17 PM" src="https://github.com/user-attachments/assets/694c7ac8-1440-45a0-b4b5-e10a533264c9">

## Cloud Security Solution

Before starting any of the following steps, we would need to change our IAM Permissions (which is where one of our primary roadblocks is found) to enable actions that don't directly correspond to an API operation.

### Prevention
1. Attach a target group to our EC2 instances (main & backup)
> This step is done and documented in Milestone 3
> Target group will enable health checks to see if either instance is being overrun with traffic, in which case we can pass the buck to our next stup

2. Configure a security group for our instances
> This step was also completed and documented in Milestone 3
> Our group rules should deny most outbound traffic and only allow internet traffic from http and https to limit usage.

### Response
1. Create an ELB to distribute incoming traffic across our available subnets (with our IAM permissions we cannot set up additional subnets for load balancing)
> The load balancer can use our health checks to distribute traffic as needed across our targets
> The load balancer serves as a first layer of defense against DDOS attacks by providing basic internet traffic management

2. Implement AWS WAF
> Associate WAF services with our resources by connecting it with the ELB we set up in the prior step
> Create Web Access Control Lists to filter out harmful traffic by:
- Blocking traffic from specific IPs
- Rate limiting requests from a single IP
- Block requests that contain unwanted data
> Deploy pre-configured management rules to prevent unwanted traffic.

### Monitoring
1. Enable VPC flow logs
> This step is completed and documented in Milestone 3
> Flow logs allow us to track traffic to manually find harmful patterns and prevent 2-time offenses by using our ACLs.
> Detecting unusual traffic

2. Allow for auto-scaling implementations
> Allows our instances to scale up and down to adjust for traffic as needed

3. We can also enable CloudWatch agent for additional protections at this level (though again our permissions are denied)
> Allows real-time automatic monitoring and alerts for our instances

## Testing
As we've discussed a few times, we were unable to actually implement much of our security solutions due to permissions denials (somewhat ironic I suppose), but our testing plan would be as follows:

1. Test our elastic load balancer
> Use a traffic loading service like Apache Jmeter to put high volume stress on our EC2 instances and ensure our load balancer works as intended
> Mintor stress on our instances using the target group's health checks.

2. Test our firewall rules
> Attempt queries from/to unaccepted IPs (completed and tested in milestone 3)
> Ensure we don't have any simple unwanted traffic

3. Test WAF
> Send requests that break the rules set up in WAF (attempted injections or requests from specific IPs, for instance)
> Test rate limiting by sending many requests from the same IP using one of our computers 
> Use a penetration testing framework like metasploit to simulate a DDoS attack on our site
> Ensure monitoring works by checking for alerts/unusual traffic patterns in our logs or from CloudWatch

Review:
- After tests are done, we would check our flow logs and ensure they captured both all wanted and unwanted traffic
- Additionally, we can see the damage done to our targets to help determine proper scaling for future use.

## Wrap-up

Ultimately, its unfortunate they we were unable to work through many of our implementations but the idea is especially interesting. A few things we learned after reflecting on this project are:
1. There are plenty of services that exist both to perform cyberattacks but also (and especially) to prevent them. This includes testing services to ensure our controls work and resources like AWS WAF that are aimed at preventing nefarious attacks.
2. The world of cybersecurity is complex and involved many layers of security to prevent attacks. This makes sense and sheds light on how difficult it is to gain sensitive information in modern times (and also reveals how terrifying some attacks can be as they bypass so much to be effective)
3. One of the biggest lessons I've learned from this class is that in many cases, the most effective cyberattacks are not the 'hacking' attacks where someone breaks into a system, but are more simple attacks like phishing and DDoSing that take advantage of more basic flaws in systems (or humanity) to exploit weaknesses. DDoSing for instance is extremely simple of an attack but takes many resources to prevent, making it relatively easy to deal with but also scary because of how fast and simple it can be to execute.

Resources:
[AWS WAF Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/)
[AWS Shield Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-aws-shield.html)
[AWS CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
[CloudWatch Monitoring](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
[WAF USAGE](https://docs.aws.amazon.com/verified-access/latest/ug/waf-integration.html)
[Apache Jmeter](https://jmeter.apache.org/)
[DDoS simultaor](https://www.metasploit.com/)