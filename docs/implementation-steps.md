# Project Implementation Steps

## Step 1: Create VPCs

Created two VPCs with non-overlapping CIDR blocks:

* VPC A: 10.10.0.0/16
* VPC B: 10.20.0.0/16

## Step 2: Create Subnets

Created:

* One public subnet in VPC A.
* One private subnet in VPC A.
* One private subnet in VPC B.

## Step 3: Configure Internet Gateway

Created and attached an Internet Gateway to VPC A.

## Step 4: Configure Route Tables

Configured local routes and the required VPC peering routes.
Configured the public route table with an Internet Gateway route.

## Step 5: Create Security Groups

Created separate security groups for the bastion host and private application instances.

## Step 6: Launch EC2 Instances

Launched:

* ewb-bastion in the public subnet.
* ewb-app-a in the private subnet of VPC A.
* ewb-app-b in the private subnet of VPC B.

## Step 7: Establish VPC Peering

Created a peering connection between VPC A and VPC B and confirmed its status as Active.

## Step 8: Connectivity Testing

Bastion SSH and private EC2 connectivity tests are pending successful verification.
The test results will be updated after testing.

