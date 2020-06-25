# Architecture and moving parts

## Definitions
* Server - The physical or virtual machine hosting the K3s Manger & Node.
* Client - The physical or virtual machine from which Ansible is run.
* Ansible - A cross platform, dev-ops automation tool. - Runs on the client and connects to the Server to bootstrap the server.
* Cluster - a collection of one or more managers and nodes working together
* Node - A physical or virtual machine hosting pods
* Pod - a collection of containers that function as a single unit. Often a Pod represents a single Application or service.
* Manager - A Physical or Virtual machine acting as the management interface for your cluster.

## Ansible
Ansible is used to bootstrap a k3s manager & node on the 'server'

## k3s - Kubernetes Implementation
k3s is a 'micro' kubernetes implementation from Rancher Labs.

## Rancher - Web UI for managing a Kubernetes cluster