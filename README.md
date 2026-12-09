# Uniview - OpenStack Billing, User Panel and Dashboard, Cluster Engine, Backup and Recovery Solution
This repository serves as a central location for artifacts and documentation related to the deployment of the ComputingStack Uniview OpenStack Billing and Comprehensive User Console suite. It contains necessary components for installation and ongoing operations, including Kubernetes deployment Helm charts, docker-compose files, configuration scripts, database schemas, and process documentation required to establish a fully functional cloud portal integration. The repository also functions as a ticketing system for logging and tracking issues and facilitating communication between the ComputingStack team and clients.

Uniview is a comprehensive solution that offers multiple key solutions for OpenStack infrastructure, such as modern and responsive user panel and dashboards, public cloud Billing, clustering that OpenStack Joins OpenStack, workload protection by backup and disaster recovery. It is designed for both public and premium private clouds use cases.

It's worth to mention Uniview lately (Mid-2026) extended the platform to be comprehensive Kubernetes solution too, named as Uniview Pod Hub, polished for AI use cases, with one platform offering cluster as a service by CAPI, multi-tenant K8s with namespace as a service, Pod as a service. Uniview Kubernetes solution can run alone with or without OpenStack. Multi-tenant solution of Uniview has been visioned to enable a fast AI workload deploy for AI developers with no Kubernetes skill required, and GPU slicing and billing to minutes without paying for whole cluster. Uniview platform is ready to onboard those AI template such as Jupyter, Kimi k3, vLlama, Qwen at a click. 

Key Features and Missions




## 1. OpenStack Billing Solution End-to-End
   
Uniview provides a production-ready billing solution tailored for OpenStack infrastructure. Supporting two most popular metering way by Cloudkitty or Uniview Collector which interfacs directly with OpenStack’s RabbitMQ, Uniview captures every relevant events to ensure end-to-end metering accuracy. Its agile rating engine delivers near real-time data and transparent consumption trends to end users. 
For financial settlement, Uniview integrates with major payment gateways to automate charge-backs and invoices, supporting both pre-pay and post-pay models. While Uniview is a complete standalone solution, it offers the flexibility to integrate with community tools like Ceilometer, Gnocchi, or Cloudkitty to reduce operational costs without being mandatory. 
By leveraging these standard components, Uniview avoids vendor lock-in and provides a sustainable billing framework for diverse services, including VMs, Swift object storage, Ceph RGW, and Database-as-a-Service (DBaaS).

## 2. Premium User Console And Dashboards

Uniview provides a modern alternative to OpenStack Horizon and Skyline, focusing heavily on user experience (UX). Our goal is to offer visually enriched interfaces and a "one-click away" experience that meets the sophisticated infrastructure management needs of modern enterprises. Uniview engineering has nearly redesigned and rewritten every services of OpenStack with orchetrated API interaction to meet the expectations of 'Modern, Sophisticate, Complete and Automated'.

## 3. Key Functionalities that Make Up Open-Source Upstream Production Ready

Uniview bridges the gap between basic infrastructure and high-end cloud automation by integrating critical features like data backup and event scheduling directly into the platform. These 'one-click' tools eliminate the need for complex third-party integrations, significantly reducing engineering costs and time-to-market while ensuring the quality of high-demand workloads. 

To streamline daily operations, Uniview offers a comprehensive metrics and monitoring suite that serves as a global entry point for both administrators and developers. This end-to-end solution includes: 
- Business-level Dashboards for tracking infrastructure health and resource discovery.
- Per-object Metrics for real-time debugging and performance optimization.
- Unified Monitoring tailored for hosted clouds and OpenStack-as-a-Service models. 

Uniview also provides a pre-built Kubernetes Dashboard, delivering a seamless experience for managing both OpenStack and Kubernetes—the industry’s leading infrastructure technologies—within a single, cost-effective platform. By consolidating these expensive standalone features into one interface, Uniview ensures a premium, integrated experience without the burden of multi-vendor overhead. 


## 4. Clustering of Multi-OpenStack into One Brand, One Portal, One-Sign in and One Bill

Uniview Clustering is a pioneering solution in the industry that helps CSP to have multi-OpenStack, multi-sites and multi-regions solution in an easy way when they don't need share anything.  "Shared Nothing" and multiple Openstack are the most viable OpenStack model over its resiliency of surviving from cascading failures, in the meanwhile engineering and maintenance cost is lowest in comparison with shared components of keystone or database etc. But many custers have issues of usability when too many crednetials, too many user consoles, separate logining. Uniview has those well covered by one console, one credentials to access many clusters. Plus Uniview vault workload-in-motion feature, instances at one OpenStack can be instantly moved to 2nd OpenStack if it joined Uniview, for disater recovery or workload balancing in near real time. All are multi-tenancy and no admin permission is needed.

Uniview recent innovation well improved its capability of integrating many various OpenStack clusters in plug and play mode, regardless of they share keystone or share nothing, the versions (e.g. one is newer, others are old), features, mutli-regions or single region. With Uniview-IDP, and Uniview-core together, a cluster can be added instantly to serve Enterprise user by as simple as adding a user to a group. When a cluster becomes obsolete, it can be safely removed without disrupting overall stability. Uniview IDP can be a perfect integration point of enterprise SSO, with OPENID or SAML too without requiring each workload cluster to support OPENID, neither SAML. The accomodation of dynamic can help Enterprise agility, esp. at early phase of OpenStack adoption when clusters are formed for different purposes. Technically implemented:

**Abstraction:** One console, One credential, One-time sign in to access many nothing shared OpenStacks.

**Hot-Swapping Infrastructure:** Administrators can add or decommission clusters as needed without affecting the user base. To the end user, the cloud remains a single, continuous service regardless of one backend OpenStack changes. Migrating VM from one to another OpenStack is fully facilitated by one click like live migraiton by tenant user without need of admin permission.

**Federated Identity:** Uniview integrates easily with enterprise identity providers like OpenID, Microsoft Entra ID, and Active Directory.

**SSO Readiness:** By using Single Sign-On (SSO), users sign in once to the CMP and gain access to authorized resources across any connected cluster.

**Self Password Recovering:** by multiple steps of verification, users can recover password automatically without reaching out to administrators

**Hierarchical Management:** It implements a true organization concept, allowing enterprise managers to handle their own Group Management and permissions via self-service. 

**Security & Automation:** The platform simplifies critical security tasks such as enforcing Multi-Factor Authentication (MFA) and enabling self-service password resets, drastically reducing the burden on IT support teams. 

## 5. Uniview Vault, Native OpenStack Workload Backup and Mobility Solution

Uniview Vault is backup and mobility solution over open source to accomplish OpenStack‑native workload protection, whether for disaster recovery or simply rolling a workload back to a prior state. In response to the industry call for well‑integrated, rather than highly complex, siloed, and proprietary backup solutions, Uniview Vault is an alternative lightweight solution to accomplish one of the most desirable features through an orchestrating wrapper. On backup and disaster recovery, Uniview turns complex DRS service today into a commodity alike service by making it consistent, efficient, low cost and frictionless (between users and cloud administrators). Along with Uniview clustering capability, moving workload from OpenStack A to OpenStack B, when they don't share anything, is just a few clicks away. Instant and reliable, they serve enterprise use case a DRS solution with geodistributed backup at cost of nothing. It features:

**Recover Cross OpenStack Clusters** One click to backup from one and recover to another OpenStack, even with nothing shared between clusters
One click, yes, that what it literally is by one-click to have instances replicated and stood up in remote OpenStack. 

**All Multi-tenancy and Self-Service** Multi-tenancy and seamlessly integrated into user console

**No Intrusive Integration** Easiest in the industry without intrusive integration with OpenStack controller/compute

**Low Operation Cost** Manageable, transparent, operable, and affordable — a perfect balance of open source and thin proprietary engineering

**High Consistency** Highest standard of source application consistency while agentless to ensures best recoverability through orchestrated OS freezing and thawing

More details can be found: https://www.computingstack.com/uniview-vault


   
## 6. Enhanced Day 2 Operations

Uniview emphasizes features for "Day 2" activities (ongoing operations), such as comprehensive monitoring, an integrated ticketing system, extensive dashboards, enriched metric visualizations, and enhanced Ceph and Kubernetes management interfaces. These premium features exceed standard open-source offerings.


Uniview is a ready-to-go solution for monetizing OpenStack environments, suitable for small-to-medium public clouds and large enterprise deployments. By utilizing Uniview, organizations can save significant in-house engineering costs.
The solution has been rigorously developed over several years and is currently stable and low-maintenance. It is highly customizable for service providers looking to differentiate their offerings. Uniview works with all OpenStack installs and is an ideal fit for enterprise clouds requiring hierarchical organization support and high security standards. It also meets critical public cloud requirements such as billing, user management/registration, tenant isolation, and security needs.

The current repo is a place for artifacts and install manual, discussion and issues surrounding deployment of ComputingStack Uniview Openstack Portal. It includes the artifacts needed for install and daily operations, such as kubernetes deploy helm charts, docker-compose, configuration and Database releated scripts, process, customizations etc, in order to stand up a proper cloud portal integration.



The curent repositary serves as well a ticketing system for logging new issue, tracking hisotrical issue, communication between Computingstack team and clients.

# Pricing and Uniview Business Model

With above general understanding, the second question might be on business model, e.g. you might wonder if Uniview is open source or free edition. Uniview vision has been to enrich OpenStack ecosystem by providing a thin layer of proprietary over OpenStack, so users can have the perfect balance between Open-Source freedom and quality differentiators. We strive to provide the best affordability by this low maintenance, last mile solution, so that it doesn't change the nature of open source based solution overall. There are many features such as white labelling and self service discovering etc to configure itself etc to make Uniview  adaptable, eventually bring down cost.  Also Uniview has a process ready for quick per customer build packaging by compiling, docker image distribution, separate email, theme, message, locale and language packs templates etc. With a few hours efforts for details clarifying, a customer can possibly get a fully cut-for per business packaging ready.

Uniview comes in with mission in mind to bring down the total cost of an open source cloud with necessary tools, utilites and filling last mile engineering gaps that open source community will not fill. Uniview has been developed and polished in agile mode through extensive industry partnerships. 

You may also find Uniview is not a market promotion agreesive business. Yes, Uniview is more developers and fun driven. Infrastructure, esp Cloud has never been a quick process. Sustainability is the first priority that we pursue. We facilitate by providing many online necessary supports for self-paced testing, integration etc, and for serious OpenStack deploys, you will go only when you feel confident.  An agile  team if not fully standby beforehands, will provide services when the need comes in.

There are also some free editions provided, and free license for non-profit organizations. And we trust a partner oriented collaboration with transparency to drive the success to have a win-win on both sides. Any way just write to us for more details or a quote!

# Is Uniview Right For You?

Uniview is engineered for enterprise-grade and large clouds where market differentiation is paramount. It is a proven catalyst for providers aiming for regional leadership, specifically designed to overcome obstacles like limited scalability, brand fragmentation, and complex integration hurdles. Whether you are scaling horizontally—expanding from 2,000 to 10,000+ cores—or vertically—launching high-value services like GPU clusters, Kubernetes, and advanced cloud storage—Uniview provides the operational and billing framework to move from "available" to "production-ready." 

The Uniview platform is a battle-tested solution built on years of continuous development and validated by large-scale enterprise deployments. Rather than relying on abstract theory, the platform has evolved through nearly 100 real-world customer interactions to resolve actual pain points and operational challenges. Thousands of iterations and bug fixes ensure exceptional reliability, optimized performance, and robust security—hardened by practical application and ready right out of the box.

Uniview is the ideal choice for organizations with a long-term initiative. By partnering with us, you leverage our continuous investment in R&D to stay competitive for years to come, benefiting from new feature releases without the burden of internal development. For those with established systems, Uniview’s unmatched agility allows for seamless migration and integration, often requiring zero changes to your existing consoles or billing logic.

New packaging of Uniview is not white-labelling any more, a common requirement for small-scale VPS providers,  to favor a more polished experience of CLOUD defined by massive scale and diverse service offerings.  While we have moved beyond simple rebranding, we still provide the 'hit-the-ground-running' speed that white-labelling clients expect. We achieve this through our automated delivery pipelines and optimised distro packaging, ensuring quick adaptation without sacrificing depth. For non-enterprise users and startups, Uniview remains an ideal choice whenever a reliable technical partnership is more valuable than a basic rebrand

# Get Help

1. Leave question, or comments on the current github pages! Our community manager will hop on and respond shortly!
2. Visit https://www.computingstack.com, or contact through https://www.computingstack.com/conact

# Get Installed with docker-compose with just a couple easy steps
Docker-compose is generic and the best get-started step for Uniview install. Once single docker host install is successful, various other deployments will be just a short adjustment to that particular hosting requirements over local docker install process. Below process are applicable to both Uniview free edition (or called based edition) and enterprise 
edition

Prerequistes:

1: OpenStack backend is up. The minimal requirement is to have Keystone running.

2: Prepare docker host with necessary docker-ce and docker-compose (Standalone is ok) preinstalled

3: Prepare mysql or maria database engine or reuse any of those pre-created, such as install by "sudo apt install mysql-server" on a Ubuntu host

Steps:

Step 1: Create database and user, grant the user to access the database from docker hosts

Step 2: Edit the credentials needed in the docker-compose file as environment variables 

Step 3: Service is up: "docker-compose up"

Further details, please refer to: https://github.com/ComputingStack/Uniview-OpenStack-Portal/tree/main/docs

# Automated Install with Ansible
Ansible based install with Uniview Core and Collector is a recommended way when automation is needed for frequent install/uninstall one or more Uniview instances.  

Prerequistes:

1: OpenStack backend is up. The minimal requirement is to have Keystone running.

2: Prepare your ansible console host with ansible binary and ansible docker plugin installed

2: Prepare docker host with necessary docker-ce preinstalled

3: Prepare mysql or maria database engine or reuse any of those pre-created, such as install by "sudo apt install mysql-server" on a Ubuntu host

Steps:

Step 1: Create database and user, grant the user to access the database from docker hosts

Step 2: Edit the credentials needed in ansible-playbooks variables 

Step 3: Service Core is up: "ansible -i ventory uniview_uniview.yml"

Step 4: Service Collector is up: "ansible -i ventory uniview_uniview_collector.yml"

Further details, please refer to: https://github.com/ComputingStack/Uniview-OpenStack-Portal/tree/main/docs


# Get Started with Kubernetes helm charts
Below process are applicable to both Uniview free edition (or called based edition) and enterprise 
edition

Step 1: OpenStack backend is up. The minimal requirement is to have Keystone running.

Step 2: Prepare Kubernetes cluster or get proper access for where to host your portal service

Step 3: Prepare mysql or maria database engine or reuse any of those that was pre-created

Step 4: Create database and user, grant the user to access the database from K8s hosts

Step 5: K8s service is up

# Resources:



Uniview Official page: https://www.computingstack.com/openstack-billing

Uniview install demo with docker-compose: https://youtu.be/KLinQ-vprPk

Install docs: https://github.com/ComputingStack/Uniview-OpenStack-Portal/tree/main/docs

Customization Docs: 

