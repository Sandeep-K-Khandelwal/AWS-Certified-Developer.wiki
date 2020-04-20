# **Elastic Compute Cloud (EC2)**

EC2 is a web service that provides resizable compute capacity in the cloud. Amazon EC2 reduces the time required to obtain and boot new servers instances, allowing you to quickly scale the capacity, both up and down, as your computing requirement change. 

Amazon EC2 changes the economics of computing by allowing you to pay only for the capacity that you actually use.

**EC2 pricing options**
* **On Demand** - Allows you to pay a fixed rate by the hour (or by the second) with not commitment
  * Perfect for users that want the low cost and flexibility of Amazon EC2 without any up-front payment or long-term commitment 
  * Applications with short term, spiky or unpredictable workloads that cannot be uninterrupted
  * Applications being developed or tested on Amazon EC2 for the first time 
* **Reserved** - Provides you with a capacity reservation, and offer a significant discount on the hourly charge for an instance. 1 or 3 year terms
  * Applications with steady state or predictable usage 
  * Applications that require reserved capacity 
  * Users can pay up-front payments to reduce their computational costs even further 
    * Standard RIs - Full up-front payment with three years of contract. Up to 75% off on-demand 
    * Convertible RIs - Full up-front payment with three years of contract. Up to 54% off on-demand. This provide the capability to change the attribute of RI as long as the exchange results in the creation of RI of equal or greater value
    * Schedule RIs - Available to launch within the time window you reserve. This option allows you to match your capacity reservation to predictable recurring schedule that only requires a fraction of a day, a week, or a month
* **Spot** - Enables you to bid whatever price you want for instance capacity, providing for even greater savings if your applications have flexible start and end times 
  * Application that have flexible start and end times
  * Applications that are only feasible at very low compute prices
  * Users with an urgent need for large amounts of additional computing capacity 
* **Dedicated Hosts** - Physical EC2 server dedicated for your use. Dedicated hosts can help you reduce costs by allowing you to use your existing server-bound software licenses 
  * Useful for regularity requirements that may not support multi-tenant virtualization 
  * Great for licensing which does not support multi-tenancy or cloud deployments 
  * Can be purchased On-Demand (hourly)
  * Can be purchased as a reservation for up to 70% off the On-Demand price

