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
* General purpose SSD (GP2)
     1. Balances price and performance
     2. Ratio of 3 IOPS per GB with up to 10,000 IOPS and ability to burst up to 3000 IOPS for extended periods of time for volumes at 3334 GiB and above.
* Provisioned IOPS SSD(I01)
     1. Designed for I/O intensive applications such as large relational or No SQL DBs
     2. Use if you need ore than 10,000 IOPs

Magnetic storage volumes
* Throughput optimized HDD(ST1)
* Cold HDD(SC1)
* Magnetic (Standard)




