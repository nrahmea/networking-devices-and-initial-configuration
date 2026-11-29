# Module 2: Cloud and Virtualization

## Overview

This module explained cloud services and virtualization, including cloud service models, cloud deployment models, dedicated servers, server consolidation, virtualization benefits, and hypervisors.

The module objective was to **explain the characteristics of virtualization and cloud services**.

---

## 1. Cloud and Cloud Services

Data centers are large facilities that provide substantial power, cooling, and bandwidth. The course notes that only very large companies can afford to build and operate their own data centers, while smaller organizations often lease services from cloud providers.

### Cloud Service Models

| Model | Full Name | General Description |
|---|---|---|
| SaaS | Software as a Service | Software applications delivered as a service. |
| PaaS | Platform as a Service | A platform provided as a service. |
| IaaS | Infrastructure as a Service | Infrastructure resources provided as a service. |

### Cloud Models

The course introduces four primary cloud models:

| Cloud Model | Description |
|---|---|
| Public Cloud | Applications and services are made available to the general population. Services may be free or use a pay-per-use model, and the public cloud uses the internet to provide services. |
| Private Cloud | Services are intended for a specific organization or entity. It may be set up on the organization's private network, which can be expensive to build and maintain, or managed externally with strict access security. |
| Hybrid Cloud | Two or more clouds—for example, a public cloud and a private cloud—remain separate objects but are connected through a single architecture. Access can vary according to user access rights. |
| Community Cloud | A cloud created for exclusive use by a specific community, with functions customized for that community's needs. The course gives healthcare organizations as an example of a community with specific authentication and confidentiality requirements. |

---

## 2. Cloud Computing and Virtualization

Cloud computing and virtualization are related, but they are not the same.

**Virtualization is the foundation of cloud computing** in the most widely implemented cloud model described by the course.

Virtualization means creating a virtual rather than physical version of something, such as a computer. An example is running a Linux computer inside a Windows PC.

### Dedicated Servers

Historically, enterprise servers often had a server operating system installed directly on specific hardware. The server's RAM, processing power, and disk space were dedicated to the service it provided.

Examples of dedicated server roles covered in the course include:

- Web server
- Email server
- SQL server
- File server
- DHCP server
- Active Directory (AD) server
- AAA RADIUS server
- Network Management Server (NMS)

Dedicated servers could be underused because they might sit idle while waiting to provide their specific service. They also consumed energy and occupied physical space.

### Problems with Dedicated Server Setups

| Problem | Description |
|---|---|
| Single Point of Failure | If a component fails, the service provided by that server becomes unavailable. |
| Server Sprawl | Dedicated servers can be underused while consuming power and space, resulting in more equipment than necessary for the amount of service being provided. |

---

## 3. Advantages of Virtualization

Virtualization enables **server consolidation**, allowing fewer physical devices to host multiple virtualized workloads.

### Cost and Resource Benefits

| Benefit | Description |
|---|---|
| Less Equipment | Server consolidation requires fewer physical devices and lowers maintenance costs. |
| Less Energy | Consolidating servers lowers power and cooling costs. |
| Less Space | Fewer physical servers reduce required floor space. |

### Additional Benefits

| Benefit | Description |
|---|---|
| Easier Prototyping | Self-contained labs on isolated networks can be created quickly for testing and prototyping network deployments. |
| Faster Server Provisioning | Creating a virtual server is faster than provisioning a physical server. |
| Increased Server Uptime | Virtualization platforms may provide advanced redundant fault-tolerance features. |
| Improved Disaster Recovery | Enterprise platforms can help test and automate failover before a disaster occurs. |
| Legacy Support | Virtualization can extend the life of operating systems and applications, providing more time to migrate to newer solutions. |

---

## 4. Hypervisors

A **hypervisor** is a program, firmware, or hardware that adds an abstraction layer on top of physical hardware.

The abstraction layer creates virtual machines (VMs). VMs can access the physical machine's hardware resources, including:

- CPUs
- Memory
- Disk controllers
- Network Interface Cards (NICs)

Each VM runs a complete and separate operating system.

Virtualization can consolidate many physical servers into fewer physical servers. The course gives the example of consolidating 100 physical servers as virtual machines on 10 physical servers using hypervisors.

### Type 1 Hypervisor — Bare Metal

A Type 1 hypervisor is also called a **bare-metal hypervisor** because it is installed directly on the hardware.

- Installed directly on server or networking hardware
- Provides direct access to hardware resources
- Commonly used on enterprise servers and data center networking devices
- Can improve scalability, performance, and robustness compared with hosted architectures

### Type 2 Hypervisor — Hosted

A Type 2 hypervisor is software that creates and runs VM instances.

- Installed on top of an existing operating system such as macOS, Windows, or Linux
- The computer running the hypervisor is called the **host machine**
- Additional operating systems are installed as VMs on top of the hypervisor
- A major advantage noted by the course is that separate management-console software is not required

### Type 1 vs. Type 2

| Characteristic | Type 1 | Type 2 |
|---|---|---|
| Other Name | Bare metal | Hosted |
| Installation | Directly on hardware | On top of an existing OS |
| Typical Context | Enterprise servers and data centers | Desktop virtualization and hosted VM environments |
| Hardware Access | Direct access to hardware resources | Operates through the host OS |
| Course-Highlighted Benefit | Scalability, performance, and robustness | No separate management console software required |

---

## 5. Course Lab

### Install Linux in a Virtual Machine and Explore the GUI

The lab involved installing a Linux operating system in a virtual machine using a desktop virtualization application such as VirtualBox.

After installation, the lab explored the Linux graphical user interface (GUI).

**Lab objectives:**

- Install Linux inside a VM
- Use desktop virtualization software
- Explore the installed Linux GUI

---

## Skills Developed

### Cloud Computing

- Understanding cloud computing and cloud services
- Distinguishing SaaS, PaaS, and IaaS
- Understanding public, private, hybrid, and community cloud models
- Understanding why organizations may lease services from cloud providers

### Virtualization

- Understanding virtualization and virtual machines
- Understanding server consolidation
- Recognizing single points of failure and server sprawl
- Understanding the benefits of virtualization
- Understanding the role of a hypervisor
- Distinguishing Type 1 and Type 2 hypervisors

### Practical Skills

- Installing Linux in a virtual machine
- Using desktop virtualization software
- Exploring a Linux graphical interface

---

## Key Takeaways

- Cloud services allow organizations to lease services rather than build and maintain all infrastructure themselves.
- SaaS, PaaS, and IaaS are the cloud service models introduced in the module.
- Public, private, hybrid, and community clouds are the four primary cloud models.
- Virtualization creates virtual versions of computing resources and is a foundation of cloud computing.
- Server consolidation reduces equipment, energy consumption, and physical space requirements.
- Virtualization can improve prototyping, server provisioning, uptime, disaster recovery, and legacy support.
- Hypervisors create and manage virtual machines and provide hardware abstraction.
- Type 1 hypervisors run directly on hardware, while Type 2 hypervisors run on top of an existing operating system.
