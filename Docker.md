# Docker  Fundamentals

### Objectives
This boot camp introduces participants to  docker and its eco system,  help them get started using docker to build,  package  and run their applications inside containers.
Intended Audience
This course is intended for budding  developers, qa and ops  professionals alike who are developing applications, writing tests or managing  deployment and intend to progress  their knowledge with the next generation container technologies to expedite the workflow.

### Pre Requisites
Linux/Unix Systems Fundaments
Familiarity with Command Line Interface (CLI)
Fundamental knowledge of editors on linux (any one of vi/nano/emacs)
Familiarity with at least one  scripting/programming language

### Systems Requisites
These are the prerequisites for each attendee.
Hardware Requirements:
Laptop/Desktop with high speed internet connection
8 GB RAM
4 CPU Cores
20 GB Disk Space available
Software Requirements:
Base Operating System : Windows / Mac OSX / Linux
Docker for Mac (On Mac)
Docker for Windows / Docker Toolbox ( On Windows)


### Course Outline
Introduction to  Docker and Containers
Setting up Learning Environment
Getting Started with Docker
Operating  Docker Containers
Dockerizing your Applications
Docker Compose – Define Micro Services Deployments/ Automate Development Envs   
Containers Data and Network  Management   
Swarm - Orchestrating Containers with   Multi Node Clusters

### Detailed Course Outline

##### Introduction to Containers and Docker
Containers vs Hypervisors
Evolution of Containers
Docker Story
Docker Architecture
Under the hood
Namespaces
Control Groups
Union File System
Libcontainer

##### Setting up Learning Environment
Setting up Docker for Mac/ Docker for Windows/ Docker Toolbox
Creating Docker Hub Account
Validating The Setup

##### Getting Familiar with Docker
Using docker shell
Connecting to docker daemon
Docker Commands
Running Ephemeral Containers
Running Interactive Containers
Running  Persistent Containers


##### Working with Containers
Launching a Applications Container with an existing image
Container Operations
Run
Inspect
Check Logs
Stop
Delete
Attach
Network Port Mapping

##### Dockerizing your Applications  - Building Docker Images with Custom Apps
Docker Image Basics
Working with Docker Hub Registry
Image Operations
List
Search
Pull
Customising Image Manually
Committing Image to Docker Hub Registry
Building Image Automatically with Dockerfile

##### Dockerfile Primer
Dockerfile Basics
Dockerfile Anatomy
Dockerfile Instructions
FROM
MAINTAINER
RUN
LABEL
ENV
ADD
COPY
EXPOSE
VOLUME
USER
WORKDIR
ONBUILD
CMD
ENTRYPOINT
Docker Compose – Launching Multi Container Micro Services Stack, Automate Dev Environments
Connecting Containers with Network Port Mappings
Linking System for Inter Container Communication
Using Docker Compose to define Launch Configs
Using Compose to launch multi container services

##### Container Data and Network Management
Managing Networks  for Containers
Three types of host networking
Bridge
None
Host
Additional Network Drivers
Managing  data with volumes


##### Creating Multi Node Cluster with Swarm
Swarm Overview
Clustering Nodes with Swarm
Using Swarm to achieve horizontal scaling
Fault Tolerance
Docker Stack Deploy
Rolling updates and Zero Downtime Deployments
