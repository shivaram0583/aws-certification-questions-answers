# Amazon EC2 — Practice Questions

---

## Q1. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company wants to run a high-performance computing (HPC) workload that requires the fastest possible processing speed per core. Which EC2 instance family is BEST suited for this use case?

A. General purpose (T family)
B. Memory optimized (R family)
C. Compute optimized (C family)
D. Storage optimized (I family)

**Correct Answer:** C

**Explanation:** Compute optimized instances (C family) are designed for compute-bound applications that benefit from high-performance processors. They are ideal for HPC, batch processing, scientific modeling, machine learning inference, and gaming servers. General purpose (T/M) is for balanced workloads. Memory optimized (R) is for in-memory databases. Storage optimized (I/D) is for high I/O throughput.

**Exam Tip:** HPC / batch processing / high CPU = Compute optimized (C). In-memory database / caching = Memory optimized (R). Balanced = General purpose (T/M).

---

## Q2. [Difficulty: Tough] [Domain: Cloud Technology and Services]

A company runs a production web application that experiences predictable, steady traffic and must run 24/7 for the next 3 years. They also experience brief traffic spikes lasting 2–3 hours during promotional events once a month. Which combination of EC2 pricing models is MOST cost-effective?

A. On-Demand Instances for all traffic
B. Reserved Instances for baseline traffic and Spot Instances for traffic spikes
C. Reserved Instances for baseline traffic and On-Demand Instances for traffic spikes
D. Spot Instances for all traffic

**Correct Answer:** C

**Explanation:** Reserved Instances provide up to 72% savings for the steady 24/7 baseline. On-Demand Instances handle the unpredictable monthly spikes — they cost more than RIs but can be launched instantly with no interruption risk. Spot Instances cannot be used for customer-facing production spikes because they can be reclaimed by AWS with 2 minutes' notice. Using On-Demand for everything ignores the savings from RIs.

**Exam Tip:** Steady baseline = Reserved Instances. Unpredictable customer-facing spikes = On-Demand. Interruptible batch jobs = Spot. Never use Spot for workloads that cannot tolerate interruption.

---

## Q3. [Difficulty: Medium] [Domain: Security and Compliance]

Under the AWS Shared Responsibility Model, which of the following tasks is the CUSTOMER's responsibility when using Amazon EC2?

A. Replacing faulty server hardware in the data center
B. Patching the guest operating system and installed applications
C. Maintaining the physical security of the Availability Zone
D. Managing the hypervisor and firmware updates

**Correct Answer:** B

**Explanation:** Amazon EC2 is an Infrastructure as a Service (IaaS) offering. The customer is responsible for the guest OS — including patching, updates, and security hardening — as well as any applications and middleware installed on the instance. AWS manages the physical hardware, hypervisor, firmware, and data center security.

**Exam Tip:** EC2 = IaaS = customer owns everything above the hypervisor (OS, apps, data, firewall rules). AWS owns everything below (hardware, hypervisor, network, facilities).

---

## Q4. [Difficulty: Tough] [Domain: Billing, Pricing, and Support]

A data analytics team runs nightly batch processing jobs on EC2 that take 4–6 hours to complete. The jobs can be stopped and restarted from a checkpoint without data loss. The team wants to minimize compute costs. Which EC2 pricing model is MOST appropriate?

A. On-Demand Instances
B. 1-year Standard Reserved Instances
C. Spot Instances
D. Dedicated Hosts

**Correct Answer:** C

**Explanation:** Spot Instances provide up to 90% discount compared to On-Demand and are ideal for fault-tolerant, flexible workloads like batch processing. Since the jobs can restart from a checkpoint, a Spot interruption causes minimal impact. On-Demand is more expensive with no discount. Reserved Instances require a 1–3 year commitment and are for steady-state usage, not 4–6 hour nightly jobs. Dedicated Hosts are for licensing compliance, not cost savings.

**Exam Tip:** Fault-tolerant + flexible timing + checkpoint/restart capability = Spot Instances. The keyword "can be interrupted" or "can restart" almost always points to Spot.

---

## Q5. [Difficulty: Medium] [Domain: Cloud Technology and Services]

A company launches an Amazon EC2 instance and attaches an instance store volume for temporary data processing. What happens to the data on the instance store if the instance is stopped and started?

A. The data is preserved because instance store volumes persist across stop/start cycles
B. The data is lost because instance store is ephemeral storage
C. The data is automatically backed up to Amazon S3
D. The data is migrated to an EBS volume

**Correct Answer:** B

**Explanation:** Instance store provides temporary (ephemeral) block-level storage that is physically attached to the host. Data on instance store volumes is lost when the instance is stopped, terminated, or if the underlying hardware fails. For persistent storage, use Amazon EBS. AWS does not automatically back up or migrate instance store data.

**Exam Tip:** Instance store = ephemeral (temporary), fast, lost on stop/terminate. EBS = persistent, survives stop/start, can be snapshotted. Always choose EBS if data must persist.

---
