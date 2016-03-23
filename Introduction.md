splonebox is an open source network assessment tool with focus on modularity. It offers an ongoing analysis of a network and its devices. One major design decision features development of custom plugins.

# Motivation

Supervisory Control And Data Acquisition (SCADA) is the buzzword that summarizes devices of Industry Control Systems (ICS). These devices are highly specialized on controlling industry processes like production lines or even hole plants. Typically an ICS consists of Programmable Logic Controllers (PLCs), actuators and sensors. It is common, that industry networks also consist of additional devices like Human-Machine-Interfaces (HMI) or gateways

# Architecture

The splonebox consists of three components, which communicate through a central API. On the one hand, there is a core component that enforces security. On the other hand, we have several plugins, that do the actual work. Using this API the plugins are able to communicate with the splonebox core or even with other plugins.

<img src="https://raw.githubusercontent.com/wiki/splone/splonebox-core/images/network.png" width="400px">