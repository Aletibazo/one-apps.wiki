# Overview

[MinIO](https://min.io/docs/minio/linux/index.html) is an object storage solution that provides an Amazon Web Services S3-compatible API and supports all core S3 features. MinIO is built to deploy anywhere - public or private cloud, baremetal infrastructure, orchestrated environments, and edge infrastructure.

This appliance deploys a Single-Node Single-Drive or a Single-Node Multi-Drive MinIO instance running on Ubuntu, using the latest stable MinIO DEB.

## Download

The latest version of MinIO appliance can be downloaded from the OpenNebula public Marketplace:

* TODO add links

## Components

| Component                 | Version                      |
| ------------------------- | ---------------------------- |
| Ubuntu                    | 22.04 LTS                    |
| MinIO                     | RELEASE.2024-05-10T01-41-38Z |
| Contextualization package | 6.10.0                       |

## Requirements

* OpenNebula version: >= 6.4
* [Recommended Memory](https://min.io/docs/minio/linux/operations/checklists/hardware.html#minio-hardware-checklist-memory): 32GB
* Minimum disks for Single-Node Multi-Drive: 4 disks, 8 disks recommended

Next: [MinIO Quick Start](minio_quick)
