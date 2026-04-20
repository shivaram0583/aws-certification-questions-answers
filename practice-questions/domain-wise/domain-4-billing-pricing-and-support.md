# Domain 4: Billing, Pricing, and Support — Practice Questions

---

## Q26. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

Which AWS Support plan provides access to a designated Technical Account Manager (TAM)?

A. Basic
B. Developer
C. Business
D. Enterprise

**Correct Answer:** D

**Explanation:** Only the Enterprise Support plan provides a designated Technical Account Manager (TAM). The Enterprise On-Ramp plan provides a pool of TAMs. Basic, Developer, and Business plans do not include a TAM. A TAM provides proactive guidance and advocacy to help optimize AWS environments.

**Exam Tip:** TAM = Enterprise (designated) or Enterprise On-Ramp (pool). Not available on Business or below.

---

## Q27. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

A company wants to receive alerts when their AWS costs exceed a specified threshold. Which AWS service should they use?

A. AWS Cost Explorer
B. AWS Budgets
C. AWS Pricing Calculator
D. AWS Trusted Advisor

**Correct Answer:** B

**Explanation:** AWS Budgets allows you to set custom budgets and receive alerts (email or SNS) when your costs or usage exceed (or are forecasted to exceed) your budget amount. Cost Explorer is for analyzing past spending. Pricing Calculator estimates future costs. Trusted Advisor provides best practice recommendations.

**Exam Tip:** Budgets = alerts/notifications about spending. Cost Explorer = analyze/visualize spending patterns.

---

## Q28. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

A company with multiple AWS accounts wants to receive a single consolidated bill and take advantage of volume pricing discounts. Which AWS feature enables this?

A. AWS Cost Explorer
B. AWS Budgets
C. Consolidated billing with AWS Organizations
D. AWS Pricing Calculator

**Correct Answer:** C

**Explanation:** Consolidated billing is a feature of AWS Organizations that combines the usage from all member accounts to share volume pricing discounts, Reserved Instance discounts, and Savings Plans. It also provides a single bill for all accounts. Cost Explorer analyzes costs. Budgets sets alerts. Pricing Calculator estimates costs.

**Exam Tip:** Consolidated billing = one bill + volume discounts across all accounts in an Organization.

---

## Q29. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

Which tool should a company use to estimate the monthly cost of AWS services before they start using them?

A. AWS Cost Explorer
B. AWS Budgets
C. AWS Pricing Calculator
D. AWS Cost and Usage Report

**Correct Answer:** C

**Explanation:** The AWS Pricing Calculator (previously Simple Monthly Calculator) lets you explore AWS services and estimate the cost of your use cases before deploying. Cost Explorer analyzes existing spending. Budgets tracks against set budgets. Cost and Usage Report is a detailed line-item report of past charges.

**Exam Tip:** "Estimate BEFORE using" = Pricing Calculator. "Analyze AFTER using" = Cost Explorer.

---

## Q30. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

Which AWS Support plan is the minimum plan required to get full access to all Trusted Advisor checks?

A. Basic
B. Developer
C. Business
D. Enterprise

**Correct Answer:** C

**Explanation:** The Basic and Developer support plans only provide access to 7 core Trusted Advisor checks. The Business, Enterprise On-Ramp, and Enterprise plans provide full access to all Trusted Advisor checks across all categories (cost optimization, performance, security, fault tolerance, service limits).

**Exam Tip:** Full Trusted Advisor = Business plan and above. Basic/Developer = only 7 core checks.

---

## Q91. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

A company has a web server workload on Amazon EC2 that runs 24/7 with predictable, steady-state usage. They want to reduce costs compared to On-Demand pricing by committing to a 1-year or 3-year term. Which pricing model should they choose?

A. Spot Instances
B. On-Demand Instances
C. Reserved Instances or Savings Plans
D. Dedicated Hosts

**Correct Answer:** C

**Explanation:** Reserved Instances (RIs) and Savings Plans offer significant discounts (up to 72%) compared to On-Demand pricing in exchange for committing to a 1-year or 3-year term. They are ideal for steady-state, predictable workloads. Spot Instances offer the highest discount but can be interrupted. On-Demand has no discount. Dedicated Hosts are for licensing or compliance needs.

**Exam Tip:** Steady workload + cost savings + commitment = Reserved Instances or Savings Plans. Flexible compute commitment = Savings Plans. Specific instance type = Reserved Instances.

---

## Q92. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

A company runs a batch data analysis job that can tolerate interruptions, has flexible start and end times, and needs the lowest possible cost. Which EC2 pricing model is MOST appropriate?

A. On-Demand Instances
B. Reserved Instances
C. Spot Instances
D. Savings Plans

**Correct Answer:** C

**Explanation:** Spot Instances offer up to 90% discount compared to On-Demand pricing, but AWS can reclaim them with a 2-minute notice when capacity is needed. They are ideal for fault-tolerant, flexible workloads like batch processing, data analysis, CI/CD, and rendering. On-Demand is more expensive. Reserved Instances and Savings Plans require commitment and are for steady workloads.

**Exam Tip:** Fault-tolerant + flexible timing + cheapest price = Spot. If the workload CANNOT be interrupted, Spot is NEVER the answer.

---

## Q93. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

Which of the following is included in the AWS Free Tier for new accounts? (Choose TWO)

A. 750 hours per month of t2.micro or t3.micro EC2 instances for 12 months
B. Unlimited use of Amazon RDS for 12 months
C. 5 GB of Amazon S3 Standard storage for 12 months
D. Unlimited data transfer in and out of all AWS services
E. 1 million AWS Lambda requests per month (always free)

**Correct Answer:** A, E

**Explanation:** The AWS Free Tier includes: 750 hours/month of t2.micro or t3.micro EC2 (12-month trial), 5 GB S3 storage (12-month trial), and 1 million Lambda requests/month (always free, not time-limited). Note: Option C is also part of Free Tier but the question asks to choose TWO. RDS offers 750 hours of db.t2.micro/db.t3.micro (not unlimited). Data transfer is not unlimited.

**Exam Tip:** Free Tier has 3 types: Always Free (Lambda, DynamoDB), 12-Month Free (EC2, S3, RDS), and Trials (short-term for specific services).

---

## Q94. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

What is the key difference between EC2 Savings Plans and Compute Savings Plans?

A. EC2 Savings Plans apply to any compute service; Compute Savings Plans apply only to EC2
B. EC2 Savings Plans are locked to a specific instance family and Region; Compute Savings Plans apply across EC2, Lambda, and Fargate regardless of instance family or Region
C. Both offer the same discount and flexibility
D. Compute Savings Plans require a 3-year commitment; EC2 Savings Plans allow 1-year terms

**Correct Answer:** B

**Explanation:** EC2 Savings Plans offer the highest discount but are locked to a specific instance family (e.g., M5) in a specific Region. Compute Savings Plans provide slightly lower discounts but offer maximum flexibility — they apply across EC2 (any family, any Region), Lambda, and Fargate. Both are available in 1-year or 3-year terms.

**Exam Tip:** EC2 Savings Plans = bigger discount, less flexibility (locked to family + Region). Compute Savings Plans = slightly smaller discount, maximum flexibility (any EC2, Lambda, Fargate).

---

## Q95. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

Which AWS Support plan provides 24/7 access to Cloud Support Engineers via phone, email, and chat?

A. Basic
B. Developer
C. Business
D. Enterprise On-Ramp (only)

**Correct Answer:** C

**Explanation:** The Business Support plan (and above) provides 24/7 access to Cloud Support Engineers via phone, chat, and email. Developer plan provides business-hours access to Cloud Support Associates via email only. Basic plan has no access to technical support (only forums and documentation). Enterprise plans also include TAMs.

**Exam Tip:** 24/7 phone/chat/email support = Business plan and above. Developer = business-hours email only. Basic = no technical support.

---

## Q96. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

Which AWS Support plan has a response time of less than 15 minutes for business-critical system down cases?

A. Developer
B. Business
C. Enterprise On-Ramp
D. Enterprise

**Correct Answer:** D

**Explanation:** Enterprise Support provides a response time of less than 15 minutes for business/mission-critical system down cases. Enterprise On-Ramp provides less than 30 minutes. Business provides less than 1 hour. Developer provides less than 12 hours for impaired systems. Basic has no SLA.

**Exam Tip:** Critical system down response times: Enterprise = <15 min, Enterprise On-Ramp = <30 min, Business = <1 hour, Developer = <12 hours (general guidance).

---

## Q97. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

Which Trusted Advisor check categories are available to ALL AWS customers regardless of their Support plan?

A. All five categories with full checks
B. Only cost optimization and performance checks
C. Core checks in Security and Service Limits categories
D. No checks are available on the Basic plan

**Correct Answer:** C

**Explanation:** All AWS customers (including Basic and Developer plans) have access to 7 core Trusted Advisor checks in the Security and Service Limits categories. These include checks like MFA on root, S3 bucket permissions, and security group unrestricted access. Full access to all five categories (cost optimization, performance, security, fault tolerance, service limits) requires Business plan or above.

**Exam Tip:** Basic/Developer = 7 core checks (security + service limits). Business+ = ALL Trusted Advisor checks across all 5 categories.

---

## Q98. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

A company wants to visualize and analyze their AWS spending patterns over the past 12 months, identify cost trends, and forecast future spending. Which tool should they use?

A. AWS Budgets
B. AWS Cost Explorer
C. AWS Pricing Calculator
D. AWS Cost and Usage Report

**Correct Answer:** B

**Explanation:** AWS Cost Explorer provides visualization, analysis, and forecasting of AWS costs and usage. It offers default reports, filtering by service/Region/tag, and up to 12 months of historical data with forecasting capabilities. Budgets sets spending alerts. Pricing Calculator estimates costs before use. Cost and Usage Report provides granular, line-item billing data for download.

**Exam Tip:** Analyze past spending + forecast = Cost Explorer. Set spending alerts = Budgets. Estimate future costs = Pricing Calculator.

---

## Q99. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

A company uses AWS Organizations with consolidated billing. One account purchases 3 Reserved Instances, but only uses 2. What happens to the unused Reserved Instance discount?

A. The discount is wasted and cannot be shared
B. The unused discount is shared with other accounts in the Organization automatically
C. The unused discount is refunded to the purchasing account
D. The discount only applies if all accounts opt in

**Correct Answer:** B

**Explanation:** With consolidated billing in AWS Organizations, Reserved Instance and Savings Plan discounts are shared across all member accounts. If one account has unused RI capacity, the discount is automatically applied to matching usage in other accounts within the Organization. This maximizes cost savings across the organization.

**Exam Tip:** Consolidated billing shares RI/Savings Plan discounts + volume pricing across all accounts. No opt-in needed — it's automatic.

---

## Q100. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

A company wants to categorize and track AWS costs by department (e.g., Marketing, Engineering) and project. Which feature should they use?

A. AWS Budgets
B. Cost allocation tags
C. AWS Pricing Calculator
D. AWS Trusted Advisor

**Correct Answer:** B

**Explanation:** Cost allocation tags are key-value pairs that you attach to AWS resources (e.g., Department=Marketing, Project=WebApp). Once activated in the Billing console, they appear in cost reports and Cost Explorer, enabling you to categorize and track costs by business dimensions. Budgets sets alerts. Pricing Calculator estimates costs. Trusted Advisor provides best practice recommendations.

**Exam Tip:** Track costs by department/project/environment = cost allocation tags. Two types: AWS-generated tags and user-defined tags.

---

## Q101. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

Which of the following statements about AWS data transfer pricing is correct?

A. Data transfer INTO AWS from the internet is always charged
B. Data transfer OUT of AWS to the internet is always free
C. Data transfer IN to AWS from the internet is free; data transfer OUT to the internet is charged after the free tier
D. All data transfer between AWS services within the same Region is free

**Correct Answer:** C

**Explanation:** Data transfer IN to AWS from the internet is free. Data transfer OUT from AWS to the internet is charged per GB after the free tier allowance (currently 100 GB/month free across all services). Data transfer between AZs within a Region is charged. Data transfer within the same AZ using private IPs is free. Cross-Region transfer is charged.

**Exam Tip:** Data IN = free. Data OUT = charged (after free tier). Same AZ (private IP) = free. Cross-AZ = charged. Cross-Region = charged.

---

## Q102. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

Which role is available exclusively in the Enterprise Support plan and provides proactive guidance, architectural reviews, and helps optimize your AWS environment?

A. Cloud Support Engineer
B. Solutions Architect
C. Technical Account Manager (TAM)
D. AWS Concierge Support

**Correct Answer:** C

**Explanation:** A Technical Account Manager (TAM) is available in the Enterprise Support plan (designated TAM) and Enterprise On-Ramp (pool of TAMs). The TAM provides proactive guidance, architectural and operational reviews, helps plan events, and advocates for the customer. Concierge Support is a billing and account specialist (also Enterprise tier). Cloud Support Engineers handle technical cases.

**Exam Tip:** TAM = proactive, strategic, designated advisor. Concierge = billing and account support. Both require Enterprise-level support.

---

## Q103. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

A company runs an EC2 instance for a development/test workload. The instance is needed during business hours (10 hours/day, 5 days/week) but NOT on weekends or overnight. Which pricing approach minimizes cost?

A. 1-year Reserved Instance with All Upfront payment
B. On-Demand Instance that is stopped when not in use
C. Spot Instance
D. Dedicated Host

**Correct Answer:** B

**Explanation:** For a dev/test workload that runs only 50 hours/week (out of 168), an On-Demand instance that is stopped when not in use is most cost-effective. You only pay for compute hours when the instance is running. A Reserved Instance would pay for all 168 hours/week and require a commitment. Spot could be interrupted during work hours. Dedicated Hosts are expensive and for compliance needs.

**Exam Tip:** Partial-day workloads with predictable schedule = On-Demand + stop/start. Only pay for running hours. EBS charges still apply when stopped.

---

## Q104. [Difficulty: Medium] [Domain: Billing, Pricing, and Support]

Which AWS service provides a detailed, line-item breakdown of AWS costs and usage data that can be delivered to an S3 bucket for analysis with tools like Amazon Athena or QuickSight?

A. AWS Cost Explorer
B. AWS Budgets
C. AWS Cost and Usage Report (CUR)
D. AWS Pricing Calculator

**Correct Answer:** C

**Explanation:** The AWS Cost and Usage Report (CUR) is the most comprehensive cost data available. It provides hourly or daily line-item details of AWS usage and costs, delivered to an S3 bucket. It can be analyzed using Athena, Redshift, or QuickSight. Cost Explorer provides visual dashboards but not raw data. Budgets sets alerts. Pricing Calculator estimates future costs.

**Exam Tip:** Most detailed/granular billing data = Cost and Usage Report (CUR). Visual analysis = Cost Explorer. Alerts = Budgets.

---

## Q105. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

A startup is evaluating AWS Support plans. They need 24/7 technical support, full Trusted Advisor checks, and a response time of less than 1 hour for production system down issues, but they do NOT need a TAM. Which is the MOST cost-effective Support plan?

A. Developer
B. Business
C. Enterprise On-Ramp
D. Enterprise

**Correct Answer:** B

**Explanation:** The Business Support plan provides 24/7 phone/chat/email support, full Trusted Advisor checks, less than 1-hour response for production system down, and Infrastructure Event Management (for an additional fee). It does not include a TAM, which is not needed. Enterprise On-Ramp and Enterprise include TAMs but cost more. Developer does not offer 24/7 support or full Trusted Advisor.

**Exam Tip:** Choose the plan that meets ALL requirements at the lowest cost. Business = sweet spot for production workloads without needing a TAM.
