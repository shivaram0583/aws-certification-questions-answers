# Amazon VPC — Practice Questions

---

## Q1. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company is designing its AWS network architecture. They need to allow EC2 instances in a public subnet to send and receive traffic from the internet. Which VPC component must be attached to the VPC?

A. NAT Gateway
B. Internet Gateway
C. Virtual Private Gateway
D. VPC Endpoint

**Correct Answer:** B

**Explanation:** An Internet Gateway (IGW) enables communication between resources in a VPC and the internet. It must be attached to the VPC and referenced in the public subnet's route table for instances to have internet access. A NAT Gateway provides outbound-only internet access for private subnets. A Virtual Private Gateway connects a VPC to an on-premises network via VPN. A VPC Endpoint provides private connectivity to AWS services without using the internet.

**Exam Tip:** Public subnet internet access = Internet Gateway. Private subnet outbound internet = NAT Gateway. On-premises VPN connection = Virtual Private Gateway.

---

## Q2. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company has EC2 instances in a private subnet that need to download security patches from the internet but must NOT be directly accessible from the internet. Which solution should they implement?

A. Attach an Internet Gateway and assign public IP addresses to the instances
B. Place a NAT Gateway in a public subnet and update the private subnet's route table
C. Create a VPC Peering connection to another VPC with internet access
D. Use a Virtual Private Gateway to route traffic through the on-premises data center

**Correct Answer:** B

**Explanation:** A NAT Gateway in a public subnet allows instances in private subnets to initiate outbound connections to the internet (e.g., for software updates) while preventing unsolicited inbound traffic. The private subnet's route table must include a route to the NAT Gateway for internet-bound traffic. Attaching an IGW with public IPs makes instances publicly reachable. VPC Peering connects two VPCs, not to the internet. A Virtual Private Gateway is for VPN connections.

**Exam Tip:** Private instances needing outbound internet = NAT Gateway in public subnet. NAT = Network Address Translation = outbound only, no inbound from internet.

---

## Q3. [Difficulty: Medium] [Domain: Cloud Technology and Services]

Which of the following correctly describes the difference between Security Groups and Network ACLs (NACLs) in a VPC?

A. Security Groups are stateless and operate at the subnet level; NACLs are stateful and operate at the instance level
B. Security Groups are stateful and operate at the instance level; NACLs are stateless and operate at the subnet level
C. Both are stateful and operate at the instance level
D. Both are stateless and operate at the subnet level

**Correct Answer:** B

**Explanation:** Security Groups are stateful firewalls at the instance (ENI) level — if inbound traffic is allowed, the return traffic is automatically permitted. NACLs are stateless firewalls at the subnet level — both inbound and outbound rules must be explicitly defined. Security Groups only support Allow rules. NACLs support both Allow and Deny rules and are evaluated in numerical order.

**Exam Tip:** Security Groups: stateful, instance-level, allow-only rules. NACLs: stateless, subnet-level, allow + deny rules, evaluated in order. This is one of the most commonly tested VPC concepts.

---

## Q4. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company has two VPCs in different AWS Regions that need to communicate privately with each other without using the public internet. Which solution should they use?

A. Internet Gateway in both VPCs
B. VPC Peering between the two VPCs
C. NAT Gateway in both VPCs
D. Placing both VPCs in the same security group

**Correct Answer:** B

**Explanation:** VPC Peering creates a private networking connection between two VPCs — even across different Regions (inter-Region peering) — allowing resources to communicate using private IP addresses as if they are in the same network. Traffic stays on the AWS backbone and does not traverse the public internet. Internet Gateways and NAT Gateways are for internet connectivity, not VPC-to-VPC. Security Groups cannot span VPCs.

**Exam Tip:** Private VPC-to-VPC communication = VPC Peering (two VPCs) or Transit Gateway (many VPCs). VPC Peering is non-transitive — if VPC A peers with VPC B and VPC B peers with VPC C, A cannot reach C through B.

---

## Q5. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company wants to determine whether a traffic issue is caused by Security Groups or NACLs. An EC2 instance in a public subnet has a Security Group allowing inbound SSH (port 22) from anywhere. The subnet's NACL has an inbound rule allowing SSH from anywhere but NO explicit outbound rule allowing ephemeral ports. What happens when a user tries to SSH into the instance?

A. The SSH connection succeeds because the Security Group allows it
B. The SSH connection succeeds because both the Security Group and NACL allow inbound SSH
C. The SSH connection fails because the NACL is stateless and blocks the return traffic on ephemeral ports
D. The SSH connection fails because Security Groups require explicit outbound rules

**Correct Answer:** C

**Explanation:** NACLs are stateless — they do not automatically allow return traffic. Even though the inbound SSH is allowed, the response traffic uses ephemeral ports (1024–65535) on the outbound path. Without an explicit outbound rule in the NACL allowing ephemeral ports, the return traffic is blocked. Security Groups are stateful and would handle return traffic automatically, but the NACL blocks it at the subnet level before it reaches the Security Group's stateful handling.

**Exam Tip:** If a connection is allowed inbound by NACLs but return traffic fails, check outbound NACL rules for ephemeral ports. This is a classic troubleshooting scenario. Security Groups don't have this problem because they are stateful.

---
