# Remiges ServerSage

Remiges ServerSage is an extension of the proven open source application, Prometheus, which implements an observability framework for your systems. Remiges ServerSage extends Prometheus, enables the observability to extend to application health metrics, and offers extended alerts and notifications.

## Where ServerSage fits in

Remiges has built ServerSage as a set of extensions and plug-ins to Prometheus, and offers the complete system, with consulting and operational support. Remiges ServerSage makes Prometheus more accessible and more valuable.

[Prometheus](https://prometheus.io/) is already a proven and mature open source framework for observability and monitoring. However, there is a cultural divide between the community which uses observability systems to monitor the health of systems, and the business application development community. The former community is usually focused on servers, networks, and other infrastructure components, and the latter is unaware about extending frameworks like Prometheus to gather insights about business applications.

The first contribution of ServerSage is to provide a prescriptive standard and libraries to allow business application designers to get the benefit of Prometheus. Java or Go programmers writing web service calls can include observability metrics into their application from Day 1, not retroactively after problems need to be diagnosed. ServerSage encourages programmers to include instrumentation into business logic code from the design stage itself, and this changes how programmers view their applications. Latency, frequency, even business metrics like value or price volatility of various business attributes can be exported in real time to ServerSage, and this allows extraction of unprecedented levels of insight about both the application behaviour and business behaviour. Business directors can see real-time graphs of the sale of long-sleeve shirts per minute, without using conventional BI tools or data warehouses. And system managers can see the drift in the latency of a critical report-generation stored procedure over the last few months.

ServerSage also includes an extended set of channels to send out alerts and notifications, and a more sophisticated set of alert mechanisms, and extends the foundation to deliver a more application-specific report display GUI.

Remiges also offers infrastructure and application monitoring as productised services, from a shared operations centre, for infrastructure and applications, using ServerSage.

## The ServerSage suite

ServerSage includes the following as extensions to Prometheus
* libraries in Go and Java to capture metrics of business applications from within their application code, by calls to functions which act as agents and exporters for Prometheus
* extended GUI for reporting and data visualisation
* a standardised setup and configuration plan and checklist for medium and large sized installations, with two-tier servers and data stores
* consultancy services, professional services, and a monitoring service from our shared operations centre for your infrastructure and applications.

Our roadmap includes client libraries for Go and Java. Other languages may be added to the roadmap later.

## Open source

Remiges ServerSage is the intellectual property of Remiges Technologies Pvt Ltd. It is being made available to you under the terms of the [Apache Licence 2.0](https://opensource.org/license/apache-2-0/).

We build products which we use as part of the solutions we build for our clients. We are committed to maintaining them because these are our critical assets which form our technical edge. We will be happy to offer consultancy and professional services around our products, and will be thrilled to see the larger community use our products with or without our direct participation. We welcome your queries, bug reports and pull requests.

## Remiges Technologies 

[Remiges Technologies Pvt Ltd](https://remiges.tech) ("Remiges") is a private limited company incorporated in India and controlled under the Companies Act 2013 (MCA), India. Remiges is a technology-driven software projects company whose vision is to build the world's best business applications for enterprise clients, using talent, thought and technology. Remiges views themselves as a technology leader who execute projects with a product engineering mindset, and has a strong commitment to the open source community. Our clients include India's three trading exchanges (who are among the largest trading exchanges in the world in terms of transaction volumes), some of the top ten broking houses in India, both of India's securities depositories, Fortune 500 MNC manufacturing organisations, cloud-first technology startups, and others.
