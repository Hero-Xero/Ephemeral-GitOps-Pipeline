# Ephemeral GitOps Pipeline

A "zero-touch" local GitOps environment designed to instantly spin up, deploy to, and tear down a production-grade Kubernetes cluster. This project eliminates configuration drift and manual deployments by using Git as the single source of truth for both infrastructure and application state.

## Key Features

- Automated deployment from Git repositories
- Temporary environment provisioning
- Self-cleaning mechanism for resource management
- GitOps principles for declarative infrastructure
- Used Vagrant to automate creating a VM
- ArgoCD continuously monitors and applies changes from GitHub.

## Stack

| Domain                  | Tool                     | Purpose                                                                 |
|-------------------------|--------------------------|-------------------------------------------------------------------------|
| Infrastructure as Code  | Vagrant & Libvirt (KVM) | Automates the creation of an isolated Debian 12 VM.                     |
| Configuration Management| Ansible                  | Provisions the VM, installs dependencies, and bootstraps the cluster.  |
| Container Orchestration | K3s                      | A lightweight, production-ready Kubernetes distribution.               |
| Continuous Delivery     | ArgoCD                   | Declarative GitOps controller that synchronizes the cluster state with GitHub. |

## Prerequisites

Ensure you have the following installed on your host machine:

- **Vagrant** (v2.2.0+)
- **Libvirt / KVM** (Hypervisor)
- **Ansible** (for provisioning)
- **kubectl** 

## Quick Start

To reproduce this environment locally:

1. Fork the repo
2. Clone it to your local device
3. Edit the repoURL (line 67) in `setup.yml` to match your repo's fork
4. Run `vagrant up`