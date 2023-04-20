# Automating Infrastructure Deployment and Configuration using Terraform, Ansible, Docker

## Requirements

### 1. Use Terraform as IaaC to create the infrastructure.
### 1. Use Ansible to configure host services.




* Terraform Version Configuration and Variables for AWS VPC and Subnets.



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

* Terraform Configuration for AWS VPC, Subnets, Internet Gateway, and Route Table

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

* Generating and Downloading an SSH Key Pair in Terraform

Below code defines the resources required to generate an RSA 4096-bit SSH key pair and download the private key to the Terraform execution directory. 

_Note: The provisioner commands differ for Windows and Linux machines, I used a Windows machine to create and execute the scripts, hence Linux blocks are commented._




```terraform
# Generate ssh key pair
resource "tls_private_key" "ssh_key" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "aws_key_pair" "ssh_key" {
  key_name   = "ssh_key"
  public_key = tls_private_key.ssh_key.public_key_openssh
}

data "aws_key_pair" "ssh_key" {
  key_name = aws_key_pair.ssh_key.key_name
}

# To download the private key to the terraform execution directory.

# When executing from Linux machines uncomment the below lines and 
comment the windows section
/*
resource "null_resource" "download_ssh_key" {
  provisioner "local-exec" {
    command = "echo '${tls_private_key.ssh_key.private_key_pem}' > ssh_key.pem"
  }
}
*/

# When executing from Windows machines.
resource "null_resource" "download_ssh_key" {
  provisioner "local-exec" {
    interpreter = ["PowerShell", "-Command"]
    command     = "Set-Content -Path ssh_key.pem -Value '${tls_private_key.ssh_key.private_key_pem}'"
  }
}

```

* Security Group and Hostname Configuration

Below code creates a security group to allow inbound traffic to ALB. Additionally, it sets the hostname for the instances using a data source called `template_file`. The template file varies based on the operating system of the instances (Linux or Windows). 

_Note: Here also I have added a block of code to uncomment if running from Linux._

```terraform

# Create a security group for the ALB & Instances
resource "aws_security_group" "lb_sg" {
  name        = "lb-sg"
  description = "Security group for the ALB"
  vpc_id      = aws_vpc.vpc.id

  # Allow inbound traffic from anywhere on port 80
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  #Allow inbound traffic from anywhere on port 22
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Allow outbound traffic to anywhere on any port
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Set host names for the instances
# for linux
/*
data "template_file" "user_data" {
  count = var.instance_count
  template = file("${path.module}/user_data.tpl") 
  vars = {
    hostname = "server${count.index + 1}"
  }
}
*/

# for windows
data "template_file" "user_data" {
  count = var.instance_count
  template = file("${path.module}\\user_data.tpl")
  vars = {
    hostname = "server${count.index + 1}"
  }
}
```


