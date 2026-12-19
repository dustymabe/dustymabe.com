---
title: "Testing Elastic Fabric Adapter Connections in AWS EC2"
tags: [ aws ec2 ]
date: "2026-12-19"
draft: false
---

Recently I needed to investigate if some AMIs I help produce support
[Elastic Fabric Adapter](https://aws.amazon.com/hpc/efa/) connections
between instances in AWS. On the surface the kernel reportedly
supported it, but do you really know until you try it?

I decided to come up with a way to easily test if a given AMI supports
EFA connections. I created a OpenTofu configuration for bringing up
two instances in EC2 in a way that meets all the requirements for EFA
connections to be established between those two instances. It does this
by putting the instances in a placement group and also adding necessary
rules to the security group to allow connections between the two machines.

The configuration lives in the https://github.com/dustymabe/aws-ec2-efa-testing
repo. After cloning that repo you can join me in testing EFA.

## Bringing up instances

### AWS credentials

First, you'll need AWS access configured. One way is to set the
credentials in your environment:

```
HISTCONTROL='ignoreboth'
 export AWS_DEFAULT_REGION=us-east-1
 export AWS_ACCESS_KEY_ID=XXXX
 export AWS_SECRET_ACCESS_KEY=YYYYYYYY
```

### Initializing tofu

First initialize the directory with `tofu init`, which will download the dependencies
for this `tofu` run:

```
$ tofu init
```

### Deploying infrastructure and instances

I set my SSH public key in a `TF_VAR` so I can SSH into the deployed
instances from my home computer and then run `tofu apply` to deploy
the needed infrastructure in AWS and start the instances:

```
$ export TF_VAR_sshkey='ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMxPQXHdb2rNOgTiD8z0/rNXVne2aGeTSi4NURrjAqvA dustymabe@home26'

$ tofu apply
data.http.stream_metadata: Reading...
data.http.stream_metadata: Read complete after 0s [id=https://builds.coreos.fedoraproject.org/streams/stable.json]
data.aws_ec2_instance_type_offerings.selected: Reading...
data.aws_subnets.existing: Reading...
data.aws_region.aws_region: Reading...
data.aws_region.aws_region: Read complete after 0s [id=us-east-1]
data.aws_ec2_instance_type_offerings.selected: Read complete after 1s [id=us-east-1]
data.aws_subnets.existing: Read complete after 1s [id=us-east-1]

OpenTofu used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

OpenTofu will perform the following actions:

  # aws_eip.efa_elastic_ip[0] will be created
  + resource "aws_eip" "efa_elastic_ip" {
      + allocation_id        = (known after apply)
      + arn                  = (known after apply)
      + association_id       = (known after apply)
      + carrier_ip           = (known after apply)
      + customer_owned_ip    = (known after apply)
      + domain               = "vpc"
      + id                   = (known after apply)
      + instance             = (known after apply)
      + ipam_pool_id         = (known after apply)
      + network_border_group = (known after apply)
      + network_interface    = (known after apply)
      + private_dns          = (known after apply)
      + private_ip           = (known after apply)
      + ptr_record           = (known after apply)
      + public_dns           = (known after apply)
      + public_ip            = (known after apply)
      + public_ipv4_pool     = (known after apply)
      + region               = "us-east-1"
      + tags_all             = (known after apply)
    }

  # aws_eip.efa_elastic_ip[1] will be created
  + resource "aws_eip" "efa_elastic_ip" {
      + allocation_id        = (known after apply)
      + arn                  = (known after apply)
      + association_id       = (known after apply)
      + carrier_ip           = (known after apply)
      + customer_owned_ip    = (known after apply)
      + domain               = "vpc"
      + id                   = (known after apply)
      + instance             = (known after apply)
      + ipam_pool_id         = (known after apply)
      + network_border_group = (known after apply)
      + network_interface    = (known after apply)
      + private_dns          = (known after apply)
      + private_ip           = (known after apply)
      + ptr_record           = (known after apply)
      + public_dns           = (known after apply)
      + public_ip            = (known after apply)
      + public_ipv4_pool     = (known after apply)
      + region               = "us-east-1"
      + tags_all             = (known after apply)
    }

  # aws_instance.efa_test_node[0] will be created
  + resource "aws_instance" "efa_test_node" {
      + ami                                  = "ami-0b0669565a1420941"
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + enable_primary_ipv6                  = (known after apply)
      + force_destroy                        = false
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "m8gb.16xlarge"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = "efa_testing-keypair"
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = "efa-testing-cluster"
      + placement_group_id                   = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + region                               = "us-east-1"
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = (known after apply)
      + tags                                 = {
          + "Name" = "efa_testing-node-0"
        }
      + tags_all                             = {
          + "Name" = "efa_testing-node-0"
        }
      + tenancy                              = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)

      + capacity_reservation_specification (known after apply)

      + cpu_options (known after apply)

      + ebs_block_device (known after apply)

      + enclave_options (known after apply)

      + ephemeral_block_device (known after apply)

      + instance_market_options (known after apply)

      + maintenance_options (known after apply)

      + metadata_options (known after apply)

      + network_interface (known after apply)

      + primary_network_interface {
          + delete_on_termination = (known after apply)
          + network_interface_id  = (known after apply)
        }

      + private_dns_name_options (known after apply)

      + root_block_device (known after apply)

      + secondary_network_interface (known after apply)
    }

  # aws_instance.efa_test_node[1] will be created
  + resource "aws_instance" "efa_test_node" {
      + ami                                  = "ami-0b0669565a1420941"
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + enable_primary_ipv6                  = (known after apply)
      + force_destroy                        = false
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "m8gb.16xlarge"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = "efa_testing-keypair"
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = "efa-testing-cluster"
      + placement_group_id                   = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + region                               = "us-east-1"
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = (known after apply)
      + tags                                 = {
          + "Name" = "efa_testing-node-1"
        }
      + tags_all                             = {
          + "Name" = "efa_testing-node-1"
        }
      + tenancy                              = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)

      + capacity_reservation_specification (known after apply)

      + cpu_options (known after apply)

      + ebs_block_device (known after apply)

      + enclave_options (known after apply)

      + ephemeral_block_device (known after apply)

      + instance_market_options (known after apply)

      + maintenance_options (known after apply)

      + metadata_options (known after apply)

      + network_interface (known after apply)

      + primary_network_interface {
          + delete_on_termination = (known after apply)
          + network_interface_id  = (known after apply)
        }

      + private_dns_name_options (known after apply)

      + root_block_device (known after apply)

      + secondary_network_interface (known after apply)
    }

  # aws_internet_gateway.efa_gw will be created
  + resource "aws_internet_gateway" "efa_gw" {
      + arn      = (known after apply)
      + id       = (known after apply)
      + owner_id = (known after apply)
      + region   = "us-east-1"
      + tags_all = (known after apply)
      + vpc_id   = (known after apply)
    }

  # aws_key_pair.efa_keypair will be created
  + resource "aws_key_pair" "efa_keypair" {
      + arn             = (known after apply)
      + fingerprint     = (known after apply)
      + id              = (known after apply)
      + key_name        = "efa_testing-keypair"
      + key_name_prefix = (known after apply)
      + key_pair_id     = (known after apply)
      + key_type        = (known after apply)
      + public_key      = "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMxPQXHdb2rNOgTiD8z0/rNXVne2aGeTSi4NURrjAqvA dustymabe@home26"
      + region          = "us-east-1"
      + tags_all        = (known after apply)
    }

  # aws_main_route_table_association.efa_route_association will be created
  + resource "aws_main_route_table_association" "efa_route_association" {
      + id                      = (known after apply)
      + original_route_table_id = (known after apply)
      + region                  = "us-east-1"
      + route_table_id          = (known after apply)
      + vpc_id                  = (known after apply)
    }

  # aws_network_interface.efa_eni[0] will be created
  + resource "aws_network_interface" "efa_eni" {
      + arn                       = (known after apply)
      + enable_primary_ipv6       = (known after apply)
      + id                        = (known after apply)
      + interface_type            = "efa"
      + ipv4_prefix_count         = (known after apply)
      + ipv4_prefixes             = (known after apply)
      + ipv6_address_count        = (known after apply)
      + ipv6_address_list         = (known after apply)
      + ipv6_address_list_enabled = false
      + ipv6_addresses            = (known after apply)
      + ipv6_prefix_count         = (known after apply)
      + ipv6_prefixes             = (known after apply)
      + mac_address               = (known after apply)
      + outpost_arn               = (known after apply)
      + owner_id                  = (known after apply)
      + private_dns_name          = (known after apply)
      + private_ip                = (known after apply)
      + private_ip_list           = (known after apply)
      + private_ip_list_enabled   = false
      + private_ips               = (known after apply)
      + private_ips_count         = (known after apply)
      + region                    = "us-east-1"
      + security_groups           = (known after apply)
      + source_dest_check         = true
      + subnet_id                 = (known after apply)
      + tags_all                  = (known after apply)

      + attachment (known after apply)

      + connection_tracking_specification (known after apply)
    }

  # aws_network_interface.efa_eni[1] will be created
  + resource "aws_network_interface" "efa_eni" {
      + arn                       = (known after apply)
      + enable_primary_ipv6       = (known after apply)
      + id                        = (known after apply)
      + interface_type            = "efa"
      + ipv4_prefix_count         = (known after apply)
      + ipv4_prefixes             = (known after apply)
      + ipv6_address_count        = (known after apply)
      + ipv6_address_list         = (known after apply)
      + ipv6_address_list_enabled = false
      + ipv6_addresses            = (known after apply)
      + ipv6_prefix_count         = (known after apply)
      + ipv6_prefixes             = (known after apply)
      + mac_address               = (known after apply)
      + outpost_arn               = (known after apply)
      + owner_id                  = (known after apply)
      + private_dns_name          = (known after apply)
      + private_ip                = (known after apply)
      + private_ip_list           = (known after apply)
      + private_ip_list_enabled   = false
      + private_ips               = (known after apply)
      + private_ips_count         = (known after apply)
      + region                    = "us-east-1"
      + security_groups           = (known after apply)
      + source_dest_check         = true
      + subnet_id                 = (known after apply)
      + tags_all                  = (known after apply)

      + attachment (known after apply)

      + connection_tracking_specification (known after apply)
    }

  # aws_placement_group.efa_placement_group will be created
  + resource "aws_placement_group" "efa_placement_group" {
      + arn                = (known after apply)
      + id                 = (known after apply)
      + name               = "efa-testing-cluster"
      + partition_count    = (known after apply)
      + placement_group_id = (known after apply)
      + region             = "us-east-1"
      + spread_level       = (known after apply)
      + strategy           = "cluster"
      + tags               = {
          + "Name" = "efa_testing-placement-group"
        }
      + tags_all           = {
          + "Name" = "efa_testing-placement-group"
        }
    }

  # aws_route_table.efa_internet_route will be created
  + resource "aws_route_table" "efa_internet_route" {
      + arn              = (known after apply)
      + id               = (known after apply)
      + owner_id         = (known after apply)
      + propagating_vgws = (known after apply)
      + region           = "us-east-1"
      + route            = [
          + {
              + carrier_gateway_id         = ""
              + cidr_block                 = "0.0.0.0/0"
              + core_network_arn           = ""
              + destination_prefix_list_id = ""
              + egress_only_gateway_id     = ""
              + gateway_id                 = (known after apply)
              + ipv6_cidr_block            = ""
              + local_gateway_id           = ""
              + nat_gateway_id             = ""
              + network_interface_id       = ""
              + odb_network_arn            = ""
              + transit_gateway_id         = ""
              + vpc_endpoint_id            = ""
              + vpc_peering_connection_id  = ""
            },
        ]
      + tags             = {
          + "Name" = "efa_testing-ig"
        }
      + tags_all         = {
          + "Name" = "efa_testing-ig"
        }
      + vpc_id           = (known after apply)
    }

  # aws_security_group.efa_sg will be created
  + resource "aws_security_group" "efa_sg" {
      + arn                    = (known after apply)
      + description            = "Allows control plane syncing and internal EFA data plane traffic"
      + egress                 = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = "All outbound IPv4"
              + from_port        = 0
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "-1"
              + security_groups  = []
              + self             = false
              + to_port          = 0
            },
          + {
              + cidr_blocks      = []
              + description      = "Allow all outbound traffic within security group"
              + from_port        = 0
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "-1"
              + security_groups  = []
              + self             = true
              + to_port          = 0
            },
        ]
      + id                     = (known after apply)
      + ingress                = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = "SSH access"
              + from_port        = 22
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 22
            },
          + {
              + cidr_blocks      = []
              + description      = "Allow all inbound traffic within security group"
              + from_port        = 0
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "-1"
              + security_groups  = []
              + self             = true
              + to_port          = 0
            },
        ]
      + name                   = "efa-testing-sg"
      + name_prefix            = (known after apply)
      + owner_id               = (known after apply)
      + region                 = "us-east-1"
      + revoke_rules_on_delete = false
      + tags                   = {
          + "Name" = "efa_testing-security-group"
        }
      + tags_all               = {
          + "Name" = "efa_testing-security-group"
        }
      + vpc_id                 = (known after apply)
    }

  # aws_subnet.efa_private_subnets will be created
  + resource "aws_subnet" "efa_private_subnets" {
      + arn                                            = (known after apply)
      + assign_ipv6_address_on_creation                = false
      + availability_zone                              = "us-east-1e"
      + availability_zone_id                           = (known after apply)
      + cidr_block                                     = "172.31.1.0/24"
      + enable_dns64                                   = false
      + enable_resource_name_dns_a_record_on_launch    = false
      + enable_resource_name_dns_aaaa_record_on_launch = false
      + id                                             = (known after apply)
      + ipv6_cidr_block                                = (known after apply)
      + ipv6_cidr_block_association_id                 = (known after apply)
      + ipv6_native                                    = false
      + map_public_ip_on_launch                        = false
      + network_firewall_connectivity_type             = (known after apply)
      + owner_id                                       = (known after apply)
      + private_dns_hostname_type_on_launch            = (known after apply)
      + region                                         = "us-east-1"
      + tags                                           = {
          + "Name" = "efa_testing-private-subnet"
        }
      + tags_all                                       = {
          + "Name" = "efa_testing-private-subnet"
        }
      + vpc_id                                         = (known after apply)
    }

  # aws_vpc.efa_vpc will be created
  + resource "aws_vpc" "efa_vpc" {
      + arn                                  = (known after apply)
      + cidr_block                           = "172.31.0.0/16"
      + default_network_acl_id               = (known after apply)
      + default_route_table_id               = (known after apply)
      + default_security_group_id            = (known after apply)
      + dhcp_options_id                      = (known after apply)
      + enable_dns_hostnames                 = (known after apply)
      + enable_dns_support                   = true
      + enable_network_address_usage_metrics = (known after apply)
      + id                                   = (known after apply)
      + instance_tenancy                     = "default"
      + ipv6_association_id                  = (known after apply)
      + ipv6_cidr_block                      = (known after apply)
      + ipv6_cidr_block_network_border_group = (known after apply)
      + main_route_table_id                  = (known after apply)
      + network_firewall_association         = (known after apply)
      + owner_id                             = (known after apply)
      + region                               = "us-east-1"
      + tags                                 = {
          + "Name" = "efa_testing-vpc"
        }
      + tags_all                             = {
          + "Name" = "efa_testing-vpc"
        }
    }

Plan: 14 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + availability_zone    = "us-east-1e"
  + instance_private_ips = [
      + (known after apply),
      + (known after apply),
    ]
  + instance_public_ips  = [
      + (known after apply),
      + (known after apply),
    ]

Do you want to perform these actions?
  OpenTofu will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

aws_key_pair.efa_keypair: Creating...
aws_placement_group.efa_placement_group: Creating...
aws_vpc.efa_vpc: Creating...
aws_key_pair.efa_keypair: Creation complete after 0s [id=efa_testing-keypair]
aws_placement_group.efa_placement_group: Creation complete after 0s [id=efa-testing-cluster]
aws_vpc.efa_vpc: Creation complete after 1s [id=vpc-08b23f73546ba43a6]
aws_internet_gateway.efa_gw: Creating...
aws_subnet.efa_private_subnets: Creating...
aws_security_group.efa_sg: Creating...
aws_internet_gateway.efa_gw: Creation complete after 1s [id=igw-048e33241bd253512]
aws_route_table.efa_internet_route: Creating...
aws_subnet.efa_private_subnets: Creation complete after 1s [id=subnet-0275bc23319bba1f0]
aws_security_group.efa_sg: Creation complete after 2s [id=sg-012436a776ad50824]
aws_network_interface.efa_eni[1]: Creating...
aws_network_interface.efa_eni[0]: Creating...
aws_network_interface.efa_eni[0]: Creation complete after 1s [id=eni-0a66f8c8f8fb5b55f]
aws_route_table.efa_internet_route: Creation complete after 2s [id=rtb-01c3fe666ee8b94f2]
aws_main_route_table_association.efa_route_association: Creating...
aws_network_interface.efa_eni[1]: Creation complete after 1s [id=eni-0816492e08be8b554]
aws_instance.efa_test_node[0]: Creating...
aws_instance.efa_test_node[1]: Creating...
aws_main_route_table_association.efa_route_association: Creation complete after 0s [id=rtbassoc-025a4ad5c7566babf]
aws_instance.efa_test_node[0]: Still creating... [10s elapsed]
aws_instance.efa_test_node[1]: Still creating... [10s elapsed]
aws_instance.efa_test_node[1]: Creation complete after 13s [id=i-005f4bf6cb08ffce4]
aws_instance.efa_test_node[0]: Creation complete after 13s [id=i-06e8a185ed33d3e62]
aws_eip.efa_elastic_ip[0]: Creating...
aws_eip.efa_elastic_ip[1]: Creating...
aws_eip.efa_elastic_ip[1]: Creation complete after 3s [id=eipalloc-0dc6678d0e1889379]
aws_eip.efa_elastic_ip[0]: Creation complete after 3s [id=eipalloc-01a18205a9c495ab6]

Apply complete! Resources: 14 added, 0 changed, 0 destroyed.

Outputs:

availability_zone = "us-east-1e"
instance_private_ips = [
  "172.31.1.241",
  "172.31.1.182",
]
instance_public_ips = [
  "98.85.11.122",
  "3.229.136.254",
]
```

So we can see the `instance_public_ips` that we can use to connect to
the two instances we'll use for testing.

## Running EFA tests

Now I can log into the first instance and install the libfabric
software:

```
$ ssh core@98.85.11.122
Warning: Permanently added '98.85.11.122' (ED25519) to the list of known hosts.
Fedora CoreOS 45.20261201.3.2
Tracker: https://github.com/coreos/fedora-coreos-tracker
Discuss: https://discussion.fedoraproject.org/tag/coreos

core@ip-172-31-1-241:~$ sudo bootc usroverlay
Development mode enabled.  A writable overlayfs is now mounted on /usr.
All changes there will be discarded on reboot.

core@ip-172-31-1-182:~$ sudo dnf install -y --quiet /usr/bin/fi_pingpong
Package                                Arch        Version                                Repository              Size
Installing:
 libfabric                             aarch64     0:2.5.1-3.fc45                         fedora               1.9 MiB
Installing dependencies:
 librdmacm                             aarch64     0:64.0-3.fc45                          fedora             206.1 KiB

Transaction Summary:
 Installing:         2 packages

Importing OpenPGP key 0xF577861E:
 UserID     : "Fedora (45) <fedora-45-primary@fedoraproject.org>"
 Fingerprint: 4F50A6114CD5C6976A7F1179655A4B02F577861E
 From       : file:///usr/share/pki/rpm-gpg/RPM-GPG-KEY-fedora-45-aarch64
The key was successfully imported.
[1/4] Verify package files                                                    100% | 500.0   B/s |   2.0   B |  00m00s
[2/4] Prepare transaction                                                     100% |  27.0   B/s |   2.0   B |  00m00s
[3/4] Installing librdmacm-0:64.0-3.fc45.aarch64                              100% |  25.4 MiB/s | 207.9 KiB |  00m00s
[4/4] Installing libfabric-0:2.5.1-3.fc45.aarch64                             100% | 809.8 KiB/s |   1.9 MiB |  00m02s
```


I can also inspect the kernel module and the EFA adapter on the system:


```
core@ip-172-31-1-241:~$ modinfo efa | head -n 20
filename:       /lib/modules/7.3.6-300.fc45.aarch64/kernel/drivers/infiniband/hw/efa/efa.ko.xz
description:    Elastic Fabric Adapter (EFA)
license:        Dual BSD/GPL
author:         Amazon.com, Inc. or its affiliates
alias:          pci:v00001D0Fd0000EFA4sv*sd*bc*sc*i*
alias:          pci:v00001D0Fd0000EFA3sv*sd*bc*sc*i*
alias:          pci:v00001D0Fd0000EFA2sv*sd*bc*sc*i*
alias:          pci:v00001D0Fd0000EFA1sv*sd*bc*sc*i*
alias:          pci:v00001D0Fd0000EFA0sv*sd*bc*sc*i*
depends:        ib_core
intree:         Y
name:           efa
vermagic:       7.3.6-300.fc45.aarch64 SMP preempt mod_unload aarch64
sig_id:         PKCS#7
signer:         Fedora kernel signing key
sig_key:        15:F6:BF:03:05:6C:77:30:3A:47:E9:5A:AF:7F:11:32:33:1E:5B:32
sig_hashalgo:   sha512
signature:      75:62:92:CA:8A:E9:52:66:28:38:99:FF:D9:41:8D:36:F4:EA:6B:CE:
		F0:96:15:2A:5C:3F:ED:88:A2:0D:F3:08:60:A3:30:98:FC:D5:3C:A5:
		39:D0:7C:8B:63:A3:25:D5:0A:3A:18:33:40:10:65:09:C4:0F:BE:D2:

core@ip-172-31-1-241:~$ fi_info -p efa -t FI_EP_RDM
provider: efa
    fabric: efa-direct
    domain: efa_0-rdm
    version: 205.10
    type: FI_EP_RDM
    protocol: FI_PROTO_EFA
provider: efa
    fabric: efa
    domain: efa_0-rdm
    version: 205.10
    type: FI_EP_RDM
    protocol: FI_PROTO_EFA
```

and then start the `fi_pingpong` server:

```
core@ip-172-31-1-241:~$ /usr/bin/fi_pingpong -p efa
```


Next up we log in to the second EC2 instance to install the software
and start the client, making sure to point the client at the private
IP address within EC2 of the server:

```
$ ssh core@3.229.136.254
Warning: Permanently added '3.229.136.254' (ED25519) to the list of known hosts.
Fedora CoreOS 45.20261201.3.2
Tracker: https://github.com/coreos/fedora-coreos-tracker
Discuss: https://discussion.fedoraproject.org/tag/coreos

core@ip-172-31-1-182:~$ sudo bootc usroverlay
Development mode enabled.  A writable overlayfs is now mounted on /usr.
All changes there will be discarded on reboot.


core@ip-172-31-1-182:~$ sudo dnf install -y --quiet /usr/bin/fi_pingpong
Package                                Arch        Version                                Repository              Size
Installing:
 libfabric                             aarch64     0:2.5.1-3.fc45                         fedora               1.9 MiB
Installing dependencies:
 librdmacm                             aarch64     0:64.0-3.fc45                          fedora             206.1 KiB

Transaction Summary:
 Installing:         2 packages

Importing OpenPGP key 0xF577861E:
 UserID     : "Fedora (45) <fedora-45-primary@fedoraproject.org>"
 Fingerprint: 4F50A6114CD5C6976A7F1179655A4B02F577861E
 From       : file:///usr/share/pki/rpm-gpg/RPM-GPG-KEY-fedora-45-aarch64
The key was successfully imported.
[1/4] Verify package files                                                    100% | 500.0   B/s |   2.0   B |  00m00s
[2/4] Prepare transaction                                                     100% |  27.0   B/s |   2.0   B |  00m00s
[3/4] Installing librdmacm-0:64.0-3.fc45.aarch64                              100% |  25.4 MiB/s | 207.9 KiB |  00m00s
[4/4] Installing libfabric-0:2.5.1-3.fc45.aarch64                             100% | 809.8 KiB/s |   1.9 MiB |  00m02s


core@ip-172-31-1-182:~$ /usr/bin/fi_pingpong -p efa 172.31.1.241
```

## EFA test results

For a successful test the results from the client side looks like:

```
core@ip-172-31-1-182:~$ /usr/bin/fi_pingpong -p efa 172.31.1.241
bytes   #sent   #ack     total       time     MB/sec    usec/xfer   Mxfers/sec
64      10      =10      1.2k        0.00s      0.30     214.20       0.00
256     10      =10      5k          0.00s     20.65      12.40       0.08
1k      10      =10      20k         0.00s     80.63      12.70       0.08
4k      10      =10      80k         0.00s    304.54      13.45       0.07
```

and from the server side looks like:

```
core@ip-172-31-1-241:~$ /usr/bin/fi_pingpong -p efa
bytes   #sent   #ack     total       time     MB/sec    usec/xfer   Mxfers/sec
64      10      =10      1.2k        0.00s      0.30     214.95       0.00
256     10      =10      5k          0.00s     19.84      12.90       0.08
1k      10      =10      20k         0.00s     77.28      13.25       0.08
4k      10      =10      80k         0.00s    292.57      14.00       0.07
```

## Cleanup 

A quick `tofu destroy` will tear down all the resources in AWS.

## Credit

When researching this I leaned on the 
[AWS docs for testing EFA](https://docs.aws.amazon.com/pcs/latest/userguide/working-with_networking_efa_test-efa.html)
and on the 
[How to Use Elastic Fabric Adapter (EFA) for HPC on EC2](https://oneuptime.com/blog/post/2026-02-12-elastic-fabric-adapter-efa-hpc-ec2/view)
blog post.
