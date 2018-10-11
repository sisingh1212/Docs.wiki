# EC2
* Provided developers the tools to build failure resilient applications and isolate themselves from common failure scenarios.

### Options

* **On Demand** - Allows you to pay a fixed rate by the hour(or second) with no commitment.
For users who want low cost and flexibility of EC2 without up-front payment or long term commitment.  
Applications with short term, spiky, unpresictable workloads that connot be interrrupted.  
Appplications being developed or tested on EC2 for first time.  

* **Reserved** - Provides you with a capacity reservation, and offer a significant discount on the hourly charge for an instance. 1 A year or 3-year terms.  
Application siwth steady state or predicatable usage.  
Applications that require reserved capacity
Users can make up -front payments to resuce their total computing costs even further . 
Standard RI - (upto 75 % off on demands) . 
Convertible RIs(upto 54 % off  on-demand) feauture the capability to change the attributed of RIs as long as exchange results in creation of RIs of equal or greater value.
Sceduled Ris- available to launch within the time window you reserve.This option allows you to match your capacity reservation to a predictable recurring 
* **Spot** - Enables you to bid whatever price you want for an instance capacity, providing for even greater savings if your applications have flexible start and end times.  
Applications that have flexible start and end times
Applications that are only feasible at very low  compute prices.
Users with urgent need of large ammount of additional compute capacity

* **Dedicated hosts** - Physical EC2 servers dedicated for your use. Enabled you to reduce costs by alowing you to use your existing server-bound software licenses.
Useful for regulatory requirements that may support multi-tenant virtualization
Great for licensing which does not support multi-tenancy or cloud deployment
Can be purchased on demand
Can be purchased as a reservation for up to 70% off the on-demand price

| Instance type  | Usage |
| ------------- | ------------- |
| F| FPGA  |
| I  | IOPS  |
| G  | Graphics  |
| H  | High disk throughput  |
| T  | Think cheap general purpose (T2 micro)  |
| D  | Density  |
| R  | RAM  |
| M  | Main choice of general purpose apps  |
| C  | Compute|
| P  | Graphics(pics) |
| X  | Extreme memory  |

### EBS - Elastic block storage - allows you to create storage volums and attach them to a EC2 instances, once attached you can create a file system on top of these volumes , run databases or use them as block device.
EBS - automatically replicated to protect you from the faillure of a single compnents.

### EBS types:
* General purpose SSD (GP2)- boot volumes
     1. Balances price and performance
     2. Ratio of 3 IOPS per GB with up to 10,000 IOPS and ability to burst up to 3000 IOPS for extended periods of time for volumes at 3334 GiB and above.
**IOPS Baseline**: 100-10,000(3 IOPS/GiB/sec)
**IOPS Burst** : 30 mins @3000
**Latency**: Single digit
**Performance consistency**: 99%

General Purpose SSD (gp2) volumes offer cost-effective storage that is ideal for a broad range of workloads. These volumes deliver single-digit millisecond latencies and the ability to burst to 3,000 IOPS for extended periods of time. Between a minimum of 100 IOPS (at 33.33 GiB and below) and a maximum of 10,000 IOPS (at 3,334 GiB and above), baseline performance scales linearly at 3 IOPS per GiB of volume size. A gp2 volume can range in size from 1 GiB to 16 TiB.


* Provisioned IOPS SSD(I01) mission critical applications
     1. Designed for I/O intensive applications such as large relational or No SQL DBs
     2. Use if you need more than 10,000 IOPs
IOPS:100-20,000(Customer provisioned)
Throughput - 320 MS/s
Latency same
Performewncea consistency - 99.9%
1 GiB to 16 TiB.
30 IOPS/GiB

Magnetic storage volumes
* Throughput optimized HDD(ST1)(cannot be root volume) - big data, data warehouse, log processing
* Cold HDD(SC1)(not bootable) - File server, lowest cost store for infrequently access workload
* Magnetic (Standard)(bootable) Lowest cost and infrequently access data
IOPS- 100
Throughput - 40-90 MB/s
Latency - read 10-40 ms, write 2-10 ms
Best of infrequently access data





# IOPS extra info . 

Actually, IOPS means Input/Output PER SECOND. When you choose your EBS Type it has a baseline IOPS value, meaning that the quantity of operations per second is limited by the volume architecture.

With 3000 IOPS/Gib you have 3000 operations of input/output per second, with the capacity to transfer 1Gib. There are some techinal details here that I'm no the best one to tell you about block sizes and all. But this is a summary.

One thing you must understand is that the IOPS is not just a techical thing but also a comercial thing for Amazon. They sell the EBS with a limited IOPS (baseline), but if you need more IOPS you can pay an extra and create volumes with Provisioned IOPS (that can fo up to 20000).

About the burst, what I tell here is not exactly how it works, but can help you understand a little more that you undersand now. Some volumes can upgrade your IOPS for a brief periodo of time in case is needed without extra costs. This is a temporary burst, an normally with works for just a few minutes. It means that if receive a request for data that extends your defined IOPS, the service will provide with more of your defined for a brief period, to keep your service quality consistent. But if you need it for a long period will need to pay for it.

I think that this burst is based on some type of credits, like if you don't use your availabe IOPS for a time it generate some credits to be used in burst. But this last information must be confirmed with more experienced people.

How does this work? Well, as stated earlier, the gp2 volumes start with I/O credit that, if fully used, works out to 3000 IOPS for 30 minutes. The burst credit is always being replenished at the rate of 3 IOPS per GiB per second. Consider a daily ETL workload that uses a lot of I/O. For the daily job, gp2 can burst, and during downtime, burst credit can be replenished for the next day’s run. Now let’s consider a workload that never consumes more IOPS than the burst. Such a workload will continue to see very good IOPS as long as credits are replenished faster than they are consumed.






