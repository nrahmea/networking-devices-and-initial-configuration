# Module 2: Cloud and Virtualization

## Module Objective

**Explain the characteristics of virtualization and cloud services.**

This module introduces cloud services and cloud models, explains the difference between cloud computing and virtualization, reviews traditional dedicated-server infrastructure, and describes virtualization, its benefits, and hypervisors.

---

## 1. Cloud and Cloud Services

### Data Centers and Cloud Providers

Data centers are large facilities that provide substantial amounts of power, cooling, and bandwidth. Only very large companies can afford to build and operate their own data centers. Many smaller organizations lease services from cloud providers instead.

### Cloud Service Models

| Model | Full Name | General Description |
|---|---|---|
| **SaaS** | Software as a Service | Software applications are delivered as a service. |
| **PaaS** | Platform as a Service | A platform is provided as a service. |
| **IaaS** | Infrastructure as a Service | Infrastructure resources are provided as a service. |

### Four Primary Cloud Models

| Model | Description | Key Characteristics |
|---|---|---|
| **Public Cloud** | Cloud-based applications and services are available to the general population. | Uses the internet; services may be free or pay-per-use. |
| **Private Cloud** | Cloud services are intended for a specific organization or entity. | Can be built on an organization's private network, which may be expensive to build and maintain, or managed externally with strict access security. |
| **Hybrid Cloud** | Two or more clouds are connected using a single architecture while each remains a separate object. | Example: combining public and private clouds; access can depend on user rights. |
| **Community Cloud** | A cloud is created for exclusive use by a specific community. | Functions are customized for the community's needs, such as healthcare organizations with special authentication and confidentiality requirements. |

---

## 2. Cloud Computing and Virtualization

Cloud computing and virtualization are related, but they are **not the same thing**.

**Virtualization is the foundation of cloud computing** in the widely implemented cloud model described by the course.

Virtualization means creating a virtual rather than physical version of something, such as a computer. For example, a Linux computer can run as a virtual machine on a Windows PC.

---

## 3. Dedicated Servers

Historically, enterprise servers consisted of a server operating system—such as Windows Server or Linux Server—installed on specific physical hardware.

The server's resources were dedicated to the service it provided:
- RAM
- Processing power
- Hard-drive space
- Network interface

### Examples of Dedicated Server Roles

| Server Role | Purpose/Example |
|---|---|
| Web Server | Provides web services |
| Email Server | Provides email services |
| SQL Server | Database services |
| File Server | Stores and provides files |
| DHCP Server | Provides DHCP services |
| Active Directory (AD) Server | Directory services |
| AAA RADIUS Server | Authentication-related services |
| Network Management Server (NMS) | Network management |

### Problems with Dedicated Servers

**Single Point of Failure (SPOF):** If a component of a dedicated server fails, the service provided by that server becomes unavailable.

**Server Sprawl:** Dedicated servers could be underused and sit idle while waiting to provide their particular service. This wastes energy and occupies more space than necessary for the amount of service delivered.

---

## 4. Virtualization and Server Consolidation

Virtualization allows multiple virtual machines to run on fewer physical servers. This is known as **server consolidation**.

Instead of requiring a separate physical server for every service, multiple virtual machines can share the resources of a physical host through a hypervisor.

The course describes an example in which 100 physical servers can be consolidated into virtual machines running on 10 physical servers using hypervisors.

### Virtual Machines (VMs)

A virtual machine is a virtualized computer. Each VM runs a complete and separate operating system and receives access to virtualized hardware resources, including:
- CPU
- Memory
- Disk controllers
- Network interface cards (NICs)

---

## 5. Advantages of Virtualization

Virtualization can reduce overall costs and provide additional operational benefits.

### Cost Reduction

| Benefit | Explanation |
|---|---|
| **Less Equipment** | Server consolidation requires fewer physical devices and lowers maintenance costs. |
| **Less Energy** | Fewer physical servers reduce power consumption and cooling costs. |
| **Less Space** | Consolidation reduces the amount of physical floor space required. |

### Additional Benefits

| Benefit | Explanation |
|---|---|
| **Easier Prototyping** | Self-contained labs on isolated networks can be created quickly for testing and prototyping network deployments. |
| **Faster Server Provisioning** | Creating a virtual server is faster than provisioning a physical server. |
| **Increased Server Uptime** | Virtualization platforms may provide advanced redundant fault-tolerance features. |
| **Improved Disaster Recovery** | Enterprise platforms can help test and automate failover before a disaster occurs. |
| **Legacy Support** | Virtualization can extend the life of operating systems and applications, giving organizations more time to migrate to newer solutions. |

---

## 6. Hypervisors

A **hypervisor** is a program, firmware, or hardware layer that adds an abstraction layer on top of physical hardware.

This abstraction layer creates virtual machines that can access the physical machine's resources, such as CPU, memory, disk controllers, and NICs. Each VM runs a complete and separate operating system.

### Type 1 Hypervisor — Bare Metal

A Type 1 hypervisor is installed **directly on the hardware**.

Characteristics:
- Also called a **bare-metal hypervisor**.
- Installed directly on server or networking hardware.
- Provides VMs with direct access to hardware resources.
- More efficient than hosted architectures.
- Improves scalability, performance, and robustness.
- Commonly used on enterprise servers and data-center networking devices.

### Type 2 Hypervisor — Hosted

A Type 2 hypervisor is installed **on top of an existing operating system**.

Characteristics:
- Also called a **hosted hypervisor**.
- The computer running the hypervisor is called the **host machine**.
- The existing OS may be Windows, macOS, or Linux.
- Additional operating-system instances are installed inside the hypervisor.
- A major advantage is that management-console software is not required.

### Type 1 vs. Type 2

| Feature | Type 1 | Type 2 |
|---|---|---|
| Installation | Directly on hardware | On top of an existing OS |
| Other name | Bare metal | Hosted |
| Host OS required | No host OS layer | Yes |
| Typical use | Enterprise servers and data centers | Desktop virtualization and lab environments |
| Hardware access | Direct | Through the host OS layer |

---

## 7. Course Lab

### Install Linux in a Virtual Machine and Explore the GUI

The lab uses a desktop virtualization application, such as VirtualBox, to:
1. Install a Linux operating system in a virtual machine.
2. Explore the Linux graphical user interface (GUI).

This demonstrates how a separate operating system can run inside a virtual machine on a physical computer.

---

## 8. Key Concepts Quick Reference

| Term | Meaning |
|---|---|
| **Cloud Computing** | Services and resources provided through a cloud provider. |
| **Data Center** | A facility providing large amounts of power, cooling, and bandwidth for computing infrastructure. |
| **SaaS** | Software as a Service. |
| **PaaS** | Platform as a Service. |
| **IaaS** | Infrastructure as a Service. |
| **Public Cloud** | Cloud services made available to the general population. |
| **Private Cloud** | Cloud services intended for a specific organization or entity. |
| **Hybrid Cloud** | Two or more clouds connected through a single architecture but remaining separate objects. |
| **Community Cloud** | Cloud designed for a specific community's needs. |
| **Dedicated Server** | Physical server resources dedicated to a particular service. |
| **Single Point of Failure** | A component failure that makes the service provided by that server unavailable. |
| **Server Sprawl** | Underused dedicated servers consuming unnecessary energy and space. |
| **Server Consolidation** | Hosting workloads on fewer physical servers through virtualization. |
| **Virtualization** | Creating a virtual version of a physical resource, such as a computer. |
| **Virtual Machine (VM)** | A virtualized computer running a complete and separate operating system. |
| **Hypervisor** | A layer that abstracts physical hardware and creates/hosts virtual machines. |
| **Type 1 Hypervisor** | Bare-metal hypervisor installed directly on hardware. |
| **Type 2 Hypervisor** | Hosted hypervisor installed on top of an existing operating system. |

---

## 9. What I Learned

After completing this module, I can:
- Explain what data centers provide and why smaller organizations may lease cloud services.
- Identify SaaS, PaaS, and IaaS.
- Distinguish public, private, hybrid, and community cloud models.
- Explain how cloud computing and virtualization are related.
- Describe traditional dedicated-server infrastructure.
- Explain single points of failure and server sprawl.
- Describe server consolidation and virtual machines.
- Identify cost and operational advantages of virtualization.
- Explain the purpose of a hypervisor.
- Distinguish Type 1 bare-metal hypervisors from Type 2 hosted hypervisors.
- Install Linux in a VM and explore its GUI as part of the course lab.

---

## Module Summary

Cloud services allow organizations to lease computing services and infrastructure rather than building and maintaining all of their own facilities and equipment. Virtualization is a key technology behind widely implemented cloud computing, allowing multiple virtual machines to share physical hardware.

Virtualization supports server consolidation, reducing equipment, energy use, and space while also enabling easier prototyping, faster provisioning, improved uptime, disaster recovery, and legacy support. Hypervisors provide the abstraction layer that creates and runs virtual machines, with Type 1 hypervisors running directly on hardware and Type 2 hypervisors running on an existing operating system.
