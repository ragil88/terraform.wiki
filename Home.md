# Automating Infrastructure Deployment and Configuration using Terraform, Ansible, Docker

## Requirements

* Use Terraform as IaaC to create the infrastructure.
* Use Ansible to configure host services.




Terraform Version Configuration and Variables for AWS VPC and Subnets.



```terraform
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 3.0.0"
    }
  }
}
# Variables
variable "vpc_cidr" {
  type    = string
  default = "10.161.0.0/24"
}

variable "subnet_cidrs" {
  type    = list(any)
  default = ["10.161.0.0/26", "10.161.0.64/26", "10.161.0.128/26"]
}

variable "instance_count" {
  type    = number
  default = 3
}
```

Terraform Configuration for AWS VPC, Subnets, Internet Gateway, and Route Table

Below Terraform configuration creates an AWS VPC, subnets, internet gateway, and route table. It also uses data sources to retrieve the details of availability zones and an Ubuntu Amazon Machine Image (AMI). The configuration uses variables for VPC and subnet CIDR blocks and instance count to make it more flexible and reusable. The internet gateway is associated with the VPC, and a route table is created to route all traffic to the internet gateway. Finally, the route table is associated with the subnets.

```terraform
# Data Sources
data "aws_availability_zones" "available" {
  state = "available"
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-bionic-18.04-amd64-server-*"]
  }
}

# Network Resources
resource "aws_vpc" "vpc" {
  cidr_block = var.vpc_cidr
}

resource "aws_subnet" "subnets" {
  count             = length(var.subnet_cidrs)
  vpc_id            = aws_vpc.vpc.id
  cidr_block        = element(var.subnet_cidrs, count.index)
  availability_zone = element(data.aws_availability_zones.available.names, count.index)
}

# Create an internet gateway
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.vpc.id
}


# Create a route table
resource "aws_route_table" "rtb" {
  vpc_id = aws_vpc.vpc.id

  # Route all traffic to the internet gateway
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }
}

# Associate the route table with the subnets
resource "aws_route_table_association" "rtb_association" {
  count          = length(var.subnet_cidrs)
  subnet_id      = element(aws_subnet.subnets.*.id, count.index)
  route_table_id = aws_route_table.rtb.id
}

```