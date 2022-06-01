# PAP: Platform for Process Automation, a (very) brief overview

This post aims at presenting a brief overview of our platform for process automation. After reading it, you will understand how we can help you boost the automation of processes in your company.

## What problem are we targeting?

<img src="https://user-images.githubusercontent.com/4369840/168965767-1865f513-ea2d-458d-82b4-abe8b33a98c3.jpg" alt="Houston we have a problem" width="350" align="left" />
In spite of the huge amount of money and effort that has been invested in IT solutions, the reality is that, for many companies, most of their critical business processes are still being conducted without the support of agile, modern, and user-friendly software systems. 
Have you ever heard about processes that are conducted through emails exchange, phone calls, and manual integration between systems?

This scenario may lead to several problems such as:
* *Productivity*: It is hard to understand how resources (humans and/or machines) are performing!
* *Optimization*: How can we improve processes if they are not explicit? It is hard to improve business operations without knowing bottlenecks, fail points, etc.
* *Integration*: executing system to system integrations via copy-paste, emails, text files,  etc. is costly and error-prone.
* *Accountability*: it's hard to pinpoint which resource (human/machine) is right when something wrong happened during the execution of a process.

I've just mentioned a few problems but I'm sure we can increase this list with many other issues and the most difficult should be to pick the one that affects your company the most. 
So, if you are facing problems like those in your company, you are not alone. 
It's quite the opposite. We see these pains in almost every client that reaches us and we believe that the solution involves the automation and systematization of their processes.

## How to solve such problems? Let's build more KIPApps!

We believe that processes should be supported by specialized systems.
In this context, a Process-Aware Information System (PAIS) fills this gap since it manages and executes operational processes involving people, applications, and information sources. PAIS requirements are described using process models such as BPMN, where activities, resources, decisions, events, and their relationships can be used to describe the flow of work.
Thus, having the process model as a first-class citizen helps to solve natively most of the problems mentioned before.
In our proposal, we took a step further and built a platform that supports the development of PAIS applications that executes on top of an open-source process engine.
We name such a category of applications as KIPApp (which stands for *Knowledge Intensive Process Application*).
Below you can see some views from a demo KIPApp named TravelPlan Application.

![TravelPlanApp](https://user-images.githubusercontent.com/4369840/169856648-a64f1eae-1e62-44ec-bda1-118d84d8ae5e.jpg)

<!-- Why are we different from other players and why do we believe our solution is soo good? -->

## Our proposal for boosting the development KIPApps

We developed a platform, named Process Automation Platform (PAP), that allows us to **build modern process-aware applications in a competitive way**. 
Wait a minute, *"modern process-aware application"* and *"competitive way"*? Too good to be true right?!
So let's dive into this a little bit. 

### Modern Process-Aware Applications

<img src="https://user-images.githubusercontent.com/4369840/169358776-338ea729-b4a8-4100-b772-7c685fdd768b.jpeg" alt="Modern Applications with VueJS and SpringBoot" width="350" align="right" />

We have an extensive experience in building web applications based on modern development tools and frameworks that allow 
the construction of systems with rich user interface (UX), focused on DevOps and cloud-native distribution, seamlessly integrated with third-party applications through messaging and REST API, etc.


Modern Process-Aware applications should provide light, fast, user-friendly, and rich interfaces on top of a reliable and scalable API where users manage (execute, view, query, delegate, etc) their tasks. In such an environment, the tasklist should allow users (process participants) to interact with the business process seamlessly.


Our KipApp is then based on one of the most modern tool stacks in the software industry:
**VueJS** and **Spring Boot**.

> **Disclaimer**: We don't want to be too technical in this post. 
For that reason, we will only talk about two of the main technologies that compose our architecture. If you are interested in a detailed discussion of our architecture, you can check this [post](architecture).

**VueJS** is a front-end framework for building single-page applications that has many advantages such as: 
_Simplicity_,
_Component-based Architecture and Reusability_, 
_High performance_,
_Vast Documentation_,
_Cross-platform and Responsiveness_,
_Vibrant Community_, and
_Huge Ecosystem_ (there are many available components and libraries ready to use).
Again, we don't want to be too technical in this post (you can find a great article about VueJS [here](https://www.monocubed.com/blog/advantages-of-vue-js/)) but the message that we would like to give you here is that VueJS is such an amazing framework for building beautiful and modern web applications and that, along with Angular and React, VueJS represents almost the entire market share of solutions for this niche.

**Spring Boot** is a framework based on Java and Spring that is used to build the back-end layer of our applications and its benefits include:
_Fast and easy prototyping and development of backend services_,
_Reduced amounts of source code_,
_Many out-of-the-box functionalities_,
_Simple setup and management_,
_Large Ecosystem_ (since SpringBoot is ultimately a Java-based framework, there is almost certainly a library to do anything you might need one day. And if not, we can build it for you),
_Industry pattern and player_,
_Easier to recruit and hire developers_,
_Passionated community that supports the technology_,
 and _Many training programs focused on the technology_.
In case you are not familiar with Spring Boot and Java you can find a great article
[here](https://springtutorials.com/twelve-reasons-to-use-spring-framework/).

Now that we talked about what we are developing (process-aware applications based on modern tools and frameworks) let me show you the best part: how we are building such applications in a competitive way.

### In a competitive way: Kip4You Process Automation Platform (KIP4You PAP)

Our solution for building KIPApps is based on the [AgileKIP Process Automation Platform](https://agilekip.github.io/pap-documentation/), an open-source platform hosted by the AgileKIP Research Group.
Our proposal extended the open-source platform and is composed of three components as depicted in the figure below:

* A Reference Architecture
* A Generator
* A Sofware Development Process

![kip4you-overview](https://user-images.githubusercontent.com/4369840/168964002-1ff8d3cd-40a5-4e3a-8949-a438014d18d9.jpeg)


### Reference Architecture

The reference architecture (RA) represents the backbone of a KIPApp and is composed of the following elements: *Native Features*, *Extensions*, and *Connectors*.

* **Native Features** are common features already provided by the reference architecture (that means you don't have to repeat the code of these features in each KIPApp). Examples of native features include 
*Advanced Task List*, 
*Start-Process*, 
*Process Instances Dashboard*, 
*Management of the deployed processes*, 
*User Management*, etc. This post [here](native-features) discusses in more detail the native features present in a KIPApp.
* **Extensions** are components that allow seamless integration of the KIPApp with the Camunda process engine. 
* **Connectors** are components that allow the application to quickly integrate with the external world. Examples of connectors include 
*Email Connector* used to automatically send email throughout the process execution, 
*RestAPI Connector* to integrate with other systems through Rest APIs, 
*JMS Connector* to carry out communication through messaging, 
*AWS Connectors* that allow integration with the main AWS services. 
The main idea behind these elements is to reuse the most common integration components through a sophisticated and highly configurable set of connectors.

### Generator

The KIP4You Generator is a tool to quickly generate, develop, & deploy KIPApps.
It's an extension of the JHipster Generator (technically it's a JHipster blueprint) that overrides many sub generators and provides its own templates and functionalities.
The KIP4You Generator is a key tool in our solution because it accelerates the development process by scaffolding a huge amount of code that without the generator it would be coded manually.

### SCRUB4PA

The SCRUB4PA (*SCRUB for Process Automation*) is a software development process that defines how we build a KIPApp. It is based on agile practices and encompasses _Phases_, _Activities_, _Roles_, _Artifacts_, _Templates_, and _Tools_ used throughout the development of a KIPApp.

These three components together compose our Platform for Process Automation and allow us to build modern web applications in a competitive way.


## PAP Timeline

The PAP was originally derived from an academic research agenda conducted by the _[AgileKIP Group](http://agilekip.org)_ that focuses on _Knowledge Intensive Processes_. 
In 2018, we released the first version of the platform (_PAP 1.0_) and in 2019 we conducted the first POC (Proof of Concept) in the industry. In 2020, we launched the second version of the platform (_PAP 2.0_) that has been used since then to automate dozens of processes.
The third release of the platform (_PAP 3.0_) was just released and among the new features, we can mention the SCRUB4PU and support for modularization. 
But that's a subject for another post. 

![PAP Timeline](https://user-images.githubusercontent.com/4369840/169871674-f434fc2f-5087-40de-aa8c-107efe392047.png)

<!--
## Cases in the industry

We have been using our platform in the industry since 2019 to develop KIPApps for a variety of industries and sectors to automate processes. 
Below is a very short description of two of these examples:


* **Quotation Process**: a process for a procurement area that performs the pricing of 4 different types of services with the suppliers. 
The automation of the quotation process replaced a messy exchange of multiple emails and phone calls for an organized sequence of forms and automatic emails. For this process, we also implement integrations that assertively define relevant information for the process, such as distance between two locations and toll fees, reducing input divergences by users through the processes. 

* **Dispute Process**: allows the customer to protest the values and conditions of the contracted services in a simplified and unified way, with information validated through integration with the company's accounting and operating systems. This solution has transformed this area and brought many gains to the company and its customers.
-->


## Summary

The lack of proper systems to support the execution of organizational processes is still a problem present in many organizations and our mission at KIP4You is to help such companies by developing process-aware applications focused on their business.
In this post, we presented a very brief overview of the KIP4You Process Automation Platform (PAP), a platform based on an open-source solution that boosts the development of a category of applications that we called KIPApp.
Do not hesitate to contact us if you are interested in trying our platform for automating and systematizing your company's critical processes. 
We are very excited about our solution and we look forward to having the opportunity to talk a little more about it.





 


