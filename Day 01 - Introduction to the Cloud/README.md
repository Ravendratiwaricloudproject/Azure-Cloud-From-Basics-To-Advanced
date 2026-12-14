# Introduction to the Cloud #

# Before the cloud…
If you needed a server, you had to:

1. Buy physical servers (physical computers) and other hardware
2. Set up a server room or data center to keep the servers
3. Install and configure the operating system and software
4. Set up networking
5. Maintain and monitor the hardware
6. Replace hardware when it became outdated
7. Hire a full IT team to manage the infrastructure

And this was not just for servers, but also for:
1. Databases
2. Storage
3. User management
4. Security

Problems with this approach:
1. Very expensive
2. Time-consuming
3. Wasted money when servers were idle
4. Difficult to scale when users increased

# What is Cloud?
The cloud refers to a global network of remote servers that store, process, and manage data, run applications for devices and computers, and deliver content and services over the internet. Instead of relying on personal computers or local storage to handle everything, cloud services allow users to access data and computing resources from anywhere and at any time, with an internet connection.

The main purpose of the cloud is to provide on-demand access to computing resources and services over the internet. This includes a wide range of services such as servers, application, storage, databases, networking, analytics, and intelligence. The cloud allows users and organizations to use these resources without having to manage physical servers or run applications on their own computers.


# What does mean by Global Network of Remote Servers?

A global network of remote servers is a collection of computers located somewhere else and connected to each other, that provide computing resources and services to users over the Internet.



# Examples of Cloud services:
You already use cloud services every day:
1. Google Drive / Dropbox → Cloud Storage
2. Gmail / Outlook → Cloud Email
3. Netflix / Spotify → Cloud Streaming
4. Microsoft 365 / Adobe Creative Cloud → Cloud Software

# What is Cloud Computing?
Cloud computing is the on-demand delivery of IT resources over the Internet with pay-as-you-go pricing.

In other word:
Cloud computing is a combination of cloud and computing, where cloud refers to remote servers accessed over the internet, and computing refers to data processing, storage, and networking performed using those servers.

Note: In the cloud computing, the term “compute” describes the concepts and objects related to software Computation.

# Why do we need Cloud Computing?
Suppose we are hosting a website without cloud computing:
we would need to:
1. Buy expensive servers
2. Estimate how many users will visit
3. Handle traffic spikes
4. Pay even when servers are not used

 Cloud solves all of this by providing:
 1. Pay only for what you use
 2. Automatic scaling
 3. No hardware management
 4. High availability

# What is Region?
Region is a geographic area where cloud data centers are located.
1. Each region is isolated from other regions
2. A region contains multiple Availability Zones
3. Example: East US, West Europe, Asia Pacific etc.

# What is Availability zone (AZ)?
Each Region has multiple, Isolated locations known as availability zone (AZ).
1. AZ is a physically separate data center.
2. AZ has its own power, cooling, and networking.
3. It is Designed for high availability and fault tolerance.
If one AZ fails, others continue working.

# Who Are Cloud Providers?
 Cloud Providers are companies that:
 1. Build huge data centers
 2. Install servers, networking, cooling, electricity
 3. Create cloud services
 4. Make them accessible over the internet
Examples: AWS, Microsoft Azure, Google Cloud Platform etc.

In the cloud area… If you need a server, you can:
1. Create it in the cloud within minutes
2. Use it as you wish
3. Pay for what you use
4. Shut it down when not needed
5. Automatically maintained, patched, secured, monitored.

# Characteristics of Cloud Computing:
1. On-Demand Self Service:
   It is the primary feature of the cloud provider by which we can create our account and use any services.
   No human interaction is needed for resource provisioning.
   Resource can be provisioned (created) with a click of a button.
   Provisioning is available 24/7

2. Broad Network Access:
   Resources can be accessed from anywhere at any time using the network
    No physical access is required at any time.	

3. Resource Pooling: It is a pool of computing resources that can be dynamically allocated to users or customers as needed. In resource pooling, multiple customers services can run on shared physical infrastructure, which helps to reduce costs.
Physical resources such as CPU, memory, storage, and networking are shared among customers. The cloud provider's infrastructure automatically determines which physical resources to allocate to a customer's services.
Some cloud services also provide dedicated or isolated physical resources for customers that need more isolation.

5. Rapid Elasticity:
   Resources can be scaled up and down as needed, automatically.
   No need to purchase resources for a one-time peak scenario.
  
6. Pay-per-use Pricing:
   Payment is done only for resources actually used. such as, Server time / DB storage / Function calls etc.
   Payment method for cloud computing those charges based on uses.
   Server time by the second.
   No need to invest money in non-used resources.

7. Monitoring:
   We can monitor our services and billing etc.

# Types of Clouds:

1. Public Cloud:
   
   The Public cloud is a subscription base service that offered to any and all customers who want similar services. The cloud is set up in the public network and     Managed by large companies. it is Accessible through the internet and Available to all clients and users. However, Clients have no access to underlying     infrastructure.

4. Private Cloud:
   
   A cloud set up in an organization’s premises and Managed by the organization’s IT team. private cloud is Accessible only in the organization’s network and       Available to users from the organizations.

 - Private Cloud → Used by one organization.  

3. Hybrid Cloud:

   It is a mixture of Public and Private Cloud. In Hybrid cloud, Application is running in a combination of different computing environment that share information    to each other. Hybrid Cloud set up in an organization’s premises… but also connected to the public cloud. Workload can be separated between the two clouds
   i.e. Sensitive data in the organization’s premises, public data in the public cloud. Usually managed by the public cloud, but not always.

6. Community Cloud:
   
   A Community means, Cloud infrastructure can be shared between multiple organizations that have similar needs or requirements.
    Suppose there are 5 banks:
      
      Bank A

      Bank B

      Bank C

      Bank D

      Bank E

     All these banks need cloud services with  high security and must follow similar  banking rules and regulations.
     Instead of each bank having its own separate cloud, they can share one cloud environment designed specifically for banks.

     So: 5 banks → One shared cloud → Used only by those banks

     This is called a Community Cloud.

- Community Cloud → Used by a specific group with common requirements



# Types of Cloud Services:
1. IaaS (Infrastructure as a Service):
   The cloud provider provides the underlying infrastructure, including: Compute, Networking, Storage.


   The client is responsible for: Operating System, Middleware, Runtime, Applications, Data. Most common example: Virtual Machines (VMs)/Instances.
   
3. PaaS (Platform as a Service):
   The cloud provider provides a platform for running applications, including: Compute. Networking, Storage, Runtime environment, Scaling, Redundancy, Security, Updates, patching, and maintenance.
   
   The client only needs to bring the application code. Most common examples:
   In Azure: Web Apps (Azure App Service) and In AWS: Elastic Beanstalk
   
   In PaaS:
   The cloud provider manages the runtime and infrastructure required to run the web application.
   The client uploads the code, and the application runs automatically.
   The client does not have access to the underlying virtual machines.


5. SaaS (Software as a Service): A software application that runs completely in the cloud. The user does not need to install anything on-premises or on their local machine. The software provider takes care of updates, patches, scalability, redundancy, security, and maintenance.

   Common SaaS examples:
   Microsoft 365 Or Salesforce
