# Regions and Availability zone

* AWS has regions all around the world (like us-east-1). Regions are connected to each other using AWS Private network
* Each region has multiple availability zones (usually 3, min-2, max-6) like us-east-1a, us-east-1b
* Each availability has one or more data centers with redundant power, networking, and connectivity. Each availability zone is separate from the other so they are isolated from disasters. Availability zones are connected to each other with high bandwidth, ultra-low latency network
* Almost all AWS Consoles are region scoped (except IAM, S3, etc.)
* Edge locations - Content is delivered to the users with low latency 

# How to choose an AWS region?
* Compliance
* Proximity to customers: Latency
* Availablity of services within a regions: Services are not available in all regions
* Pricing: Pricing varies from region to region