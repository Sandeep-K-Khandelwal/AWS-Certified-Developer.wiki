# **Elastic Block Storage (EBS)**

Amazon EBS allows you to create storage volumes and attach them to Amazon EC2 instances. Once attached, you can create a file system on top of these volumes, run a database, or use them in any other way you would use a block device. Amazon EBS are placed in a specific Availability Zone, where they are automatically replicated to protect you from the failure of a single component. 

**EBS Volume Types**
* **Solid State Drivers (SSD)** 
  * **General Purpose SSD (GP2)** 
    * General purpose, balances both price and performance 
    * Ratio of 3 IOPS per GB with up to 10,000 IOPS and the ability to burst up to 3000 IOPS for extended periods of time for volume 3334 GiB and above
  * **Provisioned IOPS SSD (IO1)** 
    * Designated for I/O intensive applications such as large relational or NoSQL databases. Highest performance SSD volume for mission critical low latency or high throughput workloads  
    * Use if you need more than 10,000 IOPS
    * can provision up to 20,000 IOPS per volume
* **Hard Disk Drivers (HDD)** 
  * **Magnetic - Throughput Optimized HDD (ST1)** 
    * Low cost HDD volume designated for frequently accessed, throughout intensive workloads 
    * Big data
    * Data warehouses 
    * Log processing
    * Cannot be boot volume
  * **Magnetic - Cold HDD (SC1)** 
    * Lowest Cost HDD volume designated for infrequently accessed workloads 
    * File server
    * Cannot be boot volume
  * **Magnetic - Magnetic (Standard)** 
    * Lowest cost per gigabyte of all EBS volume types that is bootable
    * Magnetic volumes are ideal for workloads where data is accessed infrequently, and applications where the lowest storage cost is important 