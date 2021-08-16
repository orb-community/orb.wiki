# About ORB

# **Project Orb: High-Level Description and Positioning**

**Product Name: Orb**

**1 Sentence Description: Unleash the power of dynamic edge observability**

**Longer 1 sentence description:** Orb is an observability platform that helps operators, developers, and end-users understand their networks, distributed applications, and traffic flows in real-time.

## **Short Description:**

Orb is a new kind of observability platform, fully open source and backed by NS1. Orb orchestrates network observability policies across a fleet of agents on the edge in real-time, allowing you to dynamically filter and collect precise “small data” from your global network, providing you with lightweight, immediately actionable results you can make sense of.

Orb gives you a precision instrument to collect just the observability data you are interested in, extracting the needles from the haystack at the edge.

## **Long Description:**

### **What Orb Solves for**

Orb is an observability platform that helps operators, developers, and end-users understand their networks, distributed applications, and traffic flows.

It combines concepts from the Internet of Things (IoT), Edge Compute, and high throughput stream processing to offer command of a fleet of distributed agents which can be orchestrated in real-time to summarize high volume, information-dense data streams down to lightweight, actionable data sets directly at the edge.

The fleet can be easily organized, managed, and reprogrammed in real-time to allow for a dynamic exploration of layered datasets based on filtering, analysis, and collection of a range of data provided by the modular input and analysis systems.

The platform is open-source, extensible, vendor-neutral, and cloud-native.

### **Why You Should Try Orb**

- Focuses on edge analysis, preferring “small data” style actionable metrics over collection and storage of terabytes of raw, inscrutable data: think of it as a scalpel rather than a machete
- Powerful control plane to adjust analysis and collection parameters in real time across the entire fleet
- Designed to plug in to popular observability stacks like Prometheus and Elasticsearch, plus cloud storage and data pipelines
- Visualize and automate on results both at the edge (for hyper-real time local view) or centrally in the cloud (for global view)
- Fast, reliable, secure, modular, extensible, open source

### **How Orb Works**

Orb is composed of a side-car style agent (the open source [pktvisor](https://github.com/ns1labs/pktvisor)) that performs edge analysis on network data streams, combined with an IoT-inspired central control plane and UI that provide fleet and configuration management functionality.

- **pktvisor**
    - Resource efficient agent that analyses data streams in real-time
    - Dynamic administration and configuration
    - Modular system of inputs and analysers
    - Open source project backed by NS1
- **Orb Control Plane and UI**
    - Cloud native, microservices-based architecture
    - Self-host (docker-compose or k8s) or SaaS option
    - Manages fleet of pktvisor agents, including heartbeats, tagging and grouping
    - Orchestrates data set policies to decide what data to extract from which agents
    - Central collection and exporting of summarized results that are then available for analytics, security, automation, etc
    - Provides a single pane of glass across all sensors
    - Provides a deep dive into visualizations and analytics that can help you make more effective network decisions in the future

[https://lh6.googleusercontent.com/SvEhblD_lBwzFm8KO43SgeH1K3oynbYVp562lrfXU1cIWKzXD2-VkcuWrVM5yUdUA9Xb5h1q_LOLGdGsmhGlIa7E-A2-fpRvzKpxlwXydCRi18PnHzLy8BqVbfJMXGggmmqgjOGa](https://lh6.googleusercontent.com/SvEhblD_lBwzFm8KO43SgeH1K3oynbYVp562lrfXU1cIWKzXD2-VkcuWrVM5yUdUA9Xb5h1q_LOLGdGsmhGlIa7E-A2-fpRvzKpxlwXydCRi18PnHzLy8BqVbfJMXGggmmqgjOGa)

## **Integrations**

- Native Prometheus output with Remote Write export
- JSON output for integration with almost any database or ETL
- Elasticsearch
- Grafana

## **Internal use only messaging**

## **Use Cases for Orb**

***Use Case #1***

As an operator, I want to collect key summarised network metrics from the edges of my distributed infrastructure into a single pane of glass so that I can quickly understand the health of my system. I want to be able to dynamically adjust the information I collect in real time from a central control plane. I want to visualize and automate against the results.

***Use Case #2***

As a Customer Success engineer, I want to help my IaaS customers understand and diagnose their traffic patterns and problems. I want to be able to explore data relevant to them, creating new datasets on the fly to address their concerns, with the ability to directly show them supporting evidence in the form of data and graphs.

***Use Case #3***

As a Professional Services engineer, I want to architect solutions for my clients which involves understanding their existing traffic patterns to ensure a smooth migration. I want to architect observability into the new solution, giving them the ability to understand and visualize their traffic on the new system.

## Pktvisor in 15 minutes

[pktvisor IDS 2021.pdf](https://drive.google.com/file/d/1fEydsa-suUbE9fNHo87zY88mOmbeZviU/view?usp=drivesdk)

## Architecture Overview

[Orb_Dev_Bootstrap.mp4](https://drive.google.com/file/d/1dIM1cVz79Pc2VWG-yZFp1uwBCtm9Xa2B/view?usp=drivesdk)

![About%20ORB%20be2b52315afa4f58bb6a072a7958b662/Untitled.png](About%20ORB%20be2b52315afa4f58bb6a072a7958b662/Untitled.png)

## Project Wiki

[Home · ns1labs/orb Wiki](https://github.com/ns1labs/orb/wiki)

## Videos

[https://www.youtube.com/watch?v=PwEOePOvkug&list=PLCAxS3rufJ1cv93o5VK226HEHo25fv06M&index=4](https://www.youtube.com/watch?v=PwEOePOvkug&list=PLCAxS3rufJ1cv93o5VK226HEHo25fv06M&index=4)

[GMT20210525-pktvisor+orb.m4v](https://drive.google.com/file/d/14sDxmwvMV1wF_1cBUBv3qj29Hen_thea/view?usp=drivesdk)

[027_extracting_signal_fast_traffic_analysis_and_smart_aggregation_in_global_edge_networks_shannon_weyrick_ns1_clare_gollnick_ns1.mp4](https://drive.google.com/file/d/1AjhbUjkXT5saBP6iYIZjoinYsiZ5LDaV/view?usp=drivesdk)

## Wireframes and UI

[https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FUISAO0KgBsDbrxPdtNf33B%2FOrb-Wireframes-(UX-R1.2)%3Fnode-id%3D0%253A1](https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FUISAO0KgBsDbrxPdtNf33B%2FOrb-Wireframes-(UX-R1.2)%3Fnode-id%3D0%253A1)

[https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Ffile%2F5jZNpc8JMsY2Tj3OQJzgxt%2FOrb-Product-Portal-UI%3Fnode-id%3D11%253A3](https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Ffile%2F5jZNpc8JMsY2Tj3OQJzgxt%2FOrb-Product-Portal-UI%3Fnode-id%3D11%253A3)

[https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Ffile%2F5jZNpc8JMsY2Tj3OQJzgxt%2FOrb-Product-Portal-UI%3Fnode-id%3D277%253A730](https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Ffile%2F5jZNpc8JMsY2Tj3OQJzgxt%2FOrb-Product-Portal-UI%3Fnode-id%3D277%253A730)

## NEWS

[https://ns1.com/press/ns1-releases-open-source-tool-for-network-visibility-announces-support-for-dns-over-https-to-flamethrower](https://ns1.com/press/ns1-releases-open-source-tool-for-network-visibility-announces-support-for-dns-over-https-to-flamethrower)

[https://ns1.com/labs](https://ns1.com/labs)