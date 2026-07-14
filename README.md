# Azure VNet, Subnet & NSG - Infrastructure as Code with Bicep

## Overview
This project provisions core Azure networking infrastructure - a Virtual Network (VNet), Subnet, and Network Security Group (NSG) - using Bicep, Azure's native Infrastructure as Code (IaC) language.

## Architecture
- NSG (my-nsg): A network security group with an inbound rule allowing SSH traffic (port 22).
- VNet (my-vnet): A virtual network with address space 10.0.0.0/16.
- Subnet (my-subnet): A subnet (10.0.1.0/24) within the VNet, associated with the NSG for traffic control.

## Why Bicep?
Instead of manually creating resources through the Azure Portal, this project defines infrastructure as code - enabling version control, repeatability, and automated deployment.

## Prerequisites
- Azure CLI installed and authenticated (az login)
- An active Azure subscription

## Deployment Steps

1. Clone this repo:

git clone https://github.com/leelamanasa-bhimanadhuni/azure-vnet-bicep.git
cd azure-vnet-bicep

2. Create a resource group:

az group create --name rg-vnet-project --location centralindia

3. Deploy the Bicep template:

az deployment group create --resource-group rg-vnet-project --template-file main.bicep

## Result
Successfully provisions a secured virtual network foundation, ready to host additional Azure resources (VMs, App Services, etc.) in future projects.

## Tech Stack
Azure Bicep, Azure CLI, Azure Virtual Network, Network Security Groups

## Author
Bhimanadhuni Leela Manasa
