# Introduction_to_DevOps

## Table of Contents

- [Introduction](#introduction)
- [What Is DevOps?](#What-Is-DevOps-?)
- [Benefits of DevOps](#Benefits-of-DevOps)
- [Traditional Approach vs. DevOps](#Traditional-Approach-vs-DevOps)
- [Adopting DevOps Model](#Adopting-DevOps-Model)
- [What Is Agile?](#What-Is-Agile?)
- [DevOps vs Agile](#DevOps-vs-Agile)
- [DevOps with Agile](#DevOps-with-Agile)
- [DevOps: Architecture, Lifecycle, and Essential Tools](#DevOps-Architecture-Lifecycle-and-Essential-Tools)
  - [DevOps Architecture](#DevOps-Architecture)
  - [DevOps Lifecycle](#DevOps-Lifecycle)
  - [DevOps Tools](#DevOps-Tools)
- [Introduction to DevSecOps](#Introduction-to-DevSecOps)
  - [What Is DevSecOps?](#What-Is-DevSecOps?)
  - [DevOps Vs. DevSecOps](#DevOps-Vs-DevSecOps)
  - [Six Pillars of DevSecOps](#Six-Pillars-of-DevSecOps)
  - [OWASP DevSecOps Guidelines](#OWASP-DevSecOps-Guidelines)
  - [DevSecOps Architecture](#DevSecOps-Architecture)
 - [DevSecOps Tools](#DevSecOps-Tools)
 - [Summary](#Summary)
 


---

## Introduction

Welcome to **01_Introduction_to_DevOps**. Before diving into Jenkins itself, it’s important to understand the **DevOps Foundations: Version Control and CI/CD with Jenkins** and how modern build and automation practices evolved.

In this lecture, we will:

* Apply DevOps concepts to improve collaboration between development and operations teams, enhancing software quality and deployment frequency.
* Comprehend how DevOps and Agile methodologies work together in software development to enhance project flexibility and speed up the product release cycles.
* Identify the key aspects of how to transition from traditional approach to DevOps for software development.
* Utilize DevSecOps approaches to build a secure CI/CD pipeline.

👉 By the end of this lecture, you’ll have a strong foundation to appreciate **why CI/CD exists** and how tools like Jenkins fit into the bigger picture.

---

## What Is DevOps?

It is a software development practice or mindset that promotes collaboration between development and operations. The aim of DevOps is to optimize the development cycle and ensure continuous delivery of high quality software reducing the time to market.

![Alt text](/Docs/images/devops_lc.png)

---

## Benefits of DevOps

1. Speed --> Increases workflow speed resulting in reduction of time-to-market.
2. Efficiency --> Streamlines transitions of stages of lifecycle and task management in the pipeline.
3. Communication --> Enhances team collaboration via a centralized system.
4. Reliability --> Helps achieve consistent project delivery by a robust infrastructure.
5. Quality --> Helps in continuous improvement of project quality through iterative enhancements.
6. Consistency --> Promotes consistency in workflow and results through iterations.
7. Agility --> Responds proactively to changes and enhances planning effectiveness.
8. Adaptability --> Ensures efficient real-time response to changes and issues.

---

## Traditional Approach vs. DevOps

| **Aspect**             | **Traditional Approach**                   | **DevOps**                                         |
| ---------------------- | ------------------------------------------ | -------------------------------------------------- |
| **Focus**              | Improves infrastructure only               | Improves infrastructure and application            |
| **Speed**              | Slower recovery and releases               | Faster recovery and releases                       |
| **Development model**  | Linear model                               | Continuous integration and deployment              |
| **Teamwork**           | Focuses on specific functions without cross-team collaboration | Emphasizes a collaborative approach where different teams work together |

---

## Adopting DevOps Model

👉 Continuous integration --> Merging multiple code changes into a central repository to allow developers to improve software quality.

👉 Continuous delivery --> Automating building, testing, and deployment of code for feature releases. 

👉 Monitoring and logging --> Monitoring application performance and logs for proactive issue detection and resolution. 

👉 Infrastructure as Code (IaC) --> Managing infrastructure using code to enable scalable and consistent deployments. 

👉 Microservices --> Designing applications as small and independent services for flexibility, scalability, and isolated deployment. 

👉 Communication and collaboration --> Fostering teamwork and communication between teams for efficient project delivery and alignment.

---

## What Is Agile?

Agile is another popular framework or approach towards optimizing SDLC. It is an iterative development process that promotes continuous iteration of development and testing throughout the project lifecycle

### Advantages of Agile

● Interactions with stakeholders and team members
● Continuous and fast delivery
● Continuous attention to technical excellence and better design
● Adaptation to the regular changing requirements
● Continuous testing and deployment

---

## DevOps vs Agile

| **Aspect**             | **Agile**                                  | **DevOps**                                         |
| ---------------------- | ------------------------------------------ | -------------------------------------------------- |
| **Focus**              | Development process, iterative progress, collaboration, and customer feedback               | Entire software delivery lifecycle, collaboration between development and operations            |
| **Principles**              | Customer collaboration, responding to change, delivering working software frequently (Agile Manifesto)               | Automation, continuous integration/continuous delivery (CI/CD), monitoring, feedback loops     |
| **Practices**  | Scrum, Kanban, Extreme Programming (XP)                               | Infrastructure as code (IaC), CI/CD, automated testing, monitoring  |
| **Teams**           | Small, cross-functional teams including developers, testers, and business analysts | Collaboration between development, IT operations, QA, and sometimes security (DevSecOps) |
| **Cycle**           | Short iterations or sprints (1-4 weeks) resulting in potentially shippable product increments | Short iterations or sprints (1-4 weeks) resulting in potentially shippable product increments |
| **Goals**           | Deliver high-quality software quickly and respond effectively to changing requirements | Improve the speed and reliability of software delivery, ensuring high-quality software can be released quickly and safely |

---

## DevOps with Agile

Below are the Relationship between Agile and DevOps

1. Replaces non-human steps using automation tools
2. Improves the collaboration between the teams
3. Automates the process and development itself to create a minimal viable product incrementally

---

## DevOps: Architecture, Lifecycle, and Essential Tools

### DevOps Architecture

The following architecture of DevOps depicts a flow of the execution for developing a software and managing large distributed applications efficiently:

👉 *Continuous development* --> Involve continuously coding and building new features or updates for software applications

👉 *Continuous testing* --> Automate testing of code changes to ensure quality and identify bugs early in the development process

👉 *Continuous integration* --> Merge code changes into a shared repository and perform automated builds and tests to detect integration issues

👉 *Continuous deployment* --> Deploy code changes automatically to testing or production environments after passing through the build and test stages

👉 *Continuous monitoring* --> Monitor application performance and infrastructure in real time to detect issues, gather insights, and ensure system reliability and performance

### DevOps Lifecycle

It is a collaborative and iterative process, focusing on delivering software that meets the specific needs of businesses and their users through regular feedback.

**1. Plan** --> Define project goals, requirements, and timelines, and create a roadmap for development tasks

**2. Code** --> Write and collaborate on code using version control systems for managing changes and revisions

**3. Build** --> Compile, integrate, and automate the build process to create executable software artifacts

**4. Test** --> Conduct automated and manual testing to validate software functionality, performance, and quality

**5. Deploy** --> Automate deployment processes to smoothly transition software to target environments

**6. Operate** --> Manage the software in production, handle incidents, and ensure system reliability and availability

**7. Monitor** --> Monitor system performance, availability, and security continuously to ensure optimal functioning and identify areas for improvement

### DevOps Tools

Below essential tools for implementing DevOps in the software development lifecycle (SDLC) are

⭕ **SCM tools** 
	For source code management (SCM), version control tools such as Git, GitHub, Subversion, TFS, and Mercurial are used.

⭕ **Software build tools**
	For automating the build process of an executable application from source code, software build tools such as Maven, Gradle, Ant, and Grunt are used.

⭕ **Testing tools**
	In continuous testing phase, the built software is continuously tested for bugs using testing tools such as Selenium, TestNG, and Junit.
	
⭕ **Integration tools**
	CI/CD pipelines are created for procuring updated source code and constructing the build into .exe format using tools such as Jenkins.

⭕ **CMT and deployment tools**
	For the deployment and operations phase, CMT and automation tools such as Jenkins, AWS Code Deploy, Chef, Puppet, Ansible, and Terraform are used.

⭕ **Monitoring tools**
	For monitoring system performance and productivity (to reduce or even eliminate downtime), monitoring tools such as Nagios, Grafana and Prometheus are used.

⭕ **Containerization tools**
	For packaging an application with its required libraries, frameworks, and configuration files to efficiently run it in various computing environments, containerization tools such as Docker and Kubernetes are used.

---

## Introduction to DevSecOps

### What Is DevSecOps?

It is an extension of DevOps practice that is used to automate, monitor, and apply security at all phases of the software and DevOps lifecycle.
It is an approach that combines application development, security, operations and Infrastructure as Code (IaC) in an automated continuous integration and continuous delivery (CI/CD) pipeline.

![Alt text](/Docs/images/devsecops_lc.png)

### DevOps Vs. DevSecOps

![Alt text](/Docs/images/opsvssecops.png)

| **Aspect**             | **DevOps**                                  | **DevSecOps**                                         |
| ---------------------- | ------------------------------------------ | -------------------------------------------------- |
| **Focus**              | Integrates development and operations  | Extends DevOps with security practices  |
| **Key components**     | CI/CD pipelines and automation tools   | CI/CD pipelines and security tools  |
| **Goals**  | Faster delivery and  collaboration | Secure and efficient software delivery |
| **Approach**           | Emphasizes automation and collaboration | Integrates security throughout SDLC |
| **Security**           | Limited focus on security aspects | Security is integrated from the beginning |

### Six Pillars of DevSecOps

⭕ **Collective responsibility**
	Implement shared responsibility to foster cohesive cloud security guided by the cloud security team

⭕ **Collaboration and integration**
	Promote collaboration to build a security-focused culture, enhancing teamwork and knowledge sharing in DevSecOps

⭕ **Logical implementation**
	Utilize a versatile security model to ensure safe application development and data integrity

⭕ **Bridging compliance and development**
	Address the compliance-development gap to identify necessary controls and implement required software measures effectively

⭕ **Automation**
	Automate security in DevSecOps to boost efficiency, reduce workloads, ensure quality checks, and cut labor costs

⭕ **Measure, manage, and execute**
	Manage security tasks skillfully during both development and post-delivery phases

### OWASP DevSecOps Guidelines

⭕ *SAST (Static Application Security Test)* --> Identify vulnerabilities in source code through static analysis without executing the program

⭕ *SCA (Software Composition Analysis)* --> Manage and assess open-source components for security risks and compliance issues

⭕ *IAST (Interactive Application Security Testing)* --> Test real-time applications during runtime to detect vulnerabilities

⭕ *DAST (Dynamic Application Security Test)* --> Assess web applications in an active state to uncover vulnerabilities and security weaknesses

⭕ *IaC scanning* --> Examine Infrastructure as Code (IaC) files like Terraform or Helm Charts to detect configuration errors and security gaps

⭕ *Infrastructure scanning* --> Evaluate the security status of infrastructure components like servers, networks, and databases for potential vulnerabilities

⭕ *Compliance check* --> Ensure systems and applications adhere to regulatory and industry-specific security standards and guidelines

### DevSecOps Architecture

| **Continuous integration (CI)** | **Continuous deployment (CD)** | **Continuous compliance (CC)** |
|---------------------------------|--------------------------------|--------------------------------|
|	• Secure code reviews			|  • Immutable infrastructure  | • Policy as code               |
|	• Secure dependency management  |  • Least privilege           | • Configuration management     |
|	• Secret scanning               |  • Security testing          | • Vulnerability scanning       |
|	• Access control                |                              | • Compliance reporting         |

---

## DevSecOps Tools

DevSecOps tools assist in early identification of security vulnerabilities during development.

👉 **Snyk** is a developer-focused security platform that scans code and dependencies for vulnerabilities, providing actionable insights and recommendations for secure coding practices and container security

👉 **OWASP ZAP (Zed Attack Proxy)** is a user-friendly, open-source DAST tool for web applications, offering manual and automated scanning to detect vulnerabilities like SQL injection and XSS.

👉 **SonarQube** is an open-source tool for continuous code quality and security inspection, seamlessly integrated into CI/CD pipelines, supporting multiple languages with static code analysis and vulnerability detection

---

## Summary

The aim of DevOps is to shrink the development cycle and ensure continuous delivery of high-quality software. Agile is an iterative development process that promotes continuous iteration of development. The aim of DevOps is to shrink the development cycle and ensure continuous delivery of high-quality software. Agile is an iterative development process that promotes continuous iteration of development.

---
